# midscene-test-pipeline

## 职责

将以下 skill 串联为完整的自动化测试流水线，从 Spec 验收标准到失败分析一键完成：

```
spec-to-testcase → gen-midscene-yaml → env-specialist → exec-midscene-yaml → parse-midscene-report → analyze-test-failure
```

支持四种入口：
- **完整流水线**：从 Spec 文档开始，走完全部阶段（Phase 0 → Phase 4）
- **从手工用例开始**：已有手工测试用例，从 Phase 1 开始
- **部分流水线**：从指定阶段开始（如已有 yaml 文件，从 Phase 2 开始）
- **仅分析**：从 Phase 3 开始（已有 HTML 报告）

---

## Run ID 与产物归档

每次流水线执行生成唯一 `run_id`（格式：`YYYYMMDD-HHMM`），所有产物按 run_id 归档：

```
midscene_run/
  runs/
    20260413-1430/          ← run_id
      tc_login.yaml         ← 执行时的 YAML 快照（Phase 1/2 产物）
      report.html           ← HTML 报告（Phase 2 产物）
      report.md             ← Markdown 摘要（Phase 3 产物）
      failure-analysis.md   ← 失败分析（Phase 4 产物）
      .pipeline-state.json  ← Phase 间状态契约文件
    20260413-1445/          ← 重跑时创建新 run_id，不覆盖上一轮
      ...
```

**重跑时始终创建新 run_id**，保留历史，支持跨轮次对比。

---

## .pipeline-state.json 契约文件

每个 phase 完成后更新此文件，作为下游 phase 的数据来源（不依赖文本解析）：

```json
{
  "run_id": "20260413-1430",
  "yaml_path": "midscene_run/runs/20260413-1430/tc_login.yaml",
  "rerun_count": 0,
  "phase1": { "status": "completed", "task_count": 3, "assert_count": 7 },
  "phase2": {
    "status": "completed",
    "html_report": "midscene_run/runs/20260413-1430/report.html"
  },
  "phase3": {
    "status": "completed",
    "markdown": "midscene_run/runs/20260413-1430/report.md",
    "total": 10,
    "passed": 8,
    "failed": 2,
    "failed_tasks": ["登录失败场景", "密码错误提示"]
  },
  "phase4": {
    "status": "completed",
    "type1_fixed": 1,
    "type2_bugs": 1,
    "type3_flaky": 0,
    "type4_env": 0,
    "type5_design": 0
  }
}
```

---

## 流水线阶段

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 0: spec-to-testcase（可选）                           │
│  输入：Spec 文档（.md 文件或验收标准文本）                     │
│  输出：手工测试用例文档（tc_xxx.md）                          │
└──────────────────────┬──────────────────────────────────────┘
                       │ 手工用例文档（或用户直接提供）
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 1: gen-midscene-yaml                                 │
│  输入：手工测试用例（文本）                                    │
│  输出：.yaml 文件（含 lint 验证 + aiAssert 质量检查）         │
└──────────────────────┬──────────────────────────────────────┘
                       │ yaml 文件路径 → .pipeline-state.json
