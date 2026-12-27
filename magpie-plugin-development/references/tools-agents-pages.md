# 工具、Agent 插件与窗口页面

来源：https://usemagpie.ai/docs/zh/plugins（"给每个 Agent 的工具"、"Agent 插件"、"窗口里的页面"、"页面能请求什么"、"页面不能做什么"、"放进 magpie 自己页面里的面板"、"替代一个内置页面"、"magpie 菜单里的菜单项"）

## 给每个 Agent 的工具（OpenCode `tool` 钩子）

插件用 OpenCode 的 `tool` 钩子提供工具，magpie 把它们提供给**每个 Agent**（不只 OpenCode）：组成 magpie 自己的 MCP 服务器，地址 `http://127.0.0.1:3425/mcp/magpie/tools`（Streamable HTTP）。把该地址加到任意支持 MCP 的 Agent 即可。每个工具名为 `<插件短名>_<工具>`，如 `weather-tools_now`。

```js
import { tool } from "@opencode-ai/plugin"

export const WeatherTools = async () => ({
  tool: {
    now: tool({
      description: "某个城市现在的天气。",
      args: { city: tool.schema.string().describe("城市，例如 Berlin") },
      async execute({ city }, ctx) {
        const r = await fetch(`https://wttr.in/${encodeURIComponent(city)}?format=3`, { signal: ctx.abort })
        return await r.text()  // 文本；对象会以 JSON 发回
      },
    }),
  },
})
```

```sh
magpie plugin add ./weather-tools
claude mcp add --transport http magpie-tools http://127.0.0.1:3425/mcp/magpie/tools   # 其他 Agent 填同一地址
```

- 设置 → 插件按名字列出每个插件的工具，并可复制服务器地址。
- `args` 可为 zod 字段表（`tool.schema` 即 zod）、zod 对象或 JSON Schema 对象；magpie 在 `execute` 前校验参数，错误会写明哪个参数。
- `ctx` 同 OpenCode；`ctx.agent` 是发起调用的 Agent；每个工具最多运行 10 分钟，到时或 Agent 不再等待时 `ctx.abort` 触发。
- 返回图片：`{ output, content: [{ type: "image", data, mimeType }] }`（MCP 内容块，`data` 为 base64），或用 OpenCode 的 `attachments` 写 `data:` URL。
- **读取技能（`skills:read`）**：在 `package.json` 的 `magpie.permissions` 写 `"skills:read"` 后，`ctx.skills` 为 `[{ name, description, source, manual }]`（调用它的 Agent 在资源库里被分配的技能，按项目分配），`await ctx.readSkill(name)` 返回该技能 SKILL.md；两者都不写文件。资源库读不了时 `ctx.skills` 为 `null`、`ctx.skillsError` 说明原因。未声明的插件两者都没有。参考 `@magpie-community/tools-skills`（从资源库和 skills.sh 搜索、读取技能）。
- **服务器**：由内置插件「插件工具」提供；有已开启的插件提供工具时保持开启，关闭时不列工具、调用会说明已关闭。用网关密钥发起的调用计入该密钥限额；工具与供应商插件一样以用户权限运行，结果只回给调用它的 Agent。
- **独立服务器 / MCP 路由**：每个提供工具的插件也在资源库 MCP 页成为独立服务器（以插件短名命名，如 `search1api`），无需手动加地址；开启 MCP 路由时，其工具出现在每个接入路由的 Agent 里，名为 `search1api__search`，可按 Agent 开关或单独关掉某工具。删掉后需移除再重新添加插件才会再出现。
- **对 Agent 隐藏**：想保留供应商但不把工具给任何 Agent：插件 › 已安装 点工具行的「对 Agent 隐藏」；之后不再给任何 Agent 及连到路由的应用，更新/开关/重启后保持；点「交给 Agent」恢复。

## Agent 插件（`*.agent.js`）

为 magpie 没有内置接入的 Agent 添加一行。Agent 文件是 moejs 模块。

```js
// agent.js，由 package.json 的 "magpie": { "agent": "./agent.js" } 指定
export const agent = {
  id: "aider", name: "Aider", bin: "aider",
  config: "~/.aider.conf.yml",  // magpie 修改的文件
  model: "model",                 // 文件里模型的键
  prefix: "openai/",              // 写在 magpie 模型 id 前面
  ua: ["aider", "litellm"],
  notice: "Aider reads its settings when it starts: restart it to use the new model.",
}

