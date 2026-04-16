# gen-midscene-yaml

## 职责

解析手工测试用例，生成符合 [Midscene YAML 规范](https://midscenejs.com/zh/automate-with-scripts-in-yaml.html) 的 Web 自动化测试脚本。

**只负责生成 YAML 脚本，不执行测试。**

---

## 使用方式

用户提供手工测试用例（文本、表格、截图描述均可），本 skill 将其转换为可直接运行的 `.yaml` 文件。

---

## 解析规则

### 识别测试用例结构

从用户输入中提取以下信息：

| 字段 | 说明 |
|------|------|
| 测试目标 URL | 被测页面地址 |
| 前置条件 | 登录状态、初始数据等 |
| 操作步骤 | 用户动作序列（点击、输入、滚动等） |
| 预期结果 | 断言条件 |

若用户未提供 URL，在生成的 YAML 中用 `https://your-app-url.com` 占位并提示用户替换。

---

## 生成规范

### YAML 文件结构

```yaml
web:
  url: <目标URL>
  viewportWidth: 1280
  viewportHeight: 960

tasks:
  - name: <测试用例名称>
    flow:
      # 操作步骤...
      # 断言步骤...
```

### API 映射规则

将手工步骤映射到 Midscene YAML API：

| 手工操作 | YAML 指令 | 示例 |
|----------|-----------|------|
| 点击按钮/链接/元素 | `- aiTap: <描述>` | `- aiTap: 点击"登录"按钮` |
| 输入文本 | `- aiInput: <文本内容>\n  locate: <元素描述>` | `- aiInput: admin\n  locate: 用户名输入框` |
| 悬停 | `- aiHover: <描述>` | `- aiHover: 导航栏"产品"菜单` |
| 按键 | `- aiKeyboardPress: <键名>\n  locate: <元素描述>` | `- aiKeyboardPress: Enter\n  locate: 搜索框` |
| 滚动 | `- aiScroll:\n    direction: down\n    scrollType: once` | — |
| 等待加载 | `- sleep: 2000` | — |
| 等待条件 | `- aiWaitFor: <条件描述>` | `- aiWaitFor: 页面显示"欢迎"文字` |
| 验证文本/元素存在 | `- aiAssert: <断言描述>` | `- aiAssert: 页面显示用户名"admin"` |
| 验证不存在 | `- aiAssert: <否定断言>` | `- aiAssert: 错误提示不存在` |
| 提取数据 | `- aiQuery: <查询描述>\n  name: <变量名>` | `- aiQuery: 当前购物车商品数量\n  name: cartCount` |
| 复杂交互 | `- ai: <自然语言描述>` | `- ai: 在搜索框输入"手机"并点击搜索` |

### 步骤编写原则

1. **优先使用精确 API**：能用 `aiTap`/`aiInput` 的不用 `ai`（`ai` 是 auto planning，消耗更多 token）
2. **断言要具体**：`aiAssert` 的描述要明确，避免模糊表达
3. **适当加 sleep**：页面跳转或异步加载后加 `- sleep: 1500`（单位 ms）
4. **任务分组**：将相关步骤归入同一 `task`，不同功能点分开
5. **continueOnError**：独立验证任务可加 `continueOnError: true`

---

## 执行步骤

### Step 1: 解析用户输入

读取用户提供的手工测试用例，识别：
- 测试场景名称
- 目标 URL（若有）
- 前置条件（登录、数据准备等）
- 操作步骤列表
- 预期结果/断言列表

### Step 2: 构建 YAML 结构

按照以下顺序组织：

1. `web` 配置块（URL、viewport 等）
2. 若有登录前置条件，生成独立的登录 task
3. 按测试步骤生成 flow
4. 在预期结果处插入 `aiAssert`

### Step 3: 输出 YAML 文件

将生成的内容写入文件，命名规则：`<测试场景名称_snake_case>.yaml`

默认输出路径：当前工作目录，或用户指定路径。

### Step 3.5: Lint 验证（质量门禁）

文件写入后立即执行以下三项检查，任何一项不通过则**在 Phase 1 内修正**，不进入 Phase 2：

**检查 1：YAML 语法合法性**
```bash
npx js-yaml <filename>.yaml 2>&1
```
若解析报错，修正 YAML 格式后重新写入。

**检查 2：URL 占位符**
检查 `web.url` 字段是否仍为 `https://your-app-url.com`。
若是，且用户未提供 URL，则暂停并提示：
```
[gen-midscene-yaml] ⚠️ web.url 仍为占位符，请提供被测页面地址后继续
```

**检查 3：flow 非空**
检查每个 task 的 `flow` 字段是否至少包含 1 个步骤。
若有空 flow，说明手工用例解析失败，输出：
```
[gen-midscene-yaml] ⚠️ task "<task名称>" 的 flow 为空，请检查手工用例中对应步骤的描述
```
并尝试重新解析该 task，或提示用户补充步骤描述。

**检查 4：aiAssert 描述质量**

扫描所有 `aiAssert` 条目，检测以下模糊描述模式：

| 模式 | 示例（不合格） | 原因 |
|------|--------------|------|
| 纯状态词 | `页面正常` / `加载成功` / `显示正确` | AI 无法判断"正常"的标准 |
| 无主语 | `显示了内容` / `有数据` | 不明确是哪个元素 |
| 否定+模糊 | `没有错误` / `不报错` | 未指定具体错误形态 |
| 动态数据精确匹配 | `显示"2026-04-16 14:30:00"` | 时间戳等动态值会导致必然失败 |

对每条不合格的 `aiAssert`，输出警告并给出改写建议：

```
[gen-midscene-yaml] ⚠️ aiAssert 描述质量警告（不阻断，建议修改）
  task "<task名称>" 第 N 步：
    当前：aiAssert: 页面正常
    问题：描述过于模糊，AI 无法判断通过条件
    建议：aiAssert: 页面显示"欢迎，<用户名>"且导航栏存在"退出登录"按钮
```

> 此检查为**警告级别，不阻断流水线**。若用户确认接受，继续 Step 4；若用户希望修改，在此阶段内修正后重新检查。

四项全部通过（或用户确认警告）后继续 Step 4。

### Step 4: 输出摘要

```
[gen-midscene-yaml] 生成完成 ✓
文件：<filename>.yaml
任务数：N
步骤数：M
断言数：K
Lint：✓ 语法合法 | ✓ URL 已配置 | ✓ flow 非空

运行命令：
  npx midscene ./<filename>.yaml

注意：
  - 需配置 OPENAI_API_KEY 或其他 AI 模型环境变量
```

---

## 示例

### 输入（手工测试用例）

```
测试用例：用户登录功能
URL：https://example.com/login
步骤：
1. 打开登录页面
2. 在用户名框输入 "testuser"
3. 在密码框输入 "password123"
4. 点击"登录"按钮
5. 等待页面跳转
预期结果：
- 页面跳转到首页
- 顶部显示"欢迎，testuser"
- 导航栏显示"退出登录"按钮
```

### 输出（生成的 YAML）

```yaml
web:
  url: https://example.com/login
  viewportWidth: 1280
  viewportHeight: 960

tasks:
  - name: 用户登录功能
    flow:
      - aiInput: testuser
        locate: 用户名输入框
      - aiInput: password123
        locate: 密码输入框
      - aiTap: 登录按钮
      - sleep: 2000
      - aiAssert: 页面已跳转到首页
      - aiAssert: 顶部显示"欢迎，testuser"
      - aiAssert: 导航栏存在"退出登录"按钮
```

---

## 注意事项

- 生成的脚本基于 Midscene YAML 规范，需安装 `@midscene/cli`：`npm i -g @midscene/cli`
- 运行前需配置 AI 模型环境变量（如 `OPENAI_API_KEY`）
- 若测试用例包含敏感数据（密码、token），建议改用环境变量 `${VAR_NAME}` 语法
- 不支持生成 Android/iOS 脚本，仅限 Web 场景
