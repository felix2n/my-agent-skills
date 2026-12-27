# 异步网关请求钩子、网关中间件、路由策略

来源：https://usemagpie.ai/docs/zh/plugins（"异步网关请求钩子"、"网关中间件"、"现成的中间件"、"选项"、"运行方式"、"钩子"、"钩子出错时"、"路由与用量记录"）

## 异步网关请求钩子（`*.hooks.js`）

插件可在 Agent 请求路由前等待外部 I/O（例如召回项目上下文）。

- **声明**：`package.json` 的 `"magpie": { "hooks": "./hooks.js" }`，或 `*.hooks.js` / `.mjs` / `.ts` / `.mts` 文件（Bun 直接运行 TypeScript）。纯网关插件不需要 OpenCode 的 `main`/`exports`。
- **导出**：具名异步 `onRequest(body, ctx)`；可选 `onResponse(reply, ctx)`（输出完成后尽力投递的通知，不改回复、不阻塞流）；可选 `onSignIn(event, ctx)`（订阅账号需要重登录时通知一次，直到恢复：`event` 为 `{provider, providerName, account, state, endsAt?}`，`state` 是 `signed-out` 或 Claude 登录七天内到期的 `ending`，不含令牌）。钩子文件可只导出 `onSignIn`。
- **运行**：Bun；每个 Agent 请求一次；位于 JS 网关中间件之前；对所有供应商生效（含 Codex 自己的 ChatGPT 登录）。
  - `body`：Agent API 请求对象。
  - `ctx`：`protocol`、`model`、`stream`、`path`、`agent`、`caller`（`{agent, name, via}`，同中间件，`onRequest`/`onResponse` 都有）、`key`（请求所用的网关密钥 `{id, name}`；无密钥不存在；从不含密钥本身）、`session`、`cwd`、`query`（最后一条用户文本，不含工具结果和图片；缺失身份信息为空，HTTP Authorization 不传入）、`options`、`signal`。
- **返回**：返回对象替换请求，`undefined` 保留此前请求。改动 `model`、`stream`、客户端工具或工具选择的钩子会被**回滚**并算失败，该次请求不调用它的 `onResponse`。每个钩子收到独立副本，失败或返回 `undefined` 时丢弃原地修改；成功修改按启用顺序传给后续插件。请求钩子**不能拒绝请求**（中间件的 `ctx.reject` 可以，且在问任何供应商之前）。
- **超时**：每钩子默认 1 秒；选项 `gatewayTimeoutMs` 可设 100–30000 毫秒整数（越界取近边界）；用户没保存时用 `magpie.options` 声明的值。整条链按预算求和，限 2–10 秒（最长单个若更长以它为准）。宿主启动最多 11 秒；启动后 RPC 为链预算 + 1 秒（至少 11 秒）；启动慢不占钩子时间。
- **观测**：设置 → 插件显示选项编辑、调用次数、耗时、失败与最近结果。`ctx.report(code, bytes)` 只接受 `ready`/`empty`/`unbound`/`unauthorized`/`unavailable`/`invalid`/`skipped` 与字节数；不保存私有文本，重载后统计清零。`fetch` 应使用 `ctx.signal`。
- **失败语义**：异常、畸形返回、超时、宿主忙于启动时保留原请求。Bun 插件具有宿主权限，只安装可信代码。
- **选项**：`magpie plugin add ./my-plugin`；`magpie plugin options my-plugin '{"serverUrl":"http://127.0.0.1:8000"}'`。on/off 和选项变更触发宿主重载；**仅修改源码需主动触发配置重载**。内部标题和分类请求跳过此钩子。

## 网关中间件（`*.middleware.js`）

agent 发给 magpie 网关的每个请求在路由前经过中间件，回复返回路上也经过；对所有供应商生效（不管是不是插件提供的）。可给模型起别名、往系统提示词加内容、拒绝请求、改写/隐藏模型输出、统计流量。

