# Chrome DevTools MCP 实操指南

> 从零开始，手把手教你理解和使用 Chrome DevTools MCP

## 一、这个项目是做什么的？

**一句话**：让 AI 能够像人一样操作浏览器。

想象一下，你让 Claude "帮我截个图"、"点击那个按钮"、"查看网络请求"——这个项目就是实现这些能力的桥梁。

### 核心概念（3 分钟理解）

```
你（用户）→ AI 编码代理（Claude/Gemini）→ Chrome DevTools MCP → Chrome 浏览器
```

- **MCP (Model Context Protocol)**：一种标准协议，让 AI 能调用工具
- **Chrome DevTools MCP**：一个 MCP 服务器，提供控制浏览器的工具
- **AI 编码代理**：Claude Code、Gemini CLI、Cursor 等 AI 工具

---

## 二、快速开始

### 2.1 安装

```bash
# 方式1: npx 直接运行（推荐新手）
npx @anthropic-ai/chrome-devtools-mcp

# 方式2: 全局安装
npm install -g @anthropic-ai/chrome-devtools-mcp
```

### 2.2 配置 AI 工具

#### Claude Code 配置

在项目根目录创建 `.mcp.json`：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["@anthropic-ai/chrome-devtools-mcp"]
    }
  }
}
```

#### Gemini CLI 配置

在 `~/.gemini/settings.json` 中添加：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["@anthropic-ai/chrome-devtools-mcp"]
    }
  }
}
```

### 2.3 验证安装

```bash
# 启动后，AI 就能使用浏览器工具了
# 测试命令（在 Claude Code 中）：
# "请打开 https://example.com 并截图"
```

---

## 三、核心工作流

### 3.1 工作流一：浏览网页并交互

```
步骤1: AI 调用 navigate_page → 打开网页
步骤2: AI 调用 take_snapshot → 获取页面结构
步骤3: AI 看到按钮的 uid → 调用 click(uid) 点击
步骤4: AI 调用 take_snapshot → 确认操作结果
```

**实际例子**：让 AI 帮你在网页上填写表单

```
你：帮我打开 https://example.com/form 并填写注册表单

AI 的执行过程：
1. navigate_page(url="https://example.com/form")
2. take_snapshot() → 看到表单结构：
   uid=5 textbox "用户名"
   uid=6 textbox "邮箱"
   uid=7 button "提交"
3. fill(uid="uid-5", value="jacky")
4. fill(uid="uid-6", value="jacky@example.com")
5. click(uid="uid-7")
```

### 3.2 工作流二：调试网页问题

```
步骤1: 打开问题页面
步骤2: 查看控制台错误
步骤3: 检查网络请求
步骤4: 截图记录问题
```

**实际例子**：让 AI 帮你排查页面白屏

```
你：页面白屏了，帮我看看是什么问题

AI 的执行过程：
1. take_screenshot() → 确认确实白屏
2. list_console_messages(types=["error"]) → 发现 JS 错误
3. get_console_message(msgid=1) → 查看错误详情
4. list_network_requests() → 检查是否有请求失败
5. get_network_request(reqid=3) → 发现 API 返回 500
```

### 3.3 工作流三：性能分析

```
步骤1: 开始性能追踪
步骤2: 操作页面（可选）
步骤3: 分析性能洞察
步骤4: 运行 Lighthouse 审计
```

---

## 四、29+ 工具速查

### 导航和页面管理

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `navigate_page` | 打开/后退/前进/刷新 | `url`, `type`, `ignoreCache` |
| `list_pages` | 列出所有标签页 | — |
| `select_page` | 选择当前标签页 | `pageId` |
| `new_page` | 打开新标签页 | `url` |
| `close_page` | 关闭标签页 | `pageId` |
| `resize_page` | 调整页面大小 | `width`, `height` |

### 页面查看

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `take_snapshot` | 获取页面文本快照 | `verbose`, `filePath` |
| `take_screenshot` | 截图 | `format`, `uid`, `fullPage` |

### 用户交互

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `click` | 点击元素 | `uid`, `dblClick` |
| `fill` | 填写表单 | `uid`, `value` |
| `fill_form` | 批量填写 | `elements` (数组) |
| `type_text` | 输入文本 | `text`, `submitKey` |
| `press_key` | 按键 | `key` (如 "Enter", "Control+A") |
| `hover` | 鼠标悬停 | `uid` |
| `drag` | 拖放 | `from_uid`, `to_uid` |
| `upload_file` | 上传文件 | `uid`, `filePath` |

