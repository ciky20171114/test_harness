# exec-midscene-yaml

## 职责

执行由 `gen-midscene-yaml` 生成的 Midscene YAML 自动化测试脚本。

**只负责执行，不做任何评判。** 忠实记录执行结果。

---

## 使用方式

用户提供 `.yaml` 文件路径（或文件名），本 skill 负责调用 `@midscene/cli` 执行并汇报结果。

---

## 执行步骤

> **注意**：环境检查由上游 `env-specialist` 统一负责。若通过 `midscene-test-pipeline` 调用，环境已在 Phase 2 前完成验证，此处不重复检查。若独立调用本 skill，请先运行 `env-specialist --quick`。

### Step 1: 确认文件存在

检查用户指定的 `.yaml` 文件是否存在。

- 若未指定文件，默认查找当前目录下最近修改的 `*.yaml` 文件
- 若文件不存在，提示用户先运行 `gen-midscene-yaml` 生成脚本

### Step 2: 执行 YAML 脚本

```bash
npx tsx .\run-browser-yaml-cdp.ts <yaml-file-path> 2>&1
```

### Step 3: 解析执行输出

从命令输出中提取：

- 每个 task 的 pass / fail 状态
- 每个 `aiAssert` 的通过/失败情况
- 失败时的 `errorMessage` 或堆栈信息
- 生成的报告文件路径（HTML）

### Step 4: 输出结果摘要

```
[exec-midscene-yaml] 执行完成
文件：<yaml-file>
通过：X task / 总计：N task
断言通过：A / 总计：B

失败详情：
  - [task名称] 步骤：<step描述> — 错误：<errorMessage>

报告文件：<report-path>.html
```

---

## 错误处理

| 错误类型 | 处理方式 |
|----------|----------|
| YAML 文件不存在 | 提示用户先运行 gen-midscene-yaml |
| `web.url` 仍为占位符 | 提示用户替换 `https://your-app-url.com` |
| 网络超时 / 页面加载失败 | 记录错误，不重试，输出原始错误信息 |
| 断言失败 | 记录 errorMessage，继续执行后续 task |

> `@midscene/cli` 未安装、AI 模型 Key 未配置等环境问题由 `env-specialist` 在上游拦截，此处不重复处理。

---

## 注意事项

- 不要尝试修复测试失败，只记录原始结果
- 不修改 YAML 文件内容
- 若用户需要调试，建议加 `--headed` 参数观察浏览器行为
- 报告文件默认生成在执行目录下，可用浏览器打开查看可视化结果
