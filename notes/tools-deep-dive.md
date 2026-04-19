# Chrome DevTools MCP 工具系统深度解析

> 详细分析每个 MCP 工具的实现原理和核心代码

## 1. 工具注册机制

### 1.1 核心接口 — ToolDefinition.ts

```typescript
// 每个工具必须实现的结构
export interface ToolDefinition<Schema extends zod.ZodRawShape> {
  name: string;                    // 工具名称
  description: string;            // 工具描述（给 AI 看）
  annotations: {                  // 元数据
    category: ToolCategory;       // 分类
    readOnlyHint: boolean;        // 是否只读
    conditions?: string[];        // 启用条件
  };
  schema: Schema;                 // Zod schema（输入参数）
  handler: (request, response, context) => Promise<void>;  // 处理函数
}
```

**关键组件**：
- **Request** — 封装工具调用请求和参数
- **Response** — 响应构建器（`appendResponseLine()`, `attachImage()`, `includeSnapshot()`）
- **Context** — 运行时环境（页面管理、性能追踪、扩展管理）

### 1.2 两种工具定义方式

```typescript
// 方式1: 静态定义
export const snapshot = definePageTool({
  name: 'take_snapshot',
  schema: { ... },
  handler: async (request, response) => { ... },
});

// 方式2: 工厂函数（基于 CLI 参数动态创建）
export const evaluateScript = defineTool(cliArgs => ({
  name: 'evaluate_script',
  schema: {
    // 根据参数动态添加字段
    ...(cliArgs?.experimentalPageIdRouting ? pageIdSchema : {}),
  },
  handler: async (request, response) => { ... },
}));
```

### 1.3 Zod Schema 的威力

```typescript
schema: {
  uid: zod.string().describe('元素唯一标识'),
  dblClick: zod.boolean().optional().describe('双击'),
  includeSnapshot: zod.boolean().optional().describe('是否包含快照'),
}
```

- **类型安全** → 自动推导 TypeScript 类型
- **运行时验证** → 自动验证 AI 传入的参数
- **文档即代码** → `.describe()` 生成参数文档

---

## 2. 核心工具详解

### 2.1 快照系统 — snapshot.ts

#### take_snapshot

**原理**：基于 Chrome 的 Accessibility Tree 生成文本快照。

```typescript
export const take_snapshot = definePageTool({
  name: 'take_snapshot',
  handler: async (request, response) => {
    response.includeSnapshot({
      verbose: request.params.verbose ?? false,
      filePath: request.params.filePath,
    });
  },
});
```

**输出示例**：
```
uid=1 document
  uid=2 navigation "Main navigation"
    uid=3 link "Home"
    uid=4 link "About"
  uid=5 main "Main content"
    uid=6 button "Click me" disabled
    uid=7 textbox "Enter your name"
```

**AI 工作流**：
```
take_snapshot → 看到 uid=6 是个按钮 → click(uid="uid-6")
```

#### wait_for

等待指定文本出现，然后返回快照：
```typescript
handler: async (request, response, context) => {
  await context.waitForTextOnPage(request.params.text, timeout, page);
  response.includeSnapshot();  // 文本出现后自动返回快照
}
```

---

### 2.2 截图 — screenshot.ts

```typescript
handler: async (request, response, context) => {
  // 三种截图模式
  let pageOrHandle;
  if (request.params.uid) {
    pageOrHandle = await page.getElementByUid(request.params.uid);  // 元素截图
  } else {
    pageOrHandle = page.pptrPage;  // 整页截图
  }

  const screenshot = await pageOrHandle.screenshot({
    type: format,           // png/jpeg/webp
    fullPage: request.params.fullPage,  // 全页截图
    quality,                // 质量控制
  });

  // 智能处理：大文件保存到临时文件
  if (screenshot.length >= 2_000_000) {
    const {filepath} = await context.saveTemporaryFile(screenshot, `screenshot.${format}`);
    response.appendResponseLine(`Saved to ${filepath}`);
  } else {
    response.attachImage({mimeType, data: base64});  // 小图内嵌
  }
}
```

---

### 2.3 用户输入 — input.ts

这是最复杂的工具文件，包含 9 个交互工具。

#### click — 点击