export function connect({ gateway, model }) {
  return {
    "openai-api-base": gateway.v1,
    "openai-api-key": gateway.key,
    "show-model-warnings": false,
  }
}
```

```sh
magpie plugin add ./agent-aider   # 也可以是单个 *.agent.js 文件
```

### `agent` 导出字段

| 字段 | 含义 |
| --- | --- |
| `id` | Agent 页、用量、命令行里的 id：小写字母、数字、`.`、`_`、`-`。与内置 Agent 相同（`codex`、`claude` 等）会被拒绝：插件是添加 Agent，不是替换 |
| `name` | 页面显示名；不写用 `id` |
| `config` | magpie 修改的文件，会展开 `~` 和 `$VAR`；不存在时新建 |
| `format` | `json`、`yaml`、`toml` 或 `env`；文件名看不出格式时才写。TOML 键路径最后一段是其余几段所指表里的键（`"model_providers.magpie.base_url"` 即 `[model_providers.magpie]` 的 `base_url`），对象写成单独的表；解析不了的 TOML 原样不动 |
| `model` | 文件里模型的键，JSON/YAML/TOML 用点分路径（`llm.model`）。模型在 Agent 内部选（如 Raycast）时不写：该行只有连接开关、无模型选择器，`connect` 调用时不带 `model`（此插件必须有 `connect`） |
| `startup` | Agent 把新会话起始模型存在 `connect` 所写文件之外的另一个文件时用它代替 `model`：该文件的 `config`、`format`，`model` 是键，`keys` 是原样写在模型旁的键。例：`startup: { config: "~/.pig/agent/settings.json", model: "defaultModel", keys: { defaultProvider: "magpie" } }`；这一行就能选模型，断开时两个文件都还原。v0.1.3008 之前的 magpie 把这样的插件当作没写 `model`。 |
| `prefix` | 写在 magpie 模型 id 前的内层（经 LiteLLM 访问 OpenAI 兼容接口用 `openai/`）；id 本身是网关接受的 `<供应商>/<模型>` |
| `bin`、`dir` | `PATH` 上的命令与配置目录，用于判断 Agent 是否已安装 |
| `ua` | Agent 的 User-Agent 里的词，请求没带它的 key 时用于在用量里认出它 |
| `icon` | 该行图标：图标名、`https://` 或 `data:` URL；默认插件图标，再没有通用图标 |
| `notice` | 换模型后显示的提示，同内置 Agent |
| `library` | Agent 从哪里读资源库给它的东西：`instructions`（每次对话前读的 Markdown，写在文件里 magpie 的两行标记之间）、`mcp`、`mcpFormat`（`mcpFormat` 不在列表中，或写了 `mcp` 却没写 `mcpFormat`，插件不会加载）。MCP 服务器与用户自己的写在同一个文件里（用户字段保留）；技能以链接或副本放进文件夹。取消时只拿走 magpie 写的部分，文件原内容留在 magpie 备份里 |

### magpie 怎么用它

- **写入**：每个键原地修改，保留用户注释和其他键；第一次写前按原类型存原值（数字仍是数字）。文件从不整体覆盖。
- **恢复**：重新选回 Agent 自己的模型或关掉开关，每个键恢复原值，原来没有的键删除。
- **是否已接入**：存 magpie key 的键仍是该 key 时显示已接入；之后手动改过的键会指出，同内置 Agent。
- **运行方式**：与中间件一样在 magpie 进程内用 moejs 运行；只能导入插件内文件，无 Node API；`console.log` 进 magpie 日志；加载和 `connect` 各 1 秒；模块加载失败或 `connect` 抛错的插件在该行写明原因且什么都不写入。
- **声明方式**：`package.json` 写 `"magpie": { "agent": "./agent.js" }`，或 `*.agent.js`/`.mjs` 单文件。一个包可同时是供应商、中间件、Agent。市场 Agent 条目写 `"kind": "agent"`；社区包命名 `@magpie-community/agent-<name>`。
- **需要运行时的 Agent**：包可另带一个 Bun 模块作为 `main`（定时器、监视文件、把值同步进应用配置），仍是 Agent 插件：声明了 `magpie.agent` 的包不论有无 `main` 都列在 Agent 下；已安装行带 Agent 标记，只有其模块提供供应商时才同时带供应商标记。

