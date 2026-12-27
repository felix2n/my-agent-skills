# 登录与请求

来源：https://usemagpie.ai/docs/zh/plugins（"登录"、"请求"、"登录状态"、"按 id 指定一个账号"）

## `auth` 钩子结构

```js
auth: {
  provider: "acme",
  methods: [ /* 登录方式 */ ],
  refreshLead: 5 * 60 * 1000, // 可选：到期前多久续期（毫秒），默认 5 分钟
  async refresh(auth, provider) { /* 可选：续期 */ },
  async loader(getAuth, provider) { /* 返回 { baseURL, apiKey, headers, fetch } */ },
  async usage(getAuth, provider) { /* 可选：见 usage-checkin-actions.md */ },
  async checkin(getAuth, provider) { /* 可选：见 usage-checkin-actions.md */ },
  async action(getAuth, provider, { id, signal }) { /* 可选：见 usage-checkin-actions.md */ },
  keysUrl: "https://acme.example/keys", // 可选：获取密钥页面
  icon: "…",           // 可选：优先于 package.json 的 magpie.icon
  maxConcurrency: 4,   // 可选：优先于 package.json 的 magpie.maxConcurrency
}
```

## 登录方式（`methods`）

### API key

```js
{ type: "api", label: "Acme API key", placeholder: "acme-…" }
```

- `label`：key 输入框标题；只写「API key」会显示成「Acme API key」。
- `placeholder`：magpie 字段，输入框提示。
- `auth.keysUrl`（或 `config` 钩子里供应商的 `keysUrl`）：创建 API 密钥的页面（http/https），输入框旁显示「获取密钥 ↗」；打开前 magpie 会向用户确认目标主机和完整地址。带用户名（`https://vendor.com@elsewhere.net`）或其他协议不显示。
- 没有 `authorize`：key 原样保存 `{type:"api", key, metadata?}`；`prompts` 的回答放 `metadata`。
- 有 `authorize(inputs)`：插件自行校验/换取 key，返回 `{type:"success", key, metadata?}` 或 `{type:"failed", error?}`。

### 浏览器 / 设备码登录（OAuth）

```js
{
  type: "oauth",
  label: "Sign in with Acme",
  async authorize(inputs) {
    const d = await startDeviceCode()
    return {
      url: d.verification_uri,                      // magpie 打开它
      instructions: `Enter the code ${d.user_code}`, // 并显示
      method: "auto",                               // "auto"：callback() 自己完成；"code"：callback(code) 用户粘贴
      async callback() {
        const t = await pollForToken(d)
        if (!t) return { type: "failed", error: "The code expired" }
        return { type: "success", refresh: t.refresh_token, access: t.access_token,
                 expires: Date.now() + t.expires_in * 1000, accountId: t.email }
      },
    }
  },
}
```

- 带 `refresh` 的成功结果保存为 `{type:"oauth", refresh, access, expires, …}`，返回的其他字段（`accountId`、`enterpriseUrl` 等）一并保存；带 `key` 保存为 API key。
- 结果里写 `provider: "other-id"` 可保存到插件负责的另一个供应商下。
- 失败结果的 `error` 显示给用户（≤500 字符）；不写只显示登录失败。`authorize` 无法开始时抛错或返回不带 `callback` 的 `{type:"failed", error}`。
- 用户取消/超时后 `callback` 返回值被丢弃，其请求也会失败；`authorize(inputs, { signal })` 与 `callback(code, { signal })` 会收到 `AbortSignal`。
- 只有带 `prompts` 的方式收到 `inputs`；没有时得到 `undefined`（同 OpenCode TUI）。

### 登录前提问（`prompts`）

```js
prompts: [
  { type: "select", key: "region", message: "Region",
    options: [{ label: "Global", value: "global" }, { label: "China", value: "cn", hint: "acme.cn" }] },
  { type: "text", key: "team", message: "Team id", placeholder: "t-…",
    when: { key: "region", op: "eq", value: "global" },   // 或 condition: (inputs) => boolean
    validate: (v) => (/^t-/.test(v) ? undefined : "Starts with t-") },
]
```

