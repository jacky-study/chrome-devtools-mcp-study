# Chrome DevTools MCP 架构全面研究报告

> 研究 ChromeDevTools/chrome-devtools-mcp 项目的完整架构设计

## 1. 项目概述

### 项目定位

Chrome DevTools MCP 是一个 **MCP (Model Context Protocol) 服务器**，让 AI 编码代理（如 Gemini、Claude、Cursor、Copilot）能够通过 Chrome DevTools Protocol 控制和检查 Chrome 浏览器。

**一句话理解**：它是连接大语言模型和浏览器的桥梁，让 AI 能像人一样操作浏览器。

### 解决的核心问题

| 问题 | 说明 |
|------|------|
| AI 无法操作浏览器 | AI 代理无法直接点击按钮、填写表单、查看网络请求 |
| 缺乏标准化接口 | 没有统一的协议让 AI 访问 DevTools 的强大功能 |
| 调试能力缺失 | AI 无法进行性能分析、内存分析、网络监控等 |

### 核心价值

- **统一的浏览器控制接口**：通过 MCP 协议提供标准化工具集
- **完整的 DevTools 能力**：集成性能分析、网络监控、调试、Lighthouse
- **AI 优化设计**：返回语义化摘要而非原始数据，优化 Token 消耗
- **可靠的操作自动化**：基于 Puppeteer，自动等待操作结果

### 基本信息

| 属性 | 值 |
|------|-----|
| 开发者 | Google LLC |
| 许可证 | Apache-2.0 |
| 版本 | 0.21.0 |
| Stars | 33,530 |
| 技术栈 | TypeScript + Node.js + Puppeteer + CDP |

---

## 2. 架构设计

### 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                    AI 编码代理层                           │
│        (Claude, Gemini, Cursor, Copilot 等)              │
└───────────────────────┬─────────────────────────────────┘
                        │ MCP 协议 (stdio)
                        ▼
┌─────────────────────────────────────────────────────────┐
│               Chrome DevTools MCP Server                 │
├─────────────────────────────────────────────────────────┤
│  Tool Registration  │  Request/Response  │   Context    │
│  - 29+ Tools        │  - McpResponse     │  - McpContext│
│  - ToolDefinition   │  - Formatters      │  - Browser   │
│  - Categories       │  - Slim 模式       │  - Pages     │
└───────────────────────┬─────────────────────────────────┘
                        │ Chrome DevTools Protocol (CDP)
                        ▼