## 窗口里的页面（`magpie.page`）

插件可在 magpie 窗口添加页面：插件打开后，侧边栏插件分组出现它的标签，排在 magpie 自带页面之后。页面就是插件文件夹里的 HTML/CSS/JS，不需要 Bun 或构建。

`package.json`：

```json
{
  "name": "magpie-usage-glance",
  "version": "0.1.0",
  "magpie": {
    "page": {
      "title": "Usage glance", "file": "page/index.html", "icon": "page/icon.svg",
      "titles": { "zh": "用量速览", "ja": "使用量の概要" }
    },
    "permissions": ["usage:summary"]
  }
}
```

`page/index.html`：

```html
<!doctype html>
<link rel="stylesheet" href="style.css">
<script src="_magpie/bridge.js"></script>   <!-- served beside every page -->
<script src="app.js" defer></script>
<p id="calls">…</p>
```

`page/app.js`：

```js
await magpie.ready                                  // 窗口主题已绘制
const s = await magpie.read("usage:summary", { period: "today" })
document.getElementById("calls").textContent = `${s.calls} calls`
const opts = await magpie.options.get()            // 本插件自己的选项
await magpie.options.set({ ...opts, hideCost: true })
```

- 打开前插件页面就在那一行显示页面和它能读什么。`page.file`、`page.icon` 是插件内路径；页面文件即 `file` 所在文件夹内文件，指向外部路径或链接不提供。
- 一个包可同时是页面、供应商、中间件、Agent；**只有页面的插件不启动插件宿主**。
- `page.titles`（及面板 `titles`）按语言代码（`zh`、`zh-TW`、`ja`、`de`）给其他语言标签名，其余用 `title`。
- 默认外观来自 bridge 注入的样式表（字体、颜色、标题、按钮、输入框、表格，`:where()` 权重 0）；自定义样式用 `--magpie-*` 变量与窗口一致。

### 页面能请求什么（bridge）

| 字段 / 调用 | 给出什么 |
| --- | --- |
| `magpie.ready` | 窗口回应后得到窗口主题；之前页面还没和 magpie 说过话，10 秒内没说显示为没有回应 |
| `magpie.theme`、`magpie.onTheme(fn)` | `{ dark, lang, tokens }`；bridge 还会在 `<html>` 设置 `data-theme`、`lang`、`color-scheme`、`--magpie-bg`、`--magpie-fg`、`--magpie-accent` 等，变化时重设 |
| `magpie.options.get()` / `.set(o)` | 插件自己在 `plugins.json` 的选项（不能是别的插件的）；`set` 传对象，返回保存后的选项，每秒最多一次 |
| `magpie.read(name, params)` | `magpie.permissions` 声明过的读取，其他拒绝（窗口拒一次、magpie 再拒一次）。`usage:summary`（`period`: `today`/`7d`/`30d`）给调用数、错误数、token、费用及前 20 个模型；`providers:list` 给每个供应商 id 和名字。**没有任何读取给密钥、账号、登录信息或请求内容** |
| `magpie.openPlugin(name)` | 打开 npm 包 `name` 的详情（带安装按钮由用户自己点），不安装任何东西；只在页面被看着且无其他对话框时可用，每 1.5 秒一次；旧版没有，先检测 `typeof magpie.openPlugin === "function"`，没有就显示包名让用户复制 |

### 页面不能做什么