```typescript
handler: async (request, response) => {
  const handle = await page.getElementByUid(request.params.uid);
  try {
    await page.waitForEventsAfterAction(async () => {
      await handle.asLocator().click({
        count: request.params.dblClick ? 2 : 1,  // 支持双击
      });
    });
    response.appendResponseLine('Successfully clicked');
    if (request.params.includeSnapshot) response.includeSnapshot();
  } finally {
    handle.dispose();  // 清理资源
  }
}
```

#### fill — 智能表单填写

```typescript
async function fillFormElement(uid, value, context, page) {
  const handle = await page.getElementByUid(uid);
  const aXNode = context.getAXNodeByUid(uid);

  // 智能检测：combobox → select 选项
  if (aXNode?.role === 'combobox' && hasOptionChildren(aXNode)) {
    await selectOption(handle, aXNode, value);
  } else {
    // 动态超时：输入越长等待越久
    const timeout = page.pptrPage.getDefaultTimeout() + value.length * 10;
    await handle.asLocator().setTimeout(timeout).fill(value);
  }
}
```

#### press_key — 键盘操作

```typescript
handler: async (request, response) => {
  const tokens = parseKey(request.params.key);  // "Control+Shift+R" → [R, Shift, Control]
  const [key, ...modifiers] = tokens;

  await page.waitForEventsAfterAction(async () => {
    for (const mod of modifiers) await keyboard.down(mod);   // 按下修饰键
    await keyboard.press(key);                                 // 按下主键
    for (const mod of modifiers.toReversed()) await keyboard.up(mod);  // 释放修饰键
  });
}
```

#### drag — 拖放

```typescript
handler: async (request, response) => {
  const from = await page.getElementByUid(from_uid);
  const to = await page.getElementByUid(to_uid);
  await page.waitForEventsAfterAction(async () => {
    await from.drag(to);
    await new Promise(r => setTimeout(r, 50));  // 等待动画
    await to.drop(from);
  });
}
```

---

### 2.4 页面导航 — pages.ts

#### navigate_page — 核心导航工具

```typescript
handler: async (request, response) => {
  // 对话框处理器
  page.pptrPage.on('dialog', dialog => {
    if (dialog.type() === 'beforeunload') {
      handleBeforeUnload === 'accept' ? dialog.accept() : dialog.dismiss();
    }
  });

  // 初始化脚本（在每个新文档上执行）
  if (request.params.initScript) {
    await page.pptrPage.evaluateOnNewDocument(request.params.initScript);
  }

  // 四种导航模式
  switch (type) {
    case 'url':     await page.goto(url, options); break;
    case 'back':    await page.goBack(options); break;
    case 'forward': await page.goForward(options); break;
    case 'reload':  await page.reload({...options, ignoreCache}); break;
  }
}
```

---

### 2.5 控制台 — console.ts

```typescript
// 支持的消息类型
const FILTERABLE_MESSAGE_TYPES = [
  'log', 'debug', 'info', 'error', 'warn',
  'dir', 'dirxml', 'table', 'trace',
  'assert', 'count', 'timeEnd', 'issue',
];

// 分页 + 类型过滤
handler: async (request, response) => {
  response.setIncludeConsoleData(true, {
    pageSize: request.params.pageSize,
    pageIdx: request.params.pageIdx,
    types: request.params.types,  // 按类型过滤
  });
}
```

---

### 2.6 网络监控 — network.ts

```typescript
// 支持 18 种资源类型过滤
const FILTERABLE_RESOURCE_TYPES = [
  'document', 'stylesheet', 'image', 'media', 'font',
  'script', 'xhr', 'fetch', 'websocket', 'other', ...
];

// 获取请求详情
handler: async (request, response, context) => {
  const data = await context.getDevToolsData(page);
  // 支持保存请求/响应体到文件
  if (requestFilePath) await saveRequestBody(data, requestFilePath);
  if (responseFilePath) await saveResponseBody(data, responseFilePath);
}
```

---

### 2.7 JavaScript 执行 — script.ts

```typescript
handler: async (request, response, context) => {
  // 支持元素参数传递
  const args = [];
  for (const uid of request.params.args) {
    args.push(await page.getElementByUid(uid));  // UID → JSHandle
  }

  // 自动检测执行上下文（页面/Service Worker/Frame）
  const evaluatable = await getPageOrFrame(page, frames);
  await performEvaluation(evaluatable, fnString, args, response);
}
```

**特点**：通过 UID 传递元素给 JS 函数，自动处理跨 Frame 边界。

---

