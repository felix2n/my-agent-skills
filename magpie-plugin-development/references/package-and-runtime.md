# 包结构与运行机制

来源：https://usemagpie.ai/docs/zh/plugins（"magpie 如何运行插件"、"包的结构"、"插件能拿到什么"、"供应商 id"、"宿主协议"）

## 五分钟示例（虚构的 Acme 编程套餐）

`package.json`：

```json
{
  "name": "opencode-acme-auth",
  "version": "0.1.0",
  "description": "OpenCode provider plugin: Acme Coding Plan",
  "type": "module",
  "main": "./index.mjs",
  "files": ["index.mjs", "README.md"],
  "keywords": ["opencode", "opencode-plugin", "acme"],
  "license": "MIT",
  "magpie": { "maxConcurrency": 4 }
}
```

`index.mjs`：

```js
const PROVIDER = "acme"
const BASE = "https://api.acme.example/v1"

export const AcmeAuthPlugin = async ({ client }) => ({
  // 供应商，以及还没人登录时它有的模型
  config: async (cfg) => {
    cfg.provider ??= {}
    cfg.provider[PROVIDER] ??= {
      name: "Acme",
      npm: "@ai-sdk/openai-compatible", // chat completions
      api: BASE,
      models: {
        "acme-coder": { name: "Acme Coder", limit: { context: 200000, output: 32000 }, tool_call: true },
      },
    }
  },

  auth: {
    provider: PROVIDER,
    methods: [{ type: "api", label: "Acme API key", placeholder: "acme-…" }],
    // 这个账号的每个请求带上什么
    async loader(getAuth) {
      const auth = await getAuth()
      if (auth?.type !== "api") return {}
      return {
        baseURL: BASE,
        async fetch(input, init) {
          const headers = new Headers(init?.headers)
          headers.set("authorization", `Bearer ${auth.key}`)
          headers.set("x-acme-client", "opencode-acme-auth/0.1.0")
          return fetch(input, { ...init, headers })
        },
      }
    },
    // magpie 自己的钩子：套餐用了多少
    async usage(getAuth) {
      const auth = await getAuth()
      const res = await fetch(`${BASE}/usage`, { headers: { authorization: `Bearer ${auth.key}` } })
      if (!res.ok) return { error: `Acme answered ${res.status}`, windows: [] }
      const u = await res.json()
      return {
        plan: u.plan,
        windows: [{ name: "5 hours", used: u.percent, resetsAt: u.resets_at, span: 5 * 3600 }],
      }
    },
  },

  // 向 Acme 查询这个账号有哪些模型
  provider: {
    id: PROVIDER,
    async models(provider, { auth } = {}) {
      if (auth?.type !== "api") return provider.models
      const res = await fetch(`${BASE}/models`, { headers: { authorization: `Bearer ${auth.key}` } })
      if (!res.ok) return provider.models // magpie 保留原来的列表
      const { data } = await res.json()
      const base = provider.models["acme-coder"]
      return Object.fromEntries(data.map((m) => [m.id, { ...base, id: m.id, name: m.name ?? m.id }]))
    },
  },
})
```

```sh
magpie plugin add ./opencode-acme-auth   # 文件夹就地加载，不安装任何东西
magpie plugin login acme                 # 询问 key
magpie plugin                            # acme (Acme, 2 models)  signed in
magpie provider test acme                # ✓ chat  7 ms · acme-coder
magpie quota                             # acme · Pro · 5h 37% ↻59m
```

现在 Agent 可以用 `acme/acme-coder` 访问它的模型，与其他供应商模型一样。真实插件主要在怎么登录、怎么给请求签名上不同。

## 入口发现顺序

magpie 按 OpenCode 的规则查找插件服务端入口，加载第一个导出了插件的文件：

1. `package.json` 的 `exports["./server"]` → `main` → `exports["."]`（`exports` 是字符串时用它）。
2. 否则依次 `index.ts`、`index.tsx`、`index.js`、`index.mjs`、`index.cjs`。

路径指向单个文件时，直接加载该文件。

## 模块导出规则

- `export default { id, server }`（OpenCode v1）：`server` 就是插件。
- 否则，**模块导出的每个函数**都会被当作插件调用；导出的 `{ server }` 对象同理。
- 因此不要导出辅助函数；测试用 `export const _internal = { … }`。

## 插件函数形式

```js
async (input, options) => hooks
// input:   { client, project, directory, worktree, serverUrl, $, experimental_workspace }
// options: plugins.json 中该插件的 "options"，没有则 undefined
// hooks:   { config?, auth?, provider?, "chat.headers"? }
```

