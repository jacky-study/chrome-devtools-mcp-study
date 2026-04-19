# Skill 模板：MCP 工具系统设计模式

> 从 chrome-devtools-mcp 提取的可复用设计模式

## 模式一：Zod Schema + defineTool 工具注册

### 适用场景

需要为 AI 代理注册标准化工具的 MCP 服务器。

### 核心代码

```typescript
import {z} from 'zod';

// 1. 定义工具接口
interface ToolDefinition<Schema extends z.ZodRawShape> {
  name: string;
  description: string;  // 给 AI 看的说明
  annotations: {
    category: string;
    readOnlyHint: boolean;
  };
  schema: Schema;
  handler: (request: Request<Schema>, response: Response, context: Context) => Promise<void>;
}

// 2. 工具注册函数
function defineTool<Schema extends z.ZodRawShape>(def: ToolDefinition<Schema>) {
  return def;
}

// 3. 定义具体工具
const myTool = defineTool({
  name: 'my_tool',
  description: '做某件事的工具',
  annotations: {category: 'general', readOnlyHint: false},
  schema: {
    param1: z.string().describe('参数1的说明'),
    param2: z.number().optional().describe('可选参数2'),
  },
  handler: async (request, response, context) => {
    const {param1, param2} = request.params;
    // 执行操作
    response.appendResponseLine(`结果: ${param1}`);
  },
});
```

### 关键要点

1. **Zod schema 同时提供**：运行时验证 + TypeScript 类型推导 + AI 参数文档
2. **description 是给 AI 看的**：要写清楚功能、参数含义、使用场景
3. **annotations 提供元数据**：分类、只读标记等
4. **handler 接收三个参数**：request（输入）、response（输出构建器）、context（运行环境）

---

## 模式二：响应构建器（Builder Pattern）

### 适用场景

工具输出内容复杂，可能包含文本、图片、结构化数据等多种类型。

### 核心代码

```typescript
class McpResponse {
  #lines: string[] = [];
  #images: ImageData[] = [];
  #extraData: Map<string, unknown> = new Map();

  // 添加文本行
  appendResponseLine(text: string): this {
    this.#lines.push(text);
    return this;
  }

  // 附加图片
  attachImage(image: ImageData): this {
    this.#images.push(image);
    return this;
  }

  // 包含额外数据
  includeExtra(key: string, data: unknown): this {
    this.#extraData.set(key, data);
    return this;
  }

  // 构建最终输出
  async build(): Promise<ToolOutput> {
    const content: Content[] = [];

    // 文本内容
    if (this.#lines.length > 0) {
      content.push({type: 'text', text: this.#lines.join('\n')});
    }

    // 图片内容
    for (const img of this.#images) {
      content.push({type: 'image', data: img});
    }

    return {
      content,
      structuredContent: Object.fromEntries(this.#extraData),
    };
  }
}
```

### 关键要点

1. **构建器链式调用**：`response.appendLine(...).attachImage(...).includeExtra(...)`
2. **延迟构建**：先收集数据，最后统一格式化
3. **多格式输出**：同时支持文本、图片、结构化数据
4. **条件输出**：handler 可以根据需要选择性添加内容

---

## 模式三：工厂函数工具定义

### 适用场景

工具定义需要根据配置参数动态调整（如 CLI 参数、环境变量）。

### 核心代码

```typescript
// 工厂函数：接收配置，返回工具定义
function createTools(config: AppConfig) {
  return [
    // 基础工具（始终可用）
    basicTool,

    // 条件工具（根据配置启用）
    ...(config.enableNetwork ? [networkTool] : []),
    ...(config.enablePerformance ? [performanceTool] : []),

    // 动态 schema 工具
    defineTool(cliArgs => ({
      name: 'evaluate',
      schema: {
        code: z.string(),
        // 根据配置添加额外参数
        ...(cliArgs?.experimentalFeature ? {
          context: z.string().optional().describe('执行上下文'),
        } : {}),
      },
      handler: async (request, response) => { /* ... */ },
    })),
  ];
}
```

### 关键要点

1. **静态定义 + 工厂函数**：两种方式灵活混用
2. **条件工具**：根据配置动态启用/禁用
3. **动态 schema**：根据配置添加/移除参数
4. **按名称排序**：工具列表始终有序

---

## 模式四：格式化器体系（Strategy Pattern）

### 适用场景

需要将不同类型的原始数据格式化为 AI 友好的输出。

### 核心代码