┌─────────────────────────────────────────────────────────┐
│                 Puppeteer 抽象层                          │
│           (浏览器自动化 & CDP 客户端)                      │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                    Chrome 浏览器                          │
│        (DevTools Protocol + Accessibility Tree)          │
└─────────────────────────────────────────────────────────┘
```

### 核心模块说明

#### 入口文件和启动流程

1. **入口**: `src/bin/chrome-devtools-mcp.ts` → `src/bin/chrome-devtools-mcp-main.ts`
2. **启动流程**:
   ```
   解析 CLI 参数 → 创建 McpContext → 连接浏览器 → 注册工具 → 启动 MCP Server
   ```
3. **核心文件**:
   - `src/index.ts` — MCP Server 入口，注册所有工具
   - `src/browser.ts` — 浏览器连接管理
   - `src/McpContext.ts` — 全局上下文，管理页面、扩展、性能追踪

#### 核心抽象层

| 类 | 文件 | 职责 |
|-----|------|------|
| **McpContext** | `src/McpContext.ts` | 全局上下文，管理页面、扩展、性能追踪、遥测 |
| **McpPage** | `src/McpPage.ts` | 单页面抽象，封装 Puppeteer Page + 快照 + 事件监听 |
| **PageCollector** | `src/PageCollector.ts` | 页面收集器，管理多标签页 |
| **DevToolsConnectionAdapter** | `src/DevToolsConnectionAdapter.ts` | DevTools 连接适配器，桥接 CDP 和 MCP |
| **McpResponse** | `src/McpResponse.ts` | 响应构建器，收集和格式化工具输出 |
| **Mutex** | `src/Mutex.ts` | 互斥锁，确保工具调用串行执行 |

#### 浏览器连接管理

`browser.ts` 负责：
- 启动/连接 Chrome 浏览器
- 通过 `DevToolsConnectionAdapter` 建立连接
- 管理浏览器生命周期（启动、关闭、重启）
- 支持 `--cdp-url` 连接已有浏览器

---

## 3. MCP 协议实现

### 工具注册机制

#### 定义工具

```typescript
// src/tools/ToolDefinition.ts
export function definePageTool<Schema extends zod.ZodRawShape>(
  definition: PageToolDefinition<Schema>
): DefinedPageTool<Schema>;
```

每个工具定义包含：
- `name` — 工具名称（如 `click`, `take_snapshot`）
- `description` — 工具描述（给 AI 看的说明）
- `schema` — Zod schema 定义输入参数
- `annotations` — 元数据（分类、只读标记、条件启用）
- `handler` — 处理函数

#### 注册所有工具

```typescript
// src/tools/tools.ts
export const createTools = (args: ParsedArguments) => {
  const rawTools = args.slim
    ? Object.values(slimTools)  // Slim 模式：只有 3 个工具
    : [
        ...Object.values(consoleTools),
        ...Object.values(emulationTools),
        // ... 所有工具类别
      ];
  return tools.sort((a, b) => a.name.localeCompare(b.name));
};
```

#### 工具分类

```typescript
// src/tools/categories.ts
export enum ToolCategory {
  INPUT = 'input',           // 用户输入交互
  NAVIGATION = 'navigation', // 页面导航
  EMULATION = 'emulation',   // 设备模拟
  PERFORMANCE = 'performance', // 性能分析
  NETWORK = 'network',       // 网络监控
  DEBUGGING = 'debugging',   // 调试工具
  EXTENSIONS = 'extensions', // 扩展管理
  IN_PAGE = 'in-page',       // 页面内工具
}
```

### 完整工具清单

| 分类 | 工具名 | 功能 |
|------|--------|------|
| **快照** | `take_snapshot` | 基于 Accessibility Tree 生成页面文本快照 |
| **快照** | `wait_for` | 等待指定文本出现在页面 |
| **截图** | `take_screenshot` | 截取页面/元素截图 |
| **输入** | `click` | 点击元素（支持双击） |
| **输入** | `fill` | 填写表单（智能识别 combobox） |
| **输入** | `fill_form` | 批量填写表单 |
| **输入** | `type_text` | 键盘输入文本 |
| **输入** | `press_key` | 按键/组合键 |
| **输入** | `hover` | 鼠标悬停 |
| **输入** | `drag` | 拖放元素 |
| **输入** | `upload_file` | 文件上传 |
| **导航** | `navigate_page` | URL 导航/后退/前进/刷新 |
| **导航** | `list_pages` | 列出所有页面 |
| **导航** | `select_page` | 选择当前页面 |
| **导航** | `new_page` | 打开新页面 |
| **导航** | `close_page` | 关闭页面 |
| **导航** | `resize_page` | 调整页面尺寸 |
| **导航** | `handle_dialog` | 处理浏览器对话框 |
| **控制台** | `list_console_messages` | 列出控制台消息 |
| **控制台** | `get_console_message` | 获取消息详情 |
| **网络** | `list_network_requests` | 列出网络请求 |
| **网络** | `get_network_request` | 获取请求详情 |
| **脚本** | `evaluate_script` | 执行 JavaScript |
| **性能** | `performance_start_trace` | 开始性能追踪 |
| **性能** | `performance_stop_trace` | 停止性能追踪 |
| **性能** | `performance_analyze_insight` | 分析性能洞察 |
| **Lighthouse** | `lighthouse_audit` | Lighthouse 审计 |
| **内存** | `take_memory_snapshot` | 堆快照 |
| **模拟** | `emulate` | 设备模拟（网络/CPU/地理/UA/视口/颜色） |
| **投屏** | `screencast` | 屏幕广播 |
| **扩展** | `install_extension` 等 | 扩展管理 |
| **页面内** | `list_in_page_tools` / `execute_in_page_tool` | 页面自定义工具 |

### 请求/响应处理

#### McpResponse 响应构建器

```typescript
class McpResponse {
  // 响应构建方法
  appendResponseLine(text: string)     // 添加文本行
  attachImage(imageData)               // 附加图片
  includeSnapshot(params?)             // 包含页面快照
  setIncludeNetworkRequests(...)       // 包含网络数据
  setIncludeConsoleData(...)           // 包含控制台数据
  attachLighthouseResult(...)          // 附加 Lighthouse 结果
  attachTraceInsight(...)              // 附加性能洞察

