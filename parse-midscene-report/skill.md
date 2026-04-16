# parse-midscene-report

## 职责

解析 `/exec-midscene-yaml` 执行后生成的 Midscene HTML 报告，提取测试结果并输出结构化摘要，支持深度分析失败原因。

**只负责解析和汇报，不执行测试，不修改任何文件。**

---

## 报告文件说明

`npx midscene` 执行完成后，在 `midscene_run/report/` 目录生成以下文件：

| 文件 | 说明 |
|------|------|
| `<script-name>.html` | 每个脚本的可视化报告，内嵌完整执行数据（截图、AI 决策、断言结果） |
| `index.json` | 汇总报告（`--summary` 指定），记录所有脚本的执行状态与统计 |

---

## 解析方式：使用 report-tool（推荐）

Midscene 内置 `report-tool` 子命令，可将 HTML 报告提取为结构化数据，信息粒度远比 `index.json` 丰富。

### 提取为 JSON + 截图

```bash
npx @midscene/web report-tool --action split \
  --htmlPath ./midscene_run/report/<script-name>.html \
  --outputDir ./output-data
```

输出：
- `output-data/<script-name>.json` — 完整执行数据（每步操作、AI 判断、断言结果）
- `output-data/screenshots/` — 每一步对应的截图图片

### 转换为 Markdown（便于 Claude 分析）

```bash
npx @midscene/web report-tool --action to-markdown \
  --htmlPath ./midscene_run/report/<script-name>.html \
  --outputDir ./output-markdown
```

输出：
- `output-markdown/<script-name>.md` — 包含每步操作描述、AI 决策过程、断言结果的 Markdown 文件，可直接读取分析

---

## 执行步骤

### Step 1: 定位 HTML 报告文件

按以下优先级查找：

1. 上游阶段（Phase 2）明确传入的 HTML 路径
2. 用户指定的 `--htmlPath`
3. `midscene_run/report/` 目录下**最新修改**的 `.html` 文件（按时间排序取第一个）

```bash
# 查找最新报告文件（Windows/bash 兼容写法）
ls -t midscene_run/report/*.html 2>/dev/null | head -1
```

若找不到，提示用户先运行 `/exec-midscene-yaml`，或手动指定 `--htmlPath`。

### Step 2: 调用 report-tool 转换为 Markdown

```bash
npx @midscene/web report-tool --action to-markdown \
  --htmlPath <html-path> \
  --outputDir ./output-markdown
```

> 注意：report-tool 固定输出 `output-markdown/report.md`，不以脚本名命名。

### Step 3: 读取 Markdown 内容进行分析

读取 `./output-markdown/report.md`，从中提取：

- 每个 execution 的 `Status`（`finished` = 通过，`failed` = 失败）
- 失败 execution 的 `Error` 字段内容（AI 的判断说明）
- 整体通过率统计（`Execution count` 总数 vs 失败数）

**判断规则**：
- `Status: finished` → 通过
- `Status: failed` + `Error: ...` → 失败，记录错误原因

### Step 4: 输出解析摘要

```
[parse-midscene-report] 解析完成
报告：midscene_run/report/<script>.html
Markdown：output-markdown/report.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
执行步骤总数：N  ✅ 通过：X  ❌ 失败：Y
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ 通过的步骤：
  - Assert - 当前页面显示 AI 模式下的搜索结果内容
  - Hover - 搜索结果中的第一个溯源角标
  ...

❌ 失败的步骤：
  - Assert - 页面恢复为最初的主结果页布局
    错误：<AI 判断说明>

如需查看截图，运行：
  npx @midscene/web report-tool --action split --htmlPath <html-path> --outputDir ./output-data
```

---

## 错误处理

| 情况 | 处理方式 |
|------|----------|
| HTML 报告不存在 | 提示用户先运行 `/exec-midscene-yaml` |
| `report-tool` 未安装 | 提示 `npm i @midscene/web --save-dev` |
| Markdown 输出为空 | 降级到 `index.json` 摘要模式（见下方说明） |

### 降级模式说明

当 `report-tool` 不可用或 Markdown 输出为空时，降级读取 `index.json` 的 `summary` 字段。

**降级时必须输出以下告警**，不可静默降级：

```
⚠️ [parse-midscene-report] 已降级为 index.json 摘要模式
原因：report-tool 不可用 / Markdown 输出为空
影响：
  - 只有整体通过率，无步骤级别失败信息
  - Phase 4 (analyze-test-failure) 将缺少失败步骤详情，根因分类精度受影响
  - TYPE-1/TYPE-3 的修复建议可能不准确
建议：修复 @midscene/web 后重新运行 parse-midscene-report 获取完整分析
```

降级模式下，Phase 4 收到的失败信息仅包含 task 级别的 pass/fail，无具体错误描述。

---

## 注意事项

- `to-markdown` 输出的内容包含 AI 的完整决策过程，是分析失败原因的最佳来源
- `split` 模式额外导出截图，适合需要人工核查页面状态的场景
- `@midscene/web` 和 `@midscene/android` 都包含 `report-tool`，Web 场景用前者即可
- 若只需快速判断整体通过率，读取 `index.json` 的 `summary` 字段即可，无需调用 `report-tool`