┌──────────────────────▼──────────────────────────────────────┐
│  Gate: env-specialist                                        │
│  检查：@midscene/cli + AI Key + YAML文件 + CDP端口（如需）   │
│  失败则阻断，不进入 Phase 2                                  │
└──────────────────────┬──────────────────────────────────────┘
                       │ 环境就绪
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 2: exec-midscene-yaml                                │
│  输入：.yaml 文件                                            │
│  输出：HTML 报告（归档到 runs/<run_id>/）                    │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTML 报告路径 → .pipeline-state.json
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 3: parse-midscene-report                             │
│  输入：HTML 报告                                             │
│  输出：Markdown 摘要（归档到 runs/<run_id>/）                │
└──────────────────────┬──────────────────────────────────────┘
                       │ 失败 task 列表 → .pipeline-state.json
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 4: analyze-test-failure                              │
│  输入：失败 task 信息 + yaml 文件                            │
│  输出：根因分类 + 修复/报告（归档到 runs/<run_id>/）         │
└─────────────────────────────────────────────────────────────┘
```

---

## 执行步骤

### Step 0: 确认入口和参数

询问或从用户输入中确认：

1. **起始阶段**：
   - Phase 0（有 Spec 文档，从验收标准开始）
   - Phase 1（有手工测试用例）
   - Phase 2（已有 yaml 文件）
   - Phase 3（已有 HTML 报告）
2. **目标 URL**：被测页面地址（Phase 0/1/2 需要）
3. **Spec 文件路径**：Phase 0 起始时需要
4. **yaml 文件路径**：Phase 2/3 起始时需要
5. **HTML 报告路径**：Phase 3 起始时需要
6. **是否自动重跑**：Phase 4 修复脚本后是否自动触发 Phase 2 重新执行

生成 `run_id`（当前时间戳，格式 `YYYYMMDD-HHMM`），创建归档目录：
```bash
mkdir -p midscene_run/runs/<run_id>
```

初始化 `.pipeline-state.json`：
```bash
# 写入初始状态到 midscene_run/runs/<run_id>/.pipeline-state.json
```

若所有信息已在用户输入中，直接开始，无需额外询问。

---

### Gate: 环境检查（Phase 2 前强制执行）

调用 `env-specialist` 逻辑，传入 yaml 文件路径。

**任何检查项失败则立即终止流水线**，输出：
```
[midscene-test-pipeline] 环境检查未通过，流水线已终止
原因：<env-specialist 的失败信息>
请修复环境后重新运行
```

**跳过条件**：从 Phase 3 开始（已有报告，不需要执行环境）

---

### Phase 0: 从 Spec 拆解手工用例（可选）

调用 `spec-to-testcase` 逻辑：

- 读取 Spec 文档，定位"验收标准"章节
- 按功能验收（P1）/ 边界验收（P2）分类拆解
- 执行覆盖率检查和可验证性检查
- 生成 `tc_<spec名称>.md` 手工用例文档，保存到 `midscene_run/runs/<run_id>/`
- 更新 `.pipeline-state.json` 的 `phase0` 字段

**跳过条件**：用户已提供手工测试用例文本（直接进入 Phase 1）

**阶段产物**：`midscene_run/runs/<run_id>/tc_<spec名称>.md`

---

### Phase 1: 生成 YAML 脚本

调用 `gen-midscene-yaml` 逻辑：

- 解析用户提供的手工测试用例
- 生成 `.yaml` 文件，**保存到 `midscene_run/runs/<run_id>/`**
- 执行 lint 验证（语法、URL 占位符、flow 非空、aiAssert 描述质量）
- 更新 `.pipeline-state.json` 的 `phase1` 字段

**跳过条件**：用户已提供 `.yaml` 文件路径（将文件复制到当前 run 目录）

**阶段产物**：`midscene_run/runs/<run_id>/<tc_xxx>.yaml`

---

### Phase 2: 执行测试脚本

调用 `exec-midscene-yaml` 逻辑：

```bash
npx tsx .\run-browser-yaml-cdp.ts <yaml-file-path> 2>&1
```

执行完成后，将 HTML 报告**复制到归档目录**：
```bash
cp <generated-html-path> midscene_run/runs/<run_id>/report.html
```

更新 `.pipeline-state.json` 的 `phase2` 字段，记录归档后的报告路径。

**跳过条件**：用户已提供 HTML 报告路径

**阶段产物**：`midscene_run/runs/<run_id>/report.html`

---

### Phase 3: 解析报告

调用 `parse-midscene-report` 逻辑，**从 `.pipeline-state.json` 读取 HTML 路径**（不自行查找）：

```bash
npx @midscene/web report-tool --action to-markdown \
  --htmlPath midscene_run/runs/<run_id>/report.html \
  --outputDir midscene_run/runs/<run_id>/