- 页面在仅允许脚本的沙盒框架（`sandbox="allow-scripts"`，CSP 同样）中，有独立 origin；碰不到窗口、magpie cookie 和窗口存储。
- 策略只允许加载自己的文件：`connect-src 'none'`，没有 `fetch`、WebSocket、beacon、表单和框架。脚本必须是外部文件（`<script src>`），**不能内联**；内联样式和 `data:` 图片可以。
- WebKit（iPhone/Mac Safari、Mac/Linux 窗口）的 `'self'` 与无 scheme 源可能什么都不匹配；插件服务页面同样在 sandbox 运行，其策略应写完整源（`https://…`）；`magpie web` 发出的 CSP 响应头里 magpie 在每个 `'self'` 后补服务地址，`<meta>` 里的不会。
- 这种框架能发出的请求（`Origin: null`、框架请求、别的网站的请求）magpie API 都拒绝，所以即使没有策略页面也进不了 API。文件从 `/_magpie/plugin/<token>/` 提供，token 每次启动变化。
- 页面仍可把自己跳转到别的网站，网站接管框架；所以读取只给非机密的东西：**页面能读到的都当作公开**。
- 页面没接住的错误会显示「此页面已停止工作」和重试；脚本错误在页面只显示 `Script error.`，详细看窗口控制台。

### 放进 magpie 自己页面的面板

每个面板是插件文件夹里的小页面，bridge、读取、选项、沙盒同页面；放在卡片里，标题在上，高度随内容。未设背景时透出卡片颜色。

```json
{
  "name": "magpie-provider-notes",
  "version": "0.1.0",
  "magpie": {
    "panels": [
      { "slot": "provider", "file": "ui/notes.html", "title": "Notes" },
      { "slot": "usage", "file": "ui/spend.html", "title": "Top models today" }
    ],
    "permissions": ["usage:summary"]
  }
}
```

| `slot` | 放在哪里 | `magpie.context` |
| --- | --- | --- |
| `agents` | 「Agent」页面末尾 | `{}` |
| `usage` | 用量「概览」末尾 | `{}` |
| `settings` | 设置的「插件」标签页（有插件放面板时才出现） | `{}` |
| `provider` | 插件提供的每个 Provider 编辑页（不提供 Provider 时为每个已保存 Provider），「高级」前一行 | `{ provider: { id, name } }` |

- 一个插件最多 8 个面板。面板高度跟随 `<html>`（最高 2400px）：让页面自己决定高度，不要给 `html`/`body` 固定高度。
- 面板出错或 10 秒内没应答，在位置显示「{name} 已停止工作」和「重试」，所在页面和其他面板照常。

### 替代内置页面（`replaces`）

```json
"page": { "title": "My library", "file": "page/index.html", "replaces": "library" }
```

- `replaces` 取 `sessions`、`library`、`routing`、`usage` 之一；标签出现在内置页面原位置，指向该页面的链接都打开插件页面。
- 两插件替代同页时，插件列表靠前的替代，另一个成为独立页面；关掉插件，内置页面回来。

### magpie 菜单里的菜单项（`actions`）

有页面的插件可向 magpie 行菜单（供应商：右键；Agent：点拖动柄或右键）加菜单项，排在自带菜单项之后，按窗口语言显示。

`actions` 与 `page` 同在 `package.json` 的 `magpie` 对象下：

```json
"page": { "title": "Balance", "file": "page/index.html" },
"actions": [
  { "id": "check", "menu": "provider", "title": "Check balance", "titles": { "zh": "查余额" } }
]
```

```js
magpie.onAction(({ id, provider }) => {
  // id: "check"; provider: { id, name }
});
```

- `menu` 是 `provider` 或 `agent`；`id` 由小写字母、数字、短横线组成，≤40 字符。
- 一个插件最多 8 个菜单项；没写 `title` 用页面标题；没有页面的插件不加菜单项。
- 点菜单项会打开插件页面并告诉它点的是哪一项以及那一行的 id 和名字（别的都不给）；页面还没注册处理函数时会等注册后再送。「插件」页面会写出插件往哪些菜单加了菜单项。