- 导出多个函数可让一个插件提供多个供应商，各函数钩子互不相干。
- 两个插件为同一供应商提供 `auth` 钩子时后加载的生效；但后添加的第三方包不会从 `@magpie-community/` 社区插件手里接走供应商。
- 两个插件登录同一供应商 id 时只由其中一个提供：选定的那个，否则后添加的；用 `magpie plugin use <名字> <id>` 或另一行的"用于 …"改选。

## `package.json` 的 `magpie` 字段

OpenCode 忽略 `magpie` 对象，可安全添加：

| 字段 | 含义 |
| --- | --- |
| `magpie.icon` | 插件图标（发现卡片、已安装行、无自己图标的供应商）；`https://` 或 `data:image/…`，≤1 MB |
| `magpie.name` | 已安装行名字 / 无标题页面的侧边栏标签；仅对社区列表未收录的插件生效；一行 ≤80 字节 |
| `magpie.summary` | GitHub 发现卡片简介：`{ "en": "…", "zh": "…" }`；每种语言一行 ≤300 字节 |
| `magpie.maxConcurrency` | 每账号并发请求数，1–1000 整数；用户设置优先 |
| `magpie.providers.<id>.localFolder` | `true`：供应商只在本机文件夹工作时只回答直连本机 magpie 的 agent；来自其他电脑/代理的请求转其他成员 |
| `magpie.privacyModels` | 本地脱敏模型：`{ "command", "args" }`，pf-serve 协议；用户选项 `{ "models": [{ id, name, path, revision?, minScore? }] }`（id 仅 a–z/0–9/`-`/`_`，path 须绝对，minScore 0.5–1 不含 1）；仅此一项的插件不启动插件宿主 |
| `magpie.hooks` | 异步网关请求钩子文件，如 `"./hooks.js"`（或 `*.hooks.js`） |
| `magpie.middleware` | 网关中间件文件，如 `"./mw.js"`（或 `*.middleware.js`） |
| `magpie.gateway` | 路由策略 / `onUsage` 文件（或 `*.gateway.js`） |
| `magpie.agent` | Agent 插件文件，如 `"./agent.js"`（或 `*.agent.js`） |
| `magpie.page` | 窗口页面：`{ title, file, icon?, titles?, replaces? }` |
| `magpie.panels` | 内嵌面板数组：`[{ slot, file, title, titles? }]`，最多 8 个 |
| `magpie.actions` | 菜单项数组：`[{ id, menu: "provider" \| "agent", title, titles? }]`，最多 8 个 |
| `magpie.permissions` | 页面/工具可声明的读取权限：`usage:summary`、`providers:list`、`skills:read` |
| `magpie.options` | 建议的选项起点（中间件/请求钩子等），保存前运行时没有选项 |

`auth.icon`、`auth.maxConcurrency` 可写在 `auth` 钩子上，优先于 `package.json`；多供应商可各写一个 `auth.icon`，`magpie.icon` 留给插件本身。

## magpie 如何运行插件

- **Bun**：首次添加插件时下载 Bun；所有插件跑在同一个 Bun 进程（插件宿主），第一次用到时启动。Bun 直接运行 TypeScript（入口可为 `index.ts`）。
- **宿主通信**：magpie ↔ 宿主 stdin/stdout，每行一条 JSON。插件打印的任何内容（含 `console.log`、`process.stdout`）都转到 stderr，以 `plugin: …` 记入 magpie 日志。日志格式：`plugin [level]: [service] message`。
- **安装**：
  - npm 包用 `bun add`，不运行安装脚本（依赖 `postinstall` 构建的包不可用）。
  - 源：`~/.npmrc` 的 `registry=`、`~/.bunfig.toml` 的 `install.registry`、`NPM_CONFIG_REGISTRY` / `BUN_CONFIG_REGISTRY`；`magpie plugin registry <url>`（`default` 恢复）。
  - git：`github:owner/repo[#ref]`、`git+https://…`、`owner/repo`。
  - 文件夹或文件路径就地加载。
- **重启**：添加、移除、更新、开关插件都会重启宿主；旧宿主流式回答先完成。终端每条 `magpie` 命令启动自己的宿主，文件夹插件总按当前内容加载；应用内关掉再打开插件加载修改。
- **代理**：插件为某供应商/账号发出的每次 fetch 都走用户为该供应商/账号设置的代理，没有则走 magpie 代理（除非设为直连）；回环地址从不走代理；自己传了 `proxy` 选项的 fetch 不改动。
- **更新**：
  - `@magpie-community/*` 启动后不久自动更新，之后每小时一次。
  - 其他包有自动更新开关：`magpie plugin autoupdate <名称> on|off|default`；关着时已迁移到该插件的订阅仍会把它升到所需版本。
  - 固定版本 `name@1.2.3` 停在那个版本，直到 `magpie plugin update` 装最新版并取消固定。
  - git 仓库按分支/标签指向的提交与已装提交比较（GitHub API 或 `git ls-remote`，最多 10 分钟问一次）；固定到提交的不会有更新。