```

- 读取生成的 Markdown 文件
- 提取通过/失败的 task 列表
- 更新 `.pipeline-state.json` 的 `phase3` 字段
- 若**全部通过**：输出成功摘要，流水线结束（跳过 Phase 4）
- 若**有失败**：将失败信息写入 `.pipeline-state.json`，传入 Phase 4

**阶段产物**：`midscene_run/runs/<run_id>/report.md`

---

### Phase 4: 分析失败并处理

调用 `analyze-test-failure` 逻辑，**从 `.pipeline-state.json` 读取失败 task 列表**：

对每个失败 task 进行根因分类（TYPE-1 ~ TYPE-5），并执行对应动作：

- **TYPE-1 脚本问题** → 修改 `.yaml` 文件
- **TYPE-2 产品 Bug** → 输出 Bug 报告
- **TYPE-3 不稳定（高置信度）** → 优化 sleep/waitFor
- **TYPE-3 不稳定（低置信度）** → 标记为"疑似 Flaky"，建议先重跑原始脚本确认
- **TYPE-4 环境问题** → 输出排查指引
- **TYPE-5 设计问题** → 输出改进建议

将分析报告保存到 `midscene_run/runs/<run_id>/failure-analysis.md`。
更新 `.pipeline-state.json` 的 `phase4` 字段。

**若有 TYPE-1 或 TYPE-3（高置信度）修复**，且用户开启了自动重跑，则**创建新 run_id** 回到 Phase 2 重新执行（最多重跑 **2 次**）。

---

### 流水线结束：输出总结

```
╔══════════════════════════════════════════════════════╗
║         midscene-test-pipeline 执行完成              ║
╠══════════════════════════════════════════════════════╣
║  用例：<tc_xxx>                                      ║
║  Run ID：<run_id>  执行轮次：N 轮                    ║
╠══════════════════════════════════════════════════════╣
║  最终结果：                                           ║
║    ✅ 通过：X task                                   ║
║    ❌ 失败：Y task                                   ║
╠══════════════════════════════════════════════════════╣
║  处理结果：                                           ║
║    TYPE-1 脚本修复：A 处（已修改 yaml）               ║
║    TYPE-2 产品 Bug：B 条（需开发跟进）                ║
║    TYPE-3 不稳定：C 条（已优化）                      ║
║    TYPE-4 环境问题：D 条（需排查）                    ║
║    TYPE-5 设计问题：E 条（建议重新设计）              ║
╠══════════════════════════════════════════════════════╣
║  产物归档：midscene_run/runs/<run_id>/               ║
║    脚本：<tc_xxx>.yaml                               ║
║    报告：report.html                                 ║
║    摘要：report.md                                   ║
║    分析：failure-analysis.md                         ║
║    状态：.pipeline-state.json                        ║
╚══════════════════════════════════════════════════════╝
```

---

## 快速启动示例

### 场景 A：从 Spec 文档开始完整流水线

```
/midscene-test-pipeline --from phase0 --spec ./specs/order-export.md --url https://your-app.com
```

### 场景 B：从手工用例开始

```
1.1.1  首页输入框  步骤：... 预期：...
/midscene-test-pipeline
```

### 场景 C：已有 yaml，从执行开始

```
/midscene-test-pipeline --from phase2 --yaml ./tc_1_1_1.yaml
```

### 场景 D：已有报告，只做分析

```
/midscene-test-pipeline --from phase3 --html ./midscene_run/report/tc_1_1_1.html
```

---

## 注意事项

- Phase 2 是唯一会启动浏览器的阶段，耗时最长
- 自动重跑最多 2 次，每次重跑创建新 run_id，超过后停止并提示用户手动介入
- TYPE-2 产品 Bug 不会触发重跑，需人工确认后决定是否继续
- TYPE-3 低置信度时不自动修改 YAML，先建议重跑原始脚本确认是否稳定
- 流水线中任意阶段失败（如环境问题），会暂停并提示用户处理后继续
- 历史执行记录保存在 `midscene_run/runs/` 下，可按 run_id 对比不同轮次结果

## 职责

将以下 skill 串联为完整的自动化测试流水线，从手工测试用例到失败分析一键完成：

```
gen-midscene-yaml → exec-midscene-yaml → parse-midscene-report → analyze-test-failure
```

支持两种入口：
- **完整流水线**：从手工测试用例开始，走完全部 4 个阶段
- **部分流水线**：从指定阶段开始（如已有 yaml 文件，从 Phase 2 开始）

---

## 流水线阶段

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: gen-midscene-yaml                                 │
│  输入：手工测试用例（文本）                                    │
│  输出：.yaml 自动化脚本文件                                   │
└──────────────────────┬──────────────────────────────────────┘
                       │ yaml 文件路径
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 2: exec-midscene-yaml                                │
│  输入：.yaml 文件                                            │
│  输出：HTML 报告 + index.json                               │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTML 报告路径
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 3: parse-midscene-report                             │
│  输入：HTML 报告                                             │
│  输出：Markdown 格式的执行摘要（task 级别 pass/fail）         │
└──────────────────────┬──────────────────────────────────────┘
                       │ 失败 task 列表 + Markdown 内容
┌──────────────────────▼──────────────────────────────────────┐
│  Phase 4: analyze-test-failure                              │
│  输入：失败 task 信息 + yaml 文件                            │
│  输出：根因分类 + 修复/报告                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 执行步骤

### Step 0: 确认入口和参数

询问或从用户输入中确认：

1. **起始阶段**：从 Phase 1（有手工用例）还是 Phase 2（已有 yaml）还是 Phase 3（已有报告）开始
2. **目标 URL**：被测页面地址（Phase 1/2 需要）
3. **yaml 文件路径**：Phase 2/3 起始时需要
4. **HTML 报告路径**：Phase 3 起始时需要
5. **是否自动重跑**：Phase 4 修复脚本后是否自动触发 Phase 2 重新执行

若所有信息已在用户输入中，直接开始，无需额外询问。

---

### Phase 1: 生成 YAML 脚本

调用 `gen-midscene-yaml` 逻辑：

- 解析用户提供的手工测试用例
- 生成 `.yaml` 文件，保存到当前目录
- 记录生成的文件路径，传入 Phase 2

**跳过条件**：用户已提供 `.yaml` 文件路径

**阶段产物**：`<tc_xxx>.yaml`

---

### Phase 2: 执行测试脚本

调用 `exec-midscene-yaml` 逻辑：

```bash
npx tsx .\run-browser-yaml-cdp.ts <yaml-file-path> 2>&1
```

- 执行脚本，等待完成
- 执行完成后，**立即获取最新 HTML 报告路径**：

```bash
ls -t C:/Users/guosq7/Documents/project/ai-test-framework-example/midscene_run/report/*.html | head -1
```

- 将该路径作为 `<html-path>` 显式传入 Phase 3，不依赖 Phase 3 自行查找

**跳过条件**：用户已提供 HTML 报告路径

**阶段产物**：`midscene_run/report/<timestamp>.html`（路径需记录并传递）

---

### Phase 3: 解析报告

调用 `parse-midscene-report` 逻辑：

```bash
npx @midscene/web report-tool --action to-markdown \
  --htmlPath <html-path> \
  --outputDir ./output-markdown
```

- 读取生成的 Markdown 文件
- 提取通过/失败的 task 列表
- 若**全部通过**：输出成功摘要，流水线结束（跳过 Phase 4）
- 若**有失败**：将失败信息传入 Phase 4

**阶段产物**：`output-markdown/<script>.md` + 失败 task 列表

---

### Phase 4: 分析失败并处理

调用 `analyze-test-failure` 逻辑：

对每个失败 task 进行根因分类（TYPE-1 ~ TYPE-5），并执行对应动作：

- **TYPE-1 脚本问题** → 修改 `.yaml` 文件
- **TYPE-2 产品 Bug** → 输出 Bug 报告
- **TYPE-3 不稳定** → 优化 sleep/waitFor + 说明
- **TYPE-4 环境问题** → 输出排查指引
- **TYPE-5 设计问题** → 输出改进建议

**若有 TYPE-1 或 TYPE-3 修复**，且用户开启了自动重跑，则回到 Phase 2 重新执行修复后的脚本（最多重跑 **2 次**，避免死循环）。

---

### 流水线结束：输出总结

```
╔══════════════════════════════════════════════════════╗
║         midscene-test-pipeline 执行完成              ║
╠══════════════════════════════════════════════════════╣
║  用例：<tc_xxx>                                      ║
║  执行轮次：N 轮                                       ║
╠══════════════════════════════════════════════════════╣
║  最终结果：                                           ║
║    ✅ 通过：X task                                   ║
║    ❌ 失败：Y task                                   ║
╠══════════════════════════════════════════════════════╣
║  处理结果：                                           ║
║    TYPE-1 脚本修复：A 处（已修改 yaml）               ║
║    TYPE-2 产品 Bug：B 条（需开发跟进）                ║
║    TYPE-3 不稳定：C 条（已优化）                      ║
║    TYPE-4 环境问题：D 条（需排查）                    ║
║    TYPE-5 设计问题：E 条（建议重新设计）              ║
╠══════════════════════════════════════════════════════╣
║  产物文件：                                           ║
║    脚本：<tc_xxx>.yaml                               ║
║    报告：midscene_run/report/<script>.html           ║
║    分析：output-markdown/<script>.md                 ║
╚══════════════════════════════════════════════════════╝
```

---

## 快速启动示例

### 场景 A：从手工用例开始完整流水线

用户输入：
```
1.1.1  首页输入框  步骤：... 预期：...
/midscene-test-pipeline
```

### 场景 B：已有 yaml，从执行开始

```
/midscene-test-pipeline --from phase2 --yaml ./tc_1_1_1.yaml
```

### 场景 C：已有报告，只做分析

```
/midscene-test-pipeline --from phase3 --html ./midscene_run/report/tc_1_1_1.html
```

---

## 注意事项

- Phase 2 是唯一会启动浏览器的阶段，耗时最长
- 自动重跑最多 2 次，超过后停止并提示用户手动介入
- TYPE-2 产品 Bug 不会触发重跑，需人工确认后决定是否继续
- 每轮执行的报告文件会覆盖上一轮，如需保留请手动备份
- 流水线中任意阶段失败（如环境问题），会暂停并提示用户处理后继续