```typescript
// 格式化器接口
interface Formatter<T> {
  format(data: T): string;
  formatDetailed(data: T): string;
}

// 快照格式化器
class SnapshotFormatter implements Formatter<AccessibilityNode> {
  format(node: AccessibilityNode): string {
    return this.#formatNode(node, 0);
  }

  #formatNode(node: AccessibilityNode, depth: number): string {
    const indent = '  '.repeat(depth);
    const attrs = [node.role, node.name ? `"${node.name}"` : '', ...node.states];
    const line = `${indent}${node.id} ${attrs.filter(Boolean).join(' ')}`;

    return line + '\n' + node.children.map(c => this.#formatNode(c, depth + 1)).join('');
  }
}

// 网络格式化器
class NetworkFormatter implements Formatter<HTTPRequest> {
  format(req: HTTPRequest): string {
    return `${req.method()} ${req.url()} → ${req.response()?.status() || 'Failed'}`;
  }

  formatDetailed(req: HTTPRequest): string {
    return `Request: ${req.method()} ${req.url()}
Headers: ${JSON.stringify(req.headers(), null, 2)}
Body: ${req.postData() || '<empty>'}
Response: ${req.response()?.status()}
Body: ${this.#truncateBody(req.response()?.body())}`;
  }

  #truncateBody(body?: string): string {
    if (!body) return '<empty>';
    return body.length > 10000 ? body.slice(0, 10000) + '...[truncated]' : body;
  }
}
```

### 关键要点

1. **统一接口**：所有格式化器遵循相同接口
2. **双模式**：简洁模式 + 详细模式
3. **智能截断**：大内容自动截断，节省 Token
4. **延迟加载**：详细数据按需获取

---

## 模式五：事件等待机制

### 适用场景

需要在浏览器操作后等待页面稳定。

### 核心代码

```typescript
async function waitForEventsAfterAction(
  page: Page,
  action: () => Promise<unknown>,
): Promise<void> {
  // 1. 执行操作
  await action();

  // 2. 等待网络空闲
  await page.waitForNetworkIdle({idleTime: 500});

  // 3. 等待所有微任务和动画帧完成
  await page.evaluate(() => new Promise<void>(resolve => {
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        resolve();
      });
    });
  }));

  // 4. 额外等待（确保渲染完成）
  await new Promise(resolve => setTimeout(resolve, 50));
}
```

### 关键要点

1. **先操作，后等待**：确保操作执行后再检查状态
2. **多维度等待**：网络 + 渲染 + 时间
3. **双层 RAF**：确保动画帧完成
4. **最小延迟**：50ms 保底等待

---

## 模式六：Slim 模式（降级策略）

### 适用场景

需要支持轻量级使用模式，减少资源消耗。

### 核心代码

```typescript
// Slim 响应：只返回文本
class SlimResponse extends FullResponse {
  override includeSnapshot() { /* 忽略 */ }
  override includeNetworkData() { /* 忽略 */ }
  override includeConsoleData() { /* 忽略 */ }

  override async build() {
    return {
      content: [{type: 'text', text: this.#lines.join('\n')}],
    };
  }
}

// 根据模式选择工具集和响应类
function createServer(config: Config) {
  const tools = config.slim ? getSlimTools() : getFullTools();
  const responseClass = config.slim ? SlimResponse : FullResponse;
  return new McpServer(tools, responseClass);
}
```

### 关键要点

1. **继承覆写**：子类通过覆写方法实现降级
2. **工具精简**：Slim 模式只保留核心工具
3. **响应精简**：忽略不需要的数据收集
4. **配置驱动**：一个参数切换模式

---

## 模式七：页面内工具（可扩展工具系统）

### 适用场景

允许第三方（如页面本身）动态注册工具。

### 核心代码

```typescript
// 发现工具
async function discoverInPageTools(page: Page): Promise<ToolGroup[]> {
  return await page.evaluate(() => {
    return new Promise(resolve => {
      const event = new CustomEvent('devtoolstooldiscovery');
      event.respondWith = (toolGroup) => {
        resolve(toolGroup);
      };
      window.dispatchEvent(event);

      // 超时无响应则返回空
      setTimeout(() => resolve([]), 1000);
    });
  });
}

// 执行工具
async function executeInPageTool(page: Page, toolName: string, args: unknown) {
  return await page.evaluate((name, args) => {
    return window.__dtmcp.executeTool(name, args);
  }, toolName, args);
}
```

### 关键要点

1. **事件驱动发现**：通过 CustomEvent 通信
2. **约定协议**：页面和 MCP 服务器约定 `respondWith` 接口
3. **超时保护**：页面不响应时优雅降级
4. **安全执行**：所有调用在页面沙箱中

---

## 组合使用示例

```typescript
// 完整的 MCP 工具服务器骨架
import {McpServer} from '@modelcontextprotocol/sdk';
import {z} from 'zod';

const server = new McpServer({name: 'my-browser-tools', version: '1.0.0'});

// 模式一：注册工具
server.tool(
  'interact',
  {action: z.string(), target: z.string().optional()},
  async (params) => {
    // 模式二：构建响应
    const response = new McpResponse();

    // 模式五：等待事件
    await waitForEventsAfterAction(page, async () => {
      await performAction(params.action, params.target);
    });

    response.appendLine(`Action completed: ${params.action}`);
    response.includeSnapshot();

    return response.build();
  }
);
```