```js
// alias.middleware.js
export const events = ["message_start"]

export function onRequest(body, ctx) {
  ctx.state.asked = body.model
  if (body.model === "fast") body.model = "deepseek/deepseek-chat"
  if ((ctx.options.blocked ?? []).includes(body.model)) return ctx.reject(403, "not this model")
  return body
}

export function onEvent(ev, ctx) {
  ev.message.model = ctx.state.asked  // the agent sees the name it asked for
  return ev
}
```

### 声明与限制

- 声明：`"magpie": { "middleware": "./mw.js" }` 或 `*.middleware.js` / `.mjs` 单文件。没有 `main` 也没有 `exports` 的包只是在中间件，插件宿主不加载；两者都有的包既是供应商插件也是中间件。
- **导入**：只能用相对路径导入插件目录里的文件；没有 `node_modules`，依赖须打包进文件。
- **能用什么**：标准 JavaScript 与 `console.log`（进 magpie 日志，每分钟最多 60 行）；没有定时器、`fetch`、Node API；钩子可为 `async` 但无可等待。
- **修改后**：magpie 每秒检查这些文件和 `plugins.json`，有变化就重新加载。
- **运行**：不在 Bun，而在网关进程内用 Go 写的 JavaScript 引擎 [moejs](https://github.com/MoeForge/moejs)（一次事件钩子约 1 微秒，Bun 往返几十微秒）。每个中间件只编译一次，每请求独立运行时（可并行），同一请求的各钩子共享 `ctx.state`。

### 钩子

每个钩子是具名导出，或 `export default { … }` 的成员。请求体和事件都是 **agent 自己的 API 格式**（`ctx.protocol`），不是供应商的。返回要继续发送的对象；什么都不返回按原样发送。

| 钩子 | 拿到的内容 | 返回 |
| --- | --- | --- |
| `onRequest(body, ctx)` | 路由前的请求体；改 `model` 会路由到别处 | 请求体或不返回；`ctx.reject(status, message)` 拒绝并用 Agent API 格式返回错误（不给状态码默认 403） |
| `onAccount(account, ctx)` | 一次尝试即将发往的订阅账号，此时还什么都没发：`account` 有 `ref`、`provider`、`name`、`kind`（如 `codex`、`claude`）、`model`。`ref` 代表账号但不透露它（32 个十六进制字符；每次请求、重启后相同；各中间件拿到的不同；换套餐会变）。API 密钥不调用；后续钩子里 `ctx.account` 是同一对象 | 返回 `{skip: true}` 则本次请求跳过该账号，改试下一个账号或密钥，不休息、不记错；全部跳过时 Agent 收到「没有可用的」错误且不发任何请求。其他或不返回则使用 |
| `onProvider(body, ctx)` | 请求即将发给某供应商时的请求体；`ctx.provider` 有 `id`、`name`、`account`（订阅种类如 `claude`/`antigravity`；API key 没有）、`model`、`origin`（`scheme://host[:port]`；插件型或各接口不同主机的供应商没有）。每换一个供应商再调用一次，拿到的是 `onRequest` 处理后的请求体 | 请求体或不返回；已路由好，不能再拒绝或改发别处 |
| `onEvent(event, ctx)` | 流式回复每个事件的 `data:` JSON | 事件、不返回，或 `null` 丢弃事件 |
| `onResponse(body, ctx)` | 非流式完整回复；`ctx.status` 状态码 | 回复体或不返回 |

- `export const events = ["content_block_delta"]`：让 `onEvent` 只处理这些名字的事件（仅 Anthropic Messages 和 Responses 事件有名字）。Chat Completions 和 Gemini 事件无名字，处理它们时不要写 `events`。事件只是回复一小段，一个词可能拆在两个事件中；`data: [DONE]` 行和注释直接放行；压缩过的回复原样放行。
- `ctx`：`protocol`（`anthropic`/`chat`/`responses`/`gemini`）、`model`、`stream`、`path`、`agent`、`caller`、`options`、`state`。`ctx.caller` 同供应商插件 `chat.headers` 的 `input.caller`；转来的请求 `ctx.agent` 是 `magpie`。

```js
// no-pi.middleware.js
export function onRequest(body, ctx) {
  if (ctx.caller?.agent === "pi") return ctx.reject(403, "not for Pi")
}
```

### 钩子出错时

- 超时：处理请求/账号/供应商尝试 15 秒；处理完整回复 5 秒；处理一个事件 1 秒；加载 15 秒。
- 抛异常、超时或返回别的东西都当作不存在：请求或事件按原样发送；超时的中间件在该请求余下部分不再被调用。
- 设置 → 插件显示每个中间件的钩子、调用次数、平均耗时、失败次数、最近一次错误。
- 钩子看到的是 agent 发出/收到的原始内容（发出时在 magpie 脱敏之前，返回时在还原之后）。magpie 自己的请求（会话标题、路由分类器、代搜、图片描述）不经过中间件。

### 选项

中间件从 `ctx.options` 读取设置（`plugins.json` 中该项的 `options`）。在 插件 → 已安装 点选项按钮以 JSON 编辑，或 `magpie plugin options <名字> '<json>'`（`off` 清除）。名字可以是包名、spec 或短名：`@magpie-community/middleware-model-map` 的短名是 `model-map`。从下一个请求起生效。包可在 `package.json` 的 `magpie.options` 给建议起点（保存前运行时无选项）。供应商插件的开关（如 Cursor 的 `wire_trace`）同样按此保存，`off` 恢复默认值。

## 路由策略与用量记录（`*.gateway.js`）

同一个模块可导出 `strategies` 和 `onUsage`；文件可命名 `*.gateway.js`，包可写 `"magpie": { "gateway": "./gw.js" }`。

- **`strategies[name]`**：名为 `<插件>/<name>` 的路由（插件短名，或去掉 `.gateway.js` 的文件名）；插件开着时出现在供应商、号池和分组的路由选择里。是函数 `(pool, seats, options)` 或带 `order` 的对象，返回尝试座位的顺序（下标）。座位字段：`key`、`account`、`known`、`learns`、`used`、`soon`（额度窗口刷新时间，毫秒）、`pace`、`weight`、`resting`、`tokens`（最近发给它的量）。限 5 秒；出错、超时或返回别的东西时按列表顺序。插件关后按列表顺序。
- **`onUsage(row, options)`**：每个请求结束后拿到用量记录：供应商、账号和密钥、模型、token、`ms`、`ttftMs`、状态、错误类型、费用；不含请求体、提示词、错误文本。单独运行，请求从不等它；忙到队列满时到来的记录被丢弃并计数。限 1 秒。

```js
// spread.gateway.js
export const strategies = {
  "fewest-tokens": (pool, seats) =>
    seats.map((_, i) => i).sort((a, b) =>
      (seats[a].resting - seats[b].resting) || (seats[a].tokens - seats[b].tokens)),
}

let slow = 0

export function onUsage(row, options) {
  if (row.ms > (options.slowMs ?? 30000)) {
    slow++
    console.log(`slow: ${row.provider} ${row.model} ${row.ms} ms (${slow} so far)`)
  }
}
```

```sh
magpie plugin add ./spread.gateway.js
magpie group set fast routing=spread/fewest-tokens
```

## 现成中间件（社区，`@magpie-community/middleware-*`）

| 包 | 用途 |
| --- | --- |
| `param-override` | New API `param_override`：设置/删除/移动/复制/改写请求字段，可按模型或条件，可拒绝请求 |
| `model-map` | New API `model_mapping`：按名字或 `/正则/` 把模型换成另一个名字发出；回复里仍是原模型名 |
| `system-prompt` | 给每个请求（或某些 Agent/模型）加系统提示词，放在各 API 自己的位置；`override` 覆盖原有 |
| `word-guard` | 敏感词/正则过滤：用户内容命中时拒绝或打码，也可对回复打码 |
| `think-tags` | 去掉正文开头的 `<think>…</think>`，或把 Chat 的 `reasoning_content` 放进正文 |
| `antigravity-cloak` | 拆开 Antigravity 据以拒绝 Claude Code/Agent SDK 系统提示词的词，只改发给 Antigravity 的请求 |

示例：`magpie plugin add @magpie-community/middleware-model-map`；`magpie plugin options model-map '{"mapping": {"fast": "deepseek/deepseek-chat"}}'`。