  // 最终输出
  async handle(): Promise<{content, structuredContent}>
}
```

#### 格式化器体系

| 格式化器 | 文件 | 职责 |
|----------|------|------|
| SnapshotFormatter | `formatters/SnapshotFormatter.ts` | 格式化 Accessibility Tree 快照 |
| ConsoleFormatter | `formatters/ConsoleFormatter.ts` | 格式化控制台消息 |
| NetworkFormatter | `formatters/NetworkFormatter.ts` | 格式化网络请求/响应 |
| IssueFormatter | `formatters/IssueFormatter.ts` | 格式化 DevTools 问题 |

### Slim 模式

**精简工具集**，只有 3 个工具：截图、导航、脚本执行。

**精简策略**：
- 不生成快照
- 不监听网络/控制台
- 不支持交互操作
- 响应只包含文本，不含结构化数据

**适用场景**：仅需简单页面操作、减少 Token 消耗

---

## 4. 浏览器控制能力

### 快照系统

**两种"看"页面的方式**：

| 工具 | 原理 | 输出 |
|------|------|------|
| `take_snapshot` | Accessibility Tree | 文本（带 uid 的元素树） |
| `take_screenshot` | 屏幕像素 | 图片（PNG/JPEG/WebP） |

**快照的核心价值**：为 AI 提供结构化的页面理解，每个元素有唯一 `uid` 用于后续交互。

### 用户交互

**基于 uid 的元素定位策略**：

```
1. take_snapshot → 获取页面元素和 uid
2. click(uid="uid-3") → 通过 uid 定位并点击
```

**智能交互特性**：
- 自动检测表单类型（combobox 特殊处理）
- 动态超时（根据输入长度调整）
- 事件等待机制（确保操作完成后返回）

### JavaScript 执行

`evaluate_script` 支持：
- 在页面/Service Worker/Frame 中执行
- 通过 uid 传递元素给函数
- 自动 JSON 序列化返回值

### 性能分析

- **Performance Trace**: Chrome DevTools 追踪 + CrUX 数据
- **Lighthouse**: 可访问性/SEO/最佳实践审计
- **内存分析**: 堆快照

---

## 5. 高级特性

### 多标签页管理

`PageCollector` 管理 Chrome 的多个标签页：
- 自动检测新打开的页面
- 支持选择、切换、关闭页面
- 每个页面独立的快照和事件监听

### Daemon 模式

`src/daemon/` 目录实现了守护进程模式：
- `daemon.ts` — 服务端，管理浏览器实例
- `client.ts` — 客户端，连接到守护进程

**用途**：复用浏览器实例，避免每次启动新浏览器。

### 扩展支持

支持安装和管理 Chrome 扩展：
- 加载/卸载扩展
- 列出已安装扩展
- 触发扩展操作

### 页面内工具

创新的 `inPage` 机制，允许页面**动态暴露自定义工具**：

```
页面注册工具 → AI 发现工具 → AI 调用工具
```

### 遥测系统

`src/telemetry/` 目录实现了完整的遥测：
- `ClearcutLogger` — Google Clearcut 日志
- `WatchdogClient` — 监控客户端
- `tool_call_metrics.json` — 工具调用统计

---

## 6. 设计模式

### 使用的设计模式

| 模式 | 应用位置 | 说明 |
|------|----------|------|
| **工厂模式** | ToolDefinition | 支持静态定义和工厂函数两种工具创建方式 |
| **构建器模式** | McpResponse | 逐步构建复杂响应 |
| **策略模式** | Formatters | 不同数据类型使用不同格式化策略 |
| **适配器模式** | DevToolsConnectionAdapter | 适配 CDP 到 MCP |
| **观察者模式** | 事件监听 | 网络请求、控制台消息的实时监听 |
| **互斥锁** | Mutex | 确保工具调用串行执行 |

### 工具定义模式

```typescript
// 所有工具遵循统一模式
export const toolName = definePageTool({
  name: 'tool_name',
  description: '...',
  annotations: { category: ToolCategory.XXX, readOnlyHint: true/false },
  schema: { /* Zod schema */ },
  handler: async (request, response, context) => {
    // 1. 获取元素/页面
    // 2. 执行操作
    // 3. 构建响应
  },
});
```

### 错误处理策略

- 使用 Puppeteer 的内置超时和错误机制
- `handleActionError` 统一处理交互错误
- 资源自动清理（`handle.dispose()`）

---

## 7. 技术栈分析

### 核心依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `@modelcontextprotocol/sdk` | 1.29.0 | MCP 协议 SDK |
| `puppeteer` | 24.40.0 | 浏览器自动化 |
| `lighthouse` | 13.0.3 | 性能审计 |
| `zod` | (随 SDK) | Schema 定义和验证 |
| `debug` | 4.4.3 | 调试日志 |
| `yargs` | 18.0.0 | CLI 参数解析 |

### 构建和打包

- **TypeScript** → `tsc` 编译
- **Rollup** → 打包成单文件（含 Lighthouse bundle）
- **输出**：`build/src/` 目录
- **入口**：`chrome-devtools-mcp` 和 `chrome-devtools` 两个 CLI

### 测试策略

- 使用自定义测试运行器 (`scripts/test.mjs`)
- 快照测试（`.snapshot` 文件）
- E2E 测试 (`tests/e2e/`)
- 单元测试与工具测试分离

---

## 8. 关键学习要点

### 对 MCP 开发者的启示

1. **工具定义要清晰**：每个工具的 description 是给 AI 看的，要写清楚
2. **响应要精简**：使用摘要而非原始数据，节省 Token
3. **使用 Zod 定义 Schema**：自动验证 + 类型推导
4. **区分只读和修改操作**：通过 `readOnlyHint` 标记
5. **支持条件工具**：根据 CLI 参数动态启用工具

### 对浏览器自动化的启示

1. **Accessibility Tree 是最好的页面表示**：结构化、语义化、轻量
2. **UID-based 定位**：比 CSS 选择器更稳定
3. **事件等待机制**：确保操作完成后再继续
4. **智能表单处理**：自动识别控件类型
5. **多 Frame 支持**：自动处理 iframe 边界