### 调试工具

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `list_console_messages` | 查看控制台 | `types`, `pageSize` |
| `get_console_message` | 消息详情 | `msgid` |
| `list_network_requests` | 查看网络请求 | `resourceTypes` |
| `get_network_request` | 请求详情 | `reqid` |
| `evaluate_script` | 执行 JS | `function` |

### 性能和审计

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `performance_start_trace` | 开始性能追踪 | `reload`, `autoStop` |
| `performance_stop_trace` | 停止追踪 | `filePath` |
| `performance_analyze_insight` | 分析洞察 | `insightSetId`, `insightName` |
| `lighthouse_audit` | Lighthouse 审计 | `mode`, `device` |
| `take_memory_snapshot` | 堆快照 | `filePath` |

### 模拟和扩展

| 工具 | 功能 | 常用参数 |
|------|------|----------|
| `emulate` | 设备模拟 | `viewport`, `networkConditions`, `userAgent` |
| `handle_dialog` | 处理对话框 | `action` (accept/dismiss) |

---

## 五、高级技巧

### 5.1 使用 Slim 模式减少 Token

如果只需要基本操作，可以启用 Slim 模式：

```bash
npx @anthropic-ai/chrome-devtools-mcp --slim
```

Slim 模式只有 3 个工具：截图、导航、JS 执行。适合简单场景。

### 5.2 连接已有的 Chrome

```bash
# 先启动 Chrome（开启调试端口）
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# 然后连接
npx @anthropic-ai/chrome-devtools-mcp --cdp-url http://localhost:9222
```

### 5.3 初始化脚本

在每次页面加载时自动执行脚本：

```
navigate_page(
  url="https://example.com",
  initScript="window.__debug = true; console.log('Debug mode on');"
)
```

### 5.4 隔离上下文

打开新页面时使用隔离上下文（不共享 cookies）：

```
new_page(url="https://example.com", isolatedContext="test-context")
```

---

## 六、常见问题

### Q1: 工具调用超时怎么办？

默认超时时间较短。可以在启动时调整：

```bash
npx @anthropic-ai/chrome-devtools-mcp --default-timeout=30000  # 30 秒
```

### Q2: 如何同时操作多个标签页？

```
1. list_pages() → 获取所有页面和 ID
2. select_page(pageId=2) → 切换到第二个标签页
3. 在第二个标签页上操作
4. select_page(pageId=1) → 切回第一个
```

### Q3: 截图太大怎么办？

截图工具会自动处理：
- 小于 2MB → 内嵌在响应中
- 大于 2MB → 自动保存到临时文件

也可以指定保存路径：

```
take_screenshot(filePath="/tmp/screenshot.png")
```

### Q4: 如何调试 MCP 服务器本身？

```bash
DEBUG=mcp:* npx @anthropic-ai/chrome-devtools-mcp
```

---

## 七、设计原理（如果你想深入理解）

### 为什么用 Accessibility Tree 而不是 HTML？

| 维度 | HTML DOM | Accessibility Tree |
|------|----------|-------------------|
| 大小 | 大（包含所有标签） | 小（只含语义元素） |
| 语义 | 低（`<div>` 没有语义） | 高（`button`、`link`、`textbox`） |
| 稳定性 | 低（样式类名易变） | 高（角色不变） |
| AI 理解 | 需要大量上下文 | 天然结构化 |

### 为什么用 UID 而不是 CSS 选择器？

CSS 选择器依赖 HTML 结构，页面改版就会失效。UID 基于 Accessibility Tree 的 `backendNodeId`，更稳定。

### 为什么工具调用要串行（Mutex）？

浏览器操作有副作用（点击可能触发导航），并发操作可能导致不可预测的状态。

---

## 八、进一步学习

- **源码阅读顺序**：`index.ts` → `tools.ts` → `ToolDefinition.ts` → 具体工具
- **设计原则文档**：`docs/design-principles.md`
- **工具参考文档**：`docs/tool-reference.md`
- **CLI 文档**：`docs/cli.md`
