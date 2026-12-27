---
name: magpie-plugin-development
description: >-
  编写、调试、测试和发布 magpie 插件（OpenCode 供应商插件钩子、pi 扩展包、异步网关请求钩子、
  网关中间件、给 Agent 的工具、Agent 插件与窗口页面）。当用户提到 magpie 插件、magpie plugin
  add/login/options/update、opencode-provider 插件、pi-package、config 钩子、auth.loader、
  auth.usage、auth.refresh、auth.checkin、auth.action、provider.models、chat.headers、
  X-Magpie-Sign-In、卡片操作、模型负载 magpie.load / magpie.tag、onRequest/onResponse 网关钩子、
  *.middleware.js、strategies/onUsage、tool 钩子、/mcp/magpie/tools、*.agent.js、插件页面
  magpie.page/panels/replaces、plugins.json、plugin-auth.json、magpie-plugin topic、
  registry.json 时使用。涵盖：包结构与入口、供应商与模型声明、登录与 token 续期、请求转发与
  故障切换、用量/签到/卡片操作、网关中间件与请求钩子、工具/Agent/页面、沙箱测试与发布上架。
---

# magpie 插件开发

官方文档：https://usemagpie.ai/docs/zh/plugins

magpie 运行 [OpenCode 供应商插件](https://opencode.ai/docs/plugins/) 与 [pi](https://github.com/earendil-works/pi) 扩展包，把插件变成所有 Agent 可用的供应商：多账号、故障切换、用量、签到、卡片操作都由 magpie 提供。插件是一个 npm 包、git 仓库或文件夹，导出 async 函数返回钩子对象。

## 适用与边界

**适用**：

- 编写 OpenCode 风格供应商插件：`config`、`auth`、`provider.models`、`chat.headers`
- 实现 magpie 专属钩子：`auth.usage`、`auth.refresh`、`auth.checkin`、`auth.action`、`magpie.load` / `magpie.tag`
- 异步网关请求钩子（`*.hooks.js`）、网关中间件（`*.middleware.js`）、路由策略与 `onUsage`（`*.gateway.js`）
- `tool` 钩子给每个 Agent 提供工具（MCP 服务器 `/mcp/magpie/tools`）
- Agent 插件（`*.agent.js`）、插件页面 / 面板 / 菜单项
- 复用 pi 扩展包（`pi.registerProvider`）
- 插件的沙箱测试、发布与上架

**不做**：不代替用户登录厂商账号或解开验证码；不把密钥、token 写进日志或对话；不替用户完成 `captcha` / `action_required` 的网页操作；不安装未经信任的插件（Bun 插件与宿主同权限）。

## 核心原则

1. **入口只导出插件函数**：入口模块导出的每个函数都会被当作插件调用；辅助函数放 `export const _internal = { … }`，或用 `export default { id, server }`。
2. **用 `??=` 声明供应商**：`config` 钩子里 `cfg.provider ??= {}`、`cfg.provider[id] ??=`，避免覆盖用户在 `plugins.json` 配置的供应商。
3. **按账号隔离状态**：同一供应商可登录多账号；`getAuth()` 是账号作用域，`client.auth.set` 只写当前账号；不要把 token 或客户端缓存在模块级变量里按供应商共享。`magpie.proxy(url)` 因账号而异，在每个 hook 里现问。
4. **兼容旧版 magpie 与 OpenCode**：`magpie.*` 专属能力（`cardActions`、`checkinActionRequired`、`load`、`tag`）先判断存在再用；magpie 新增字段 OpenCode 都会忽略，一个包可同时服务两边。
5. **失败语义要对**：限流/5xx 返回原响应交给网关故障切换；账号不能用某模型用 403/404 + 厂商原话，不要用 401（会被当作登录失效）；登录失效用 `X-Magpie-Sign-In: expired` 头或抛 `Object.assign(new Error(…), { signIn: "expired" })`。
6. **用量不造假**：厂商没给 `used` 就不传（不要用 0 表示未知）；`free: true` 只在厂商明确免费（标价 $0）时设置，不从 `rate` 推断。
7. **沙箱验证**：用独立 `HOME` / `XDG_CONFIG_HOME` / `MAGPIE_ADDR` 跑 `magpie plugin …`，不碰真实 magpie 与登录信息。
8. **修改生效**：终端每条 `magpie` 命令启动自己的宿主，文件夹插件按当前内容加载；应用内需关掉再打开插件（配置重载）。

## 文档结构对照

| 主题 | 参考文件 |
| --- | --- |
| 包结构与运行机制、`package.json` magpie 字段、配置文件位置、供应商 id、宿主协议 | `references/package-and-runtime.md` |
| 供应商声明、模型字段、转发已知厂商、每账号模型、模型负载与 tag | `references/provider-and-models.md` |
| 登录方式（API key / OAuth / prompts）、多账号、续期、loader 请求头顺序、故障切换、登录状态、插件可用 API | `references/auth-and-requests.md` |
| `auth.usage` 用量字段、`auth.checkin` 签到、`auth.action` 卡片操作 | `references/usage-checkin-actions.md` |
| 异步网关请求钩子、网关中间件、路由策略 `strategies`、`onUsage` | `references/gateway-and-middleware.md` |
| `tool` 钩子与 MCP 工具、Agent 插件、窗口页面 / 面板 / 替换内置页 / 菜单项 | `references/tools-agents-pages.md` |
| 沙箱测试、`bun test`、发布与上架、pi 扩展包、答疑 | `references/testing-publish-faq.md` |

## 插件类型与声明速查

| 类型 | 声明（`package.json` 的 `magpie` 或文件名） | 运行位置 |
| --- | --- | --- |
| 供应商插件 | 入口 `exports["./server"]` / `main` / `index.{ts,tsx,js,mjs,cjs}` | Bun 插件宿主 |
| 工具（`tool` 钩子） | 同上（OpenCode 插件入口） | Bun 插件宿主 |
| 异步网关请求钩子 | `magpie.hooks: "./hooks.js"` 或 `*.hooks.{js,mjs,ts,mts}` | Bun，每请求一次 |
| 网关中间件 | `magpie.middleware: "./mw.js"` 或 `*.middleware.{js,mjs}` | 网关进程内 moejs |
| 路由策略 / `onUsage` | `*.gateway.js` 或 `magpie.gateway` | 网关进程内 moejs |
| Agent 插件 | `magpie.agent: "./agent.js"` 或 `*.agent.{js,mjs}` | moejs；可另带 `main` 运行时 |
| 窗口页面 | `magpie.page: { title, file, icon?, titles?, replaces? }` | 沙盒框架（仅脚本） |
| 面板 | `magpie.panels: [{ slot, file, title }]` | 同上 |
| pi 扩展包 | `pi` 清单 / `pi-package` 关键词 / 依赖 `@earendil-works/pi-coding-agent` | Bun 插件宿主（pi 加载器） |

## 标准工作流

1. **明确类型与范围**：供应商插件 / 工具 / 网关钩子 / 中间件 / Agent / 页面 / pi 包；可组合在一个包里。
2. **搭包**：`package.json`（`type: "module"`、`main`、`keywords: ["opencode","opencode-plugin","<厂>"]`、`magpie: { maxConcurrency? }`）+ 入口文件；入口只导出插件函数。
3. **声明供应商与模型**：`config` 钩子用 `??=` 声明 `provider[id]`（见 `references/provider-and-models.md`）；id 选独有值，冲突会变成 `<id>-plugin`。
4. **登录**：`auth.methods`（API key / OAuth + `prompts`）；`auth.loader` 返回 `{ baseURL, apiKey, headers, fetch }`；需要自动续期用 `auth.refresh`。
5. **请求处理**：`fetch(input, init)` 加签名/头并 `return fetch(...)`；错误按"失败语义要对"处理；会话/缓存头用 `chat.headers`。
6. **可选 magpie 能力**：`auth.usage`、`auth.checkin`、`auth.action`、`provider.models`、`magpie.load` / `magpie.tag`。
7. **沙箱测试**（必做）：
   ```sh
   sb=$(mktemp -d)
   m() { env HOME=$sb XDG_CONFIG_HOME=$sb/.config XDG_CACHE_HOME=$sb/.cache MAGPIE_ADDR=127.0.0.1:3499 magpie "$@"; }
   m plugin add ./my-plugin </dev/null
   m plugin --json                 # 方式、账号、模型、加载错误
   m plugin login <provider>
   m provider test <provider>      # 每种 API 一个最小请求
   m quota                         # usage 钩子结果
   ```
   单元测试用 `bun test`，测 `_internal` 上的函数。
8. **发布**：npm（`opencode-<name>-auth` 等、`keywords` 含 `magpie` / `magpie-plugin`）；GitHub 仓库打 `magpie-plugin` topic；目录内插件在仓库根加 `magpie-plugin.json: {"path": "extensions/magpie"}` 且发布到 npm、`repository` 指向该仓库。详见 `references/testing-publish-faq.md`。

## 常见陷阱

- 入口导出辅助函数 → 被当成插件函数调用。用 `export const _internal = { … }`。
- `config` 钩子直接赋值 `cfg.provider[id] = …` → 覆盖用户配置。
- 用 401 表示"账号不能用该模型" → 触发登录失效标记；改用 403/404。
- `usage` 窗口缺 `used` 时传 0 → 被路由当作已用量；不传，或给 `amount`/`limit` 或 `balance`。
- 把 `rate: 0` 当作免费 → 0 视为未给倍率；免费必须 `free: true`。
- 改写流式正文后没删 `content-length` / `content-encoding`。
- `auth.action` / `action_required` 不检查 `magpie?.cardActions` / `magpie?.checkinActionRequired` → 旧版 magpie 出错。
- 在中间件里用 `fetch` / 定时器 / `node_modules` 依赖 → moejs 不支持；依赖须打包，仅能相对导入插件内文件。
- 以为页面能 `fetch` 外部 API → `connect-src 'none'`，不可联网；页面能读到的都当作公开信息。
