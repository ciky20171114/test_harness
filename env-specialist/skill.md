# env-specialist

## 职责

Phase 2 前置 Gate — 统一验证测试环境就绪，任何一项不通过则阻断流水线。

**只做检查，不做修复。** 若环境有问题，报告给用户，等待用户修复后重新运行。

---

## 检查模式

支持两种调用方式：

- **完整检查**（默认）：检查所有项目，适用于 midscene-test-pipeline Phase 2 前调用
- **快速检查**（`--quick`）：只检查 AI 模型 Key 和 @midscene/cli，适用于独立运行 exec-midscene-yaml 时

---

## 执行步骤（完整检查）

### Step 1: 检查 @midscene/cli 是否可用

```bash
npx midscene --version 2>&1
```

预期：输出版本号（如 `0.x.x`）。
失败处理：输出 `[env-specialist] 失败：@midscene/cli 未安装，请运行 npm i -g @midscene/cli`，终止。

### Step 2: 检查 AI 模型环境变量

检查以下环境变量，至少一项非空：

```bash
echo $OPENAI_API_KEY
echo $ANTHROPIC_API_KEY
```

失败处理：输出 `[env-specialist] 失败：未配置 AI 模型 Key，请在 .env 或环境变量中设置 OPENAI_API_KEY 或 ANTHROPIC_API_KEY`，终止。
参考文档：https://midscenejs.com/zh/choose-a-model.html

### Step 3: 检查 YAML 文件存在

确认传入的 YAML 文件路径存在。

- 若调用方未传入 YAML 路径，检查当前目录下是否有 `*.yaml` 文件
- 若不存在，输出 `[env-specialist] 失败：未找到 YAML 测试脚本，请先运行 gen-midscene-yaml`，终止

### Step 4: 检查 SLBrowser CDP 端口（可选，仅 CDP 模式需要）

若执行命令使用 CDP 模式（`run-browser-yaml-cdp.ts`），则检查：

```bash
curl -s http://localhost:9222/json/version
```

预期：返回包含 `Browser` 字段的 JSON。
失败处理：输出 `[env-specialist] 失败：SLBrowser 未启动或 CDP 端口 9222 未就绪`，终止。

解析浏览器页面数量：
```bash
curl -s http://localhost:9222/json
```
- 至少需要 1 个页面（主页面）
- 若有 2 个页面，记录为"伴随态已就绪"
- 若只有 1 个页面，记录为"伴随态未打开，将由测试初始化"

### Step 5: 输出结果

所有检查通过时：

```
[env-specialist] 环境就绪 ✓
- @midscene/cli: ✓ (vX.X.X)
- AI 模型 Key: ✓ (OPENAI_API_KEY)
- YAML 文件: ✓ (<yaml-path>)
- SLBrowser CDP: ✓ (端口 9222, N 个页面)
```

任意检查失败时，输出具体失败项并终止，不继续后续检查。

---

## 错误处理汇总

| 检查项 | 失败输出 | 修复建议 |
|--------|----------|----------|
| @midscene/cli | `失败：@midscene/cli 未安装` | `npm i -g @midscene/cli` |
| AI 模型 Key | `失败：未配置 AI 模型 Key` | 配置 `.env` 文件 |
| YAML 文件 | `失败：未找到 YAML 测试脚本` | 先运行 `gen-midscene-yaml` |
| CDP 端口 | `失败：SLBrowser 未启动` | 启动 SLBrowser 并开启 CDP |