### 2.8 性能分析 — performance.ts

```typescript
// 开始追踪
handler: async (request, response) => {
  await page.tracing.start({categories: [...]});  // Chrome trace categories

  if (autoStop) {
    await new Promise(r => setTimeout(r, 5000));    // 录制 5 秒
    await stopTracing(page, response, context);      // 停止并分析
  }
}

// 分析洞察
// insights 包括：LCPBreakdown, DocumentLatency, LayoutShifts 等
```

---

### 2.9 Lighthouse 审计 — lighthouse.ts

```typescript
handler: async (request, response) => {
  const categories = ['accessibility', 'seo', 'best-practices'];

  const result = mode === 'navigation'
    ? await navigation(page, url, {flags})    // 重载并审计
    : await snapshot(page, {flags});           // 当前状态审计

  // 生成 JSON + HTML 报告
  for (const format of ['json', 'html']) {
    const report = generateReport(result.lhr, format);
    await context.saveFile(report, `report.${format}`);
  }
}
```

---

### 2.10 设备模拟 — emulation.ts

```typescript
schema: {
  networkConditions: zod.enum(['Offline', 'Slow3G', 'Fast3G', 'Slow4G', 'Fast4G']),
  cpuThrottlingRate: zod.number().min(1).max(20),     // CPU 节流
  geolocation: zod.string().transform(parseGeo),       // "39.9x116.4"
  userAgent: zod.string(),                              // 自定义 UA
  colorScheme: zod.enum(['dark', 'light', 'auto']),    // 颜色方案
  viewport: zod.string().transform(parseViewport),      // "375x812x3,mobile,touch"
}
```

---

## 3. 响应格式化体系

### 构建器模式

```
工具 handler 调用 response 方法 → 收集数据 → handle() 统一输出
```

### 四大格式化器

| 格式化器 | 输入 | 输出 |
|----------|------|------|
| **SnapshotFormatter** | Accessibility Tree 节点 | 缩进文本树 |
| **ConsoleFormatter** | ConsoleMessage | `[type] text` + 详情 |
| **NetworkFormatter** | HTTPRequest | `METHOD URL Status` + 详情 |
| **IssueFormatter** | AggregatedIssue | 问题类型 + 描述 |

### 精简策略

- **大文件自动保存**：截图 ≥ 2MB → 保存文件而非内嵌
- **内容截断**：网络请求体 ≥ 10KB → 自动截断
- **分页支持**：控制台/网络请求支持分页查询
- **智能编码**：自动检测 UTF-8 内容

---

## 4. Slim 模式详解

### 精简工具集（仅 3 个）

| 工具 | 功能 |
|------|------|
| `screenshot` | 截图 |
| `navigate` | 导航 |
| `evaluate` | 执行 JS |

### SlimMcpResponse

```typescript
class SlimMcpResponse extends McpResponse {
  async handle() {
    // 忽略所有额外数据，只返回文本
    return { content: [{ type: 'text', text: this.responseLines.join('\n') }] };
  }
}
```

**设计哲学**：最小化 Token 消耗，适用于不需要完整 DevTools 能力的场景。

---

## 5. 创新特性

### 页面内工具（inPage）

允许网页**动态暴露工具**给 AI：

```javascript
// 网页端注册工具
const event = new CustomEvent('devtoolstooldiscovery');
event.respondWith = (toolGroup) => { window.__dtmcp = {toolGroup, executeTool}; };
window.dispatchEvent(event);

// AI 发现并调用
await window.__dtmcp.executeTool('inspectComponent', {componentId: 'xxx'});
```

**用例**：React DevTools 可以暴露组件检查工具，Vue DevTools 可以暴露状态管理工具。

### 事件等待机制

```typescript
async waitForEventsAfterAction(action) {
  await action();
  // 等待：网络空闲 + RAF 完成 + 微任务清空 + 最少 50ms
}
```

这确保了每次交互后页面状态稳定，AI 获得可靠的结果。

### UID-based 元素定位

传统方式（CSS 选择器）vs UID 方式：

| 方式 | 优点 | 缺点 |
|------|------|------|
| CSS 选择器 | 人类可读 | 页面变化易失效 |
| XPath | 灵活 | 复杂 |
| **UID** | **稳定、基于语义** | **依赖快照** |

UID 基于 Accessibility Tree 的 `backendNodeId`，比 DOM 选择器更稳定。
