# 供应商与模型

来源：https://usemagpie.ai/docs/zh/plugins（"供应商与模型"、"模型负载"、"供应商 id"）

## 声明供应商（`config` 钩子）

供应商 id 即 `auth.provider`。若 [models.dev](https://models.dev/) 收录该 id，magpie 以其为起点（同 OpenCode）；否则在 `config` 钩子中声明，务必用 `??=` 避免覆盖用户 `plugins.json` 配置：

```js
config: async (cfg) => {
  cfg.provider ??= {}
  cfg.provider["acme"] ??= {
    name: "Acme",
    npm: "@ai-sdk/anthropic",           // 模型使用的 API
    api: "https://api.acme.example/v1", // 请求地址，除非 loader 另有指定
    models: {
      "acme-large": {
        name: "Acme Large",
        id: "acme-large-2026-09",       // API 接受的 id，与键不同时填
        limit: { context: 400000, output: 64000 },
        reasoning: true,
        tool_call: true,
        modalities: { input: ["text", "image"] },
        cost: { input: 3, output: 15, cache_read: 0.3 }, // 每百万 token 美元价；套餐可不填
        variants: { low: {}, medium: {}, high: {} },       // 推理强度
      },
    },
  }
}
```

- 模型可写 `provider: { npm, api }` 使用不同于供应商的 API/地址；可写 `headers`、`options`、`disabled: true`。
- 请求体里的 `model` 是模型的 API id：有 `id` 用 `id`，否则用键名。
- 请求地址优先级：`loader.baseURL` → 模型 `provider.api` → 供应商 `api` → AI SDK 默认地址。

### 转发 magpie 认识的厂商

若供应商 `api` 是 magpie 有预设的厂商 API（`https://api.mistral.ai/v1`、`https://api.deepseek.com/v1`、`https://openrouter.ai/api/v1` 等），magpie 会套用对该厂商的处理（Mistral thinking 片段替代 `reasoning_content`、DeepSeek/xAI schema 规则、OpenRouter 免费池等），无需额外配置；读的是你给的 base URL，即使 `loader.baseURL` 指向别处。不在预设主机、`localhost` 或局域网地址不套用。

### 自己能联网搜索的上游

- 转发 Anthropic / OpenAI 官方 API（自己执行托管搜索工具）时，在 `config` 钩子给供应商设 `searches: true`：客户端的联网搜索（Claude Code WebSearch、Codex `web_search`）原样发到你的 `fetch`，仅作用于该供应商走 Anthropic 或 Responses 的模型，不再经过 magpie 代搜；Chat 模型不受影响。
- 仅部分模型支持时，在模型上设 `searchTool: true`（`config` 或 `models` 钩子列表皆可）。magpie 也可手动指定它替其他模型搜索。

### 要求按 agent 原样发送的上游

若转发服务会检查 agent 发出的原始内容（请求头、`?beta=true`、body 原始字节），在 `config` 钩子给供应商设 `passthrough: true`。

### 其他供应商字段

- `keysUrl`：供应商创建 API 密钥的页面（http/https），显示"获取密钥 ↗"（见 `auth-and-requests.md`）。
- `searches: true`、`passthrough: true`：见上。

## 每个账号的模型（`provider` 钩子）

模型因账号而异时：

```js
provider: {
  id: "acme",
  async models(provider, { auth }) {
    // provider.models：models.dev 和 config 钩子给出的模型，以 id 为键
    // auth：该账号的登录信息，同 plugin-auth.json
    return { "acme-large": { ...provider.models["acme-large"], name: "Acme Large" } }
  },
}
```

- magpie 为每个账号调用一次（在账号作用域、经其代理）；每个账号只承接它列出的模型，低档套餐账号不会收到没有的模型。
- 模型是 OpenCode 的 `Model`：`id`、`name`、`api: {id, url, npm}`、`limit: {context, input?, output}`、`capabilities: {reasoning, toolcall, attachment, input: {text, image, …}}`、`cost: {input, output, cache: {read, write}}`、`variants`、`release_date`、`status`。最省事是展开 `provider.models` 再改字段；`status: "deprecated"` 不显示。
- magpie 额外读取（OpenCode 忽略）：
  - `free: true`：套餐免费提供，不占额度。**只有这个字段**让模型算免费；不要从 `rate` 推断，按厂商说法（列表标免费或 $0）设置。
  - `rate`：每次请求消耗的点数倍率，数字（`0.5`）或 `"x0.5"`；`0` 视为未给倍率，不是免费。
  - `rateWas`：优惠前的倍率。
  - `tag`：区分模型的小字（如 `"1M 上下文"`、`"能看图"`），纯文本，去首尾空白，≤16 字符，每模型一个，显示在模型负载旁；运行中可用 `input.magpie.tag` 改。
  - `serviceTiers`：服务档位 id 数组（如 `["priority", "ultrafast"]`），写入 Codex 模型列表（`priority` 显示为 Fast）；Chat/Responses 请求选了档位会带 `service_tier` 到你的 `fetch`；magpie 转换协议的请求不会发未列出的档位。
  - `variants` 的键在模型支持推理时成为推理强度。

### 连不上厂商时

以下任一情况 magpie 保留原有列表：

- 请求失败后原样返回 `provider.models`；
- 抛出异常；
- 返回自己的列表并设置 `list[Symbol.for("magpie.fellBack")] = true`。

编辑器会在账号模型下说明原因：错误消息，或 `list[Symbol.for("magpie.fellBackWhy")]`（一句可照做的话，如 `"agy isn't signed in…"`）；都没有时说明最后请求结果或没能拿到列表。标记仍需设为 `true`（旧版 magpie 只读标记）。

登录失效时抛带 `signIn: "expired"` 的错误，账号会被标记需重新登录（见 `auth-and-requests.md`）。

## 模型负载（`magpie.load`）

供应商会排队时，用 `input.magpie.load(provider, loads)` 报告模型繁忙度（magpie 专属；OpenCode 没有）：

```js
export default async (input) => {
  const report = async () => {
    const r = await fetch(`${BASE}/load`).then((r) => r.json()).catch(() => null)
    if (r) input.magpie?.load?.("acme", { "acme-large": r.large, "acme-small": r.small })
  }
  report()
  setInterval(report, 60_000) // 五分钟内须再报，否则负载回到未知
  return { auth: { /* … */ } }
}
```

- 取值：100 表示满载；会排队的可报 >100（200 为两倍）；<0 按 0，>10000 按 10000；其他值（字符串、`NaN`）丢弃。模型 id 不区分大小写，`model@256k` 未单独报时用所属模型的负载。一次最多 1000 个模型，返回收下的个数。`provider` 非字符串或 `loads` 非对象抛 `TypeError`。
- 按账号：`input.magpie.load(provider, loads, { account })`，`account` 来自该账号请求里的 `input.magpie.account(provider)`；每账号各存各的，无自己负载的账号用供应商整体负载。不属于该供应商的账号抛 `TypeError`。不带 `account` 的报告是供应商整体的（即使在某账号请求里调用）。
- 时效：每个模型负载从报告起 5 分钟有效，之后未知（绝不当作 0）；一次调用没提到的模型保持上次值直到其 5 分钟到期。
- 显示：供应商编辑页模型旁的灰色数字（多账号为最低–最高，如 18–60%）；Agent 页、模型选择器。只用一个账号的 Agent 只显示该账号。
- 路由：设置 › 模型 › 路由 › 繁忙的模型靠后 设阈值（默认关闭；可选 50/70/80/90 或自定义 1–9999，排队型可设 150）后，超过阈值的模型排到请求能去的其他候选之后、失败休息的候选之前；同一轮不换模型；路由追踪显示 `busy` 与负载值。

## 动态 tag（`magpie.tag`）

不常变的特点（长上下文、看图）写在模型 `tag`；会变的（供应商此刻状况）用：

```js
input.magpie?.tag?.("acme", { "acme-large": "排队 2 分钟", "acme-small": "", "acme-mini": null })
```

- 值是**完整** tag，不拼接：字符串按 `tag` 规则（纯文本、去首尾空白、≤16 字符）；`""` 不显示；`null` 恢复模型列出时的 tag。
- 未提到的模型保留原 tag；模型 id 不区分大小写，`model@256k` 未单独发用所属模型的 tag；一次最多 1000 个模型，返回接受数。
- 旧版宿主兼容：先检查 `input.magpie?.load` / `input.magpie?.tag`。

## 供应商 id 选择

- `<id>/<model>` 中的 id 为 `auth.provider`；已占用（内置订阅、预设 `google`/`openai`/`anthropic`、`magpie` 本身）会变成 `<id>-plugin`。
- 社区为已弃用内置订阅（`cursor`、`zed` 等）做的插件是接管 id 的例外。
- 两个插件登录同一 id 时只由其中一个提供，用 `magpie plugin use <名字> <id>` 改选。