- `type`：`select` / `text` / `password`（magpie 新增，输入掩码；适合 token、PAT）。
- 依次提问；`when` 或 `condition` 为假时不出现。

## 账号

- **保存位置**：一个供应商可登录多次。第一个账号存供应商 id 下；其他存 `id#xxxxxx`。
- **命名**：依次用 `accountId`、`metadata.email`、`email`；至少保存其一。
- **重新登录**：新登录与已有账号 `accountId` 相同则替换（两边都有 `uid` 时也须相同）；都没有 id 时比较密钥是否相同；都不匹配则成新账号。
- **作用域**：为某账号发起的每次调用都在该账号作用域内：`getAuth()` 返回该账号；`client.auth.set({ path: { id: "acme" }, body })` 保存到该账号。每个账号的状态按拿到的 auth 保存，不要放模块级供应商键变量。
- **刷新**：提供 `auth.refresh` 让 magpie 自动续期；否则在 `fetch` 里刷新并用 `client.auth.set` 保存完整对象（替换不合并）。refresh token 一次性时应在 `client.auth.lock` 中续期，避免两个插件进程同时续期导致登出。

## 续期登录（`auth.refresh`，magpie 0.1.684+）

```js
async refresh(auth, provider) {  // auth 是该账号保存的登录信息
  const t = await exchange(auth.refresh)
  if (t.error === "invalid_grant")
    throw Object.assign(new Error("Acme 拒绝了登录"), { signIn: "expired" })
  return { access: t.access_token, refresh: t.refresh_token ?? auth.refresh,
           expires: Date.now() + t.expires_in * 1000 }
}
```

- 运行时机：OAuth 账号 `expires` 距现在不足 `refreshLead` 时，在该账号的 loader、`provider.models`、`auth.usage` 或请求之前运行；`expires` 为 0 或缺失不续期。
- 同一时间只续一次：一起等，最多 15 秒；超时的续期完成时照样保存。一次性 refresh token 因此不会收到两次。
- 保存：返回字段覆盖同名字段（**合并**，与 `client.auth.set` 不同），清除账号标记；无可续返回空。
- 失败：账号保持原样，请求带旧 token 继续；带 `signIn: "expired"` 标记账号，重新登录前不再尝试；其他错误 30 秒后再试。
- OpenCode 和旧版 magpie 忽略此钩子；插件要两边跑时保留 `fetch` 里的检查（magpie 下会发现 token 已新，什么都不做）。
- `getAuth()` 拿到的已是续期后的 token。

## 请求（`loader` 与 `fetch`）

`loader(getAuth, provider)` 每个账号运行一次，登录信息变化后重跑；返回 OpenCode 交给 AI SDK 的内容：

| 字段 | magpie 怎么用 |
| --- | --- |
| `baseURL` | 请求地址，优先于模型和供应商的 `api` |
| `apiKey` | 按 AI SDK 包方式发送：Anthropic `x-api-key`、Google `x-goog-api-key`、其他 `Authorization: Bearer`；API key 登录默认就是保存的 key |
| `headers` | 加到每个请求 |
| `fetch` | 发出请求；不提供时宿主用标准 `fetch` |

`fetch(input, init)` 收到的请求：

- `input`：完整 URL（基地址 + 模型 API 路径）。
- `init.method`：通常 `POST`。
- `init.headers` 顺序（后者覆盖前者）：① `apiKey` 对应的 key 头 → ② loader 的 `headers` → ③ 网关请求的头 → ④ `chat.headers` 钩子加的头。
- `init.body`：该 API 格式的 JSON 字符串（非 UTF-8 时为字节）；`model` 是 API id，`stream` 照 agent 要求。
- `init.signal`：agent 放弃请求时中止。

返回 `Response`：状态码、头、正文原样传回，正文逐块流式传输。**改写了流式正文时要去掉 `content-length` 和 `content-encoding` 头。**

### 失败与故障切换

- 非 2xx 响应就是厂商回答：限流或服务端错误会转下一账号或模型；401 标记账号。
- 账号不能用某模型：用 403 或 404 + 厂商原话回答，**不要用 401**（会被当登录失效）。
- 抛出异常：请求失败，故障切换继续。
- 尽量用该 API 自己的错误格式，让 agent 显示厂商原话。