## 配置文件位置

magpie 配置目录：`~/.config/magpie` 或 `$XDG_CONFIG_HOME/magpie`。

| 文件 | 内容 |
| --- | --- |
| `plugins.json` | `{"plugins": [{"spec", "off"?, "options"?}], "config"?}`；`options` 是插件第二参数；`config` 是交给插件的 OpenCode 配置 |
| `plugins/` | 已安装的 npm 和 git 包（独立 Bun 项目） |
| `plugin-auth.json` | 登录信息（权限 600），与 OpenCode `auth.json` 同格式，可互相迁移 |
| `plugin-providers.json` | 插件上次列出的供应商和模型，启动时不必再问插件 |

## 插件能拿到什么（`input`）

magpie 传入 OpenCode `PluginInput` 中在没有 OpenCode 服务端时仍有意义的部分：

| 字段 | 在 magpie 里 |
| --- | --- |
| `client.auth.set` / `.remove` | 保存/删除**当前作用域账号**的登录信息 |
| `client.auth.lock({ path: { id } }, fn)` | 持有该账号续期锁时运行 `fn(stored)` 并返回结果；`stored` 是当前保存的登录信息（refresh token 不同说明别的进程已续期，直接用）。其他进程正在续期或无法读取时抛错且不运行 `fn`——此时不要续期，继续用现有 access token。旧版 magpie 返回 `{ data: undefined }` 且不运行 `fn`，需记录 `fn` 是否运行过 |
| `client.app.log` | 写 magpie 日志 |
| `client.tui.showToast` | 写 magpie 日志 |
| `client.config.get` | 所有插件的 `config` 钩子运行之后的配置 |
| 其他 `client.*` | 返回 `{ data: undefined }` |
| `directory`、`worktree` | magpie 配置目录，可存文件 |
| `project` | `{ id: "magpie", worktree }` |
| `$` | Bun 的 shell |
| `serverUrl` | 占位值，无 OpenCode 服务端 |
| `magpie.option`、`.options` | 用户设置的插件选项 |
| `magpie.load`、`magpie.tag` | 模型负载与 tag 上报（见 `provider-and-models.md`） |
| `magpie.proxy(url)` | 返回此时此处 `fetch` 该 URL 会走的代理（`http://`/`https://`，SOCKS 以本机 HTTP 代理给出，可能带登录信息）；无代理返回 `""`；日志用 `magpie.proxy(url, { redact: true })` |
| `magpie.cardActions` | magpie 支持卡片操作时为 `true` |
| `magpie.checkinActionRequired` | magpie 接受 `action_required` 签到结果时为 `true` |
| `magpie.account(provider)` | 账号的请求里给出该账号 key，用于按账号报告模型负载 |

magpie 调用的钩子：`config`、`auth`（`methods`、`loader`、`usage`、`refresh`、`checkin`、`action`）、`provider.models`、`chat.headers`；其他 OpenCode 钩子（`event`、`chat.params` 等）不会被调用。`tool` 钩子由 magpie 提供给 Agent 通过 MCP 调用（见 `tools-agents-pages.md`）。

## 供应商 id

- agent 用 `<id>/<model>` 指代插件模型，id 即插件的 `auth.provider`。
- id 已被子系统占用（内置订阅、`google`/`openai`/`anthropic` 预设、`magpie` 本身）时，插件供应商叫 `<id>-plugin`；请选独有 id。
- 社区为 magpie 已弃用的内置订阅（`cursor`、`zed` 等）做的插件是例外，接管原 id。

## 宿主协议（开发 magpie 或调试宿主用）

magpie 向宿主 stdin 写 `{id, method, params}`，每行一条；宿主回 `{id, result}` 或 `{id, error: {message}}`。

| 方法 | 作用 |
| --- | --- |
| `init` | 加载插件并运行 `config` 钩子；其他调用等它完成 |
| `providers` | 每个供应商、登录方式、账号及每账号模型 |
| `prompt`、`validate` | 登录方式的下一个提问；校验回答 |
| `authorize`、`callback`、`apiKey` | 登录 |
| `load` | 某账号的 loader 选项 |
| `fetch` | 一个请求：流式发 `{id, event: "head", status, headers}` → `{id, event: "chunk", data}`（base64）→ `{id, result: null}`；`{method: "abort", params: {id}}` 取消 |
| `usage`、`check` | 账号用量；像真实请求一样检查账号 |
| `import`、`take`、`signOut`、`reload` | 账号迁入迁出、删除、重跑 loader |

宿主主动发的事件：`log`、`toast`、`auth`、`signIn`。源码：`internal/plugin/host.js`（https://github.com/yetone/magpie/blob/main/internal/plugin/host.js）。
