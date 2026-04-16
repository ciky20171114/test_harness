# Midscene Test Pipeline — Harness Engineering 架构

## 设计理念

本流水线以 **Harness Engineering** 模式构建，将测试基础设施拆分为职责单一的层，每层对应一个独立 skill，通过契约文件（`.pipeline-state.json`）串联，实现从 Spec 验收标准到失败分析的全自动化。

---

## 架构总览

```
┌──────────────────────────────────────────────────────────────────────┐
│  HARNESS LAYER            SKILL                   职责                │
├──────────────────────────────────────────────────────────────────────┤
│  Spec Ingestion Layer   │ spec-to-testcase      │ Spec → 手工用例     │
│  AI Generation Layer    │ gen-midscene-yaml     │ 手工用例 → YAML脚本 │
│  Configuration Layer    │ env-specialist        │ 环境验证 Gate       │
│  Execution Driver       │ exec-midscene-yaml    │ 驱动 Midscene 执行  │
│  Reporting Pipeline     │ parse-midscene-report │ HTML → 结构化摘要   │
│  Self-Healing Layer     │ analyze-test-failure  │ 根因分类+脚本自修复 │
│  Observability Layer    │ pipeline-report       │ 跨轮次质量趋势报告  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 各层详解

### Spec Ingestion Layer — `spec-to-testcase`

> 将测试前置到 Spec 阶段，实现 Harness Engineering 中"前置质量定义者"的角色转变。

- 输入：Spec 文档（`.md` 文件）的"验收标准"章节
- 输出：标准手工测试用例文档（`tc_<name>.md`），含前置条件、操作步骤、预期结果
- 按功能验收（P1）/ 边界验收（P2）分类，不适合 E2E 的条目（性能、后端状态）标注跳过
- 内置三项质量检查：预期结果可验证性 / 前置条件完整性 / 边界用例覆盖率
- 直接衔接 `gen-midscene-yaml`，形成 Spec → 自动化脚本的完整链路

---

### AI Generation Layer — `gen-midscene-yaml`

> 传统 harness 没有此层，是 AI-native 测试框架的核心差异点。

- 输入：手工测试用例（自然语言文本）
- 输出：符合 Midscene YAML 规范的可执行脚本
- 内置 Lint 门禁（4 项，前 3 项阻断，第 4 项警告）：

| 检查项 | 级别 | 说明 |
|--------|------|------|
| YAML 语法合法性 | 阻断 | `npx js-yaml` 解析无报错 |
| URL 占位符 | 阻断 | `web.url` 不能是默认占位符 |
| flow 非空 | 阻断 | 每个 task 至少 1 个步骤 |
| aiAssert 描述质量 | 警告 | 拦截"页面正常"等模糊断言，给出改写建议 |

---

### Configuration Layer — `env-specialist`

> 对应 Harness 的 Fixtures + Configuration，作为 Phase 2 前的强制 Gate。

检查项（按顺序，任一失败立即终止）：

| 检查项 | 验证内容 |
|--------|----------|
| `@midscene/cli` | CLI 工具已安装，版本可用 |
| AI 模型 Key | `OPENAI_API_KEY` 或 `ANTHROPIC_API_KEY` 至少一项非空 |
| YAML 文件 | 目标脚本文件存在 |
| CDP 端口 | `localhost:9222` 可访问，至少 1 个浏览器页面就绪 |

**只检查，不修复。** 失败时输出具体原因，等待用户修复后重跑。

---

### Execution Driver — `exec-midscene-yaml`

> 对应 Harness 的 Execution Driver，忠实执行，不做任何判断。

```bash
npx tsx run-browser-yaml-cdp.ts <yaml-file-path> 2>&1
```

- 驱动 Midscene（底层基于 Playwright）通过 CDP 协议控制浏览器
- 记录每个 task 的 pass/fail、每条 `aiAssert` 的结果、错误信息
- 生成 HTML 报告，路径写入 `.pipeline-state.json`
- **不重试，不修改脚本，只记录原始结果**

---

### Reporting Pipeline — `parse-midscene-report`

> 对应 Harness 的 Reporting Pipeline，将执行产物转为可分析的结构化数据。

```bash
npx @midscene/web report-tool --action to-markdown \
  --htmlPath <html-path> \
  --outputDir <run-dir>/