### `chat.headers` 钩子

```js
"chat.headers": async (input, output) => {
  if (input.model.providerID === "acme") output.headers["x-acme-session"] = input.sessionID
}
```

- 每个请求运行；`input.sessionID` 是 magpie 会话 id，同一段对话各轮保持不变；适合厂商会话头或缓存头。

### 发起请求的 Agent（`input.caller`）

```js
{ agent: "claude", name: "Claude Code", via: ["MacBook-Pro"] }
```

- `input.caller.via`：请求经另一台 magpie 通过「远程 magpie」供应商转来时经过的电脑，Agent 所在电脑排第一；本机为空。转来的请求写的是第一台电脑上的 Agent。`input.agent` 仍是 `"build"`；OpenCode 不设置 `caller`，用前先判断存在。
- `fetch` 的 `init.headers` 里同样有：`x-magpie-caller-agent`、`x-magpie-caller-name`、`x-magpie-caller-via`（逗号分隔，值经百分号编码，用 `decodeURIComponent` 解开）；Agent 不在本机直接连接时还有 `x-magpie-caller-elsewhere: 1`；`x-magpie-caller-api` 是 Agent 自己的 API（`chat`、`responses`、`anthropic`、`gemini`）。
- magpie 会从插件发出的请求里去掉这些头，厂商看不到。
- 厂商把回复中途断开时，只要 Agent 的 API 不是 `chat` 就返回错误（Claude Code 和 Codex 会自己重试）。

## 登录状态

厂商拒绝某账号登录时 magpie 打标记并在恢复前不再向它发请求。默认 401 打标记、成功清除。插件可用 `X-Magpie-Sign-In` 响应头更准确说明（转发前去掉）：

| 值 | 含义 |
| --- | --- |
| `expired` | 登录被拒绝，无论状态码（有些厂商返回 403 或 502） |
| `kept` | 账号保持原样（该 401 说的是别的问题） |
| `renewed` | 登录已续期：清除标记，无论请求随后遇到什么 |

- 没有该头的 401，若正文只说模型不可用（「model … not available」、`model_not_found`、「模型不支持」）而未提 token/key/session/登录，按 `kept` 处理；既提模型又说 token 无效的 401 仍标记账号。
- `fetch` 或 `provider.models` 里抛出带 `signIn: "expired"` 的错误效果相同：

```js
throw Object.assign(new Error("Acme refused the sign-in; sign in again"), { signIn: "expired" })
```

## 按 id 指定一个账号测试

- `GET /v1/magpie/accounts` 列出每个供应商的每个账号和 API key：`provider`、`id`（key 的 id 是指纹，不是 key 本身）、`kind`（`account` 或 `key`）、`label`、`on`、`pin`；不含任何 key 或 token。`?provider=<id>` 只列一个供应商。
- 把 `pin` 放进 `X-Magpie-Account` 头发请求：只试该账号，不路由、不切换，失败时原样返回厂商错误；关闭的账号/key（`on: false`）也能指定，只这一次请求发给它，路由照常不用它，失败也不让它休息。受模型/账号/限额约束的网关 key 指定关闭账号得 403。
- `?models=1`：每账号加 `models`（该账号可请求的全部模型 id，不只前 24 个）；`?models=full`：每项与 `/v1/models` 字段相同（`id`、`display_name`、`reasoning_levels`、`context_window`、`pricing` 等）。请求时写成 `<供应商>/<id>`。

```js
const base = "http://" + process.env.MAGPIE_ADDR
const { data } = await (await fetch(base + "/v1/magpie/accounts")).json()
const res = await fetch(base + "/v1/chat/completions", {
  method: "POST",
  headers: { authorization: "Bearer magpie", "content-type": "application/json",
    "x-magpie-account": encodeURIComponent(data[0].pin) },
  body: JSON.stringify({ model: "openai/gpt-5.5", messages: [{ role: "user", content: "ping" }] }),
})
```