```

- HTML 报告 → Markdown（含 AI 决策过程、每步截图路径、断言结果）
- 提取通过/失败的 execution 列表，写入 `.pipeline-state.json`
- 全部通过 → 流水线结束；有失败 → 触发 Self-Healing Layer
- 降级模式：`report-tool` 不可用时降级读取 `index.json`，并显式告警精度损失

---

### Self-Healing Layer — `analyze-test-failure`

> 对应 Harness 的 Self-Healing，但范围远超传统"修 selector"，覆盖全类型根因。

#### 失败根因分类（判断优先级：4 > 1 > 3 > 2 > 5）

| 类型 | 定义 | 自动处理 |
|------|------|----------|
| TYPE-1 脚本问题 | 脚本描述与 UI 不符、操作顺序错误、断言过严 | 直接修改 `.yaml` 文件，触发重跑 |
| TYPE-2 产品 Bug | 脚本正确但功能本身有缺陷 | 输出标准 Bug 报告，不触发重跑 |
| TYPE-3 不稳定（高置信度 ≥70%）| 纯超时/动画/定位不稳定 | 修改 `sleep`/`aiWaitFor`，触发重跑 |
| TYPE-3 不稳定（低置信度 <70%）| 超时伴随功能性断言失败 | 标记 `[FLAKY?]`，不修改，建议先重跑确认 |
| TYPE-4 环境问题 | URL 不可访问、API Key 失效、浏览器异常 | 输出排查指引，不触发重跑 |
| TYPE-5 设计问题 | 断言了动态数据、task 粒度过粗 | 输出设计改进建议 |

**自动重跑策略**：TYPE-1 / TYPE-3 高置信度修复后，创建新 `run_id` 回到 Phase 2 重跑，最多 2 次，超限后停止并提示人工介入。

---

### Observability Layer — `pipeline-report`

> 对应 Harness Engineering 的 Observability 实践，监控框架自身的健康状态。

- 扫描 `midscene_run/runs/` 下所有历史 `.pipeline-state.json`
- 计算核心指标：一次通过率 / 平均通过率 / Flaky 率 / 平均重跑次数
- 分析 TYPE 分布趋势：TYPE-1 占比下降 = 脚本生成质量提升
- 根据指标自动生成 Harness 优化建议（哪个 skill 需要迭代）
- 输出 `midscene_run/pipeline-report-<timestamp>.md`

---

## 数据流与契约

```
Spec.md（验收标准）
     │
     ▼
[spec-to-testcase] ──→ tc_xxx.md（手工用例）
     │
     ▼
[gen-midscene-yaml] ──→ tc_xxx.yaml（含 Lint + aiAssert 质量检查）
                              │
                              ▼
[env-specialist] ─── Gate ───┤ 失败则终止
                              │
                              ▼
[exec-midscene-yaml] ──→ report.html
                              │
                              ▼
[parse-midscene-report] ──→ report.md + 失败列表
                              │
                    有失败 ───┤
                              ▼
[analyze-test-failure] ──→ failure-analysis.md
                         ├── TYPE-1/3高 → 修改 yaml → 回到 exec（最多2次）
                         ├── TYPE-2 → Bug 报告（人工跟进）
                         ├── TYPE-4 → 环境排查指引
                         └── TYPE-5 → 设计改进建议

[pipeline-report] ──→ 跨轮次趋势分析（独立调用，不在主流水线中）
```

### `.pipeline-state.json` — Phase 间契约文件

每个 phase 完成后更新，下游 phase 从此文件读取输入，不依赖文本解析或路径猜测：

```json
{
  "run_id": "20260413-1430",
  "yaml_path": "midscene_run/runs/20260413-1430/tc_login.yaml",
  "rerun_count": 0,
  "phase0": { "status": "completed", "testcase_file": "midscene_run/runs/20260413-1430/tc_login.md", "p1_count": 5, "p2_count": 3 },
  "phase1": { "status": "completed", "task_count": 3, "assert_count": 7 },
  "phase2": { "status": "completed", "html_report": "midscene_run/runs/20260413-1430/report.html" },
  "phase3": { "status": "completed", "total": 10, "passed": 8, "failed": 2, "failed_tasks": ["..."] },
  "phase4": { "status": "completed", "type1_fixed": 1, "type2_bugs": 1, "type3_flaky": 0, "type4_env": 0, "type5_design": 0 }
}
```

---

## 产物归档

每次执行生成唯一 `run_id`（`YYYYMMDD-HHMM`），重跑时创建新 `run_id`，历史不覆盖：

```
midscene_run/
  runs/
    20260413-1430/
      tc_login.md             ← Phase 0 产物（手工用例，来自 Spec）
      tc_login.yaml           ← Phase 1 产物（YAML 快照）
      report.html             ← Phase 2 产物（执行报告）
      report.md               ← Phase 3 产物（Markdown 摘要）
      failure-analysis.md     ← Phase 4 产物（根因分析）
      .pipeline-state.json    ← 契约文件
    20260413-1445/            ← 重跑轮次，独立归档
      ...
  pipeline-report-20260413-1500.md  ← Observability 报告（独立于 runs）
```

---

## 与传统 Test Harness 的关键差异

| 维度 | 传统 Harness | Midscene Pipeline |
|------|-------------|-------------------|
| 用例来源 | 人工编写手工用例 | Spec 验收标准自动拆解 |
| 脚本来源 | 人工编写 | AI 从手工用例生成 |
| Locator 方式 | CSS/XPath selector | 自然语言描述（AI 理解） |
| Lint 范围 | 语法检查 | 语法 + 断言描述质量 |
| Self-healing 范围 | 修复失效 selector | 全类型根因分类 + 脚本逻辑修复 |
| 报告消费 | CI 系统/Dashboard | AI 直接读取并分析 |
| 历史追溯 | 依赖外部 CI | 本地 run_id 归档，可跨轮次对比 |
| 框架自监控 | 无 | pipeline-report 提供 Harness 优化建议 |

## 与团队 Harness Engineering 实践的对应关系

| 团队实践 | 对应 Skill | 说明 |
|----------|-----------|------|
| Spec-Driven Development（验收标准） | `spec-to-testcase` | 测试前置到 Spec 阶段 |
| Verification & Feedback Layer 1/2 | `gen-midscene-yaml` Lint | 生成阶段的快速质量门禁 |
| Verification & Feedback Layer 3 | `exec-midscene-yaml` | E2E 执行反馈 |
| Verification & Feedback Layer 4 | `analyze-test-failure` | AI 辅助的人工决策层 |
| Observability | `pipeline-report` | 框架健康度趋势监控 |
| Superpowers | 全部 skill | 最佳实践封装为可复用技能 |
