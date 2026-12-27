# 测试、发布与上架、pi 扩展包、答疑

来源：https://usemagpie.ai/docs/zh/plugins（"测试"、"发布与上架"、"pi 扩展包"、"答疑"）

## 沙箱测试

在自己的 magpie、Agent 和登录信息之外运行：

```sh
sb=$(mktemp -d)
m() { env HOME=$sb XDG_CONFIG_HOME=$sb/.config XDG_CACHE_HOME=$sb/.cache MAGPIE_ADDR=127.0.0.1:3499 magpie "$@"; }
m plugin add ./opencode-acme-auth </dev/null
m plugin --json                     # 插件列出的内容：方式、账号、模型、加载错误
m plugin login acme                 # 每种方式、每个提问
m provider test acme                # 每种 API 发一个很小的请求
m provider test acme acme-coder     # 或只测指定模型
m quota                             # usage 钩子
m plugin logout acme
```

- 加载失败的插件，`magpie plugin` 会说明原因。
- 钩子错误和插件打印内容都在输出里，以 `plugin: …` 开头。
- 单元测试：`bun test`，测试放在 `_internal` 上的函数。
- 社区仓库（https://github.com/magpie-community/plugins）脚本：
  - `bun scripts/check.mjs`：像 magpie 一样加载每个包并检查钩子。
  - `scripts/try.sh <name>`：在同样的沙箱里运行。

## 发布与上架

### npm

照常发布；用户可按名字（`magpie plugin add opencode-acme-auth`）、按版本（`…@0.2.0`）、从 git 或从文件夹添加。

- `keywords` 写 `["opencode", "opencode-plugin", "<厂商>"]`；搜索时 npm 上名字或 `keywords` 带 `magpie` 的包都显示在「npm 上的插件」里，不管有没有 GitHub 标签。在 `keywords` 写 `magpie` 或 `magpie-plugin`，在 `description` 写清楚用途（搜索按包名、keywords、description 找词）。
- `README`：magpie 详情页显示 npm 的 README；写清楚登录什么、怎么登录、登录信息存哪、有哪些模型。

### 链接

- `https://usemagpie.ai/p/opencode-acme-auth`、`https://usemagpie.ai/p/@acme/opencode-auth`、`https://usemagpie.ai/p/github/owner/repo`（插件详情页点分享可复制），或 `magpie://plugin?name=…`：浏览器打开会打开 magpie 插件页并弹出该插件详情弹窗（README、发布者、安装按钮，由用户自己点）。
- 链接本身不安装任何东西；只接受 npm 包名或 `github:owner/repo`，不接受版本、ref、路径、其他 git 托管或 URL；未收录的插件会注明 magpie 不审阅它。

### 推荐列表（`registry.json`）

插件页推荐来自社区仓库 [`registry.json`](https://github.com/magpie-community/plugins/blob/main/registry.json)，magpie 最多每 6 小时拉取一次（内置副本兜底）。**只收录该仓库 `packages/` 里的包**，不收录个人仓库插件（个人插件用 GitHub topic 上架）。

```json
{ "package": "opencode-acme-auth", "name": "Acme", "icon": "https://acme.example/icon.svg",
  "providers": ["acme"],
  "summary": { "en": "Your Acme Coding Plan.", "zh": "使用你的 Acme Coding Plan。" } }
```

- 中间件条目写 `"kind": "middleware"`（不写 `providers`），列在网关中间件下；`"kind": "tools"`、`"kind": "page"`、`"kind": "agent"` 同理。社区自己的包条目写 `"community": true`。
- `MAGPIE_PLUGIN_MARKET=<url>` 改用另一份列表（可用来检查自己的条目）；`off` 只用内置副本。

### GitHub topic `magpie-plugin`

打了 `magpie-plugin` topic 的仓库会显示在 插件 → 发现 → 非官方插件 · GitHub（Star 多的在前，标明 magpie 不审阅）。

- `package.json` 放仓库根；插件在大仓库子文件夹时，在仓库根放 `magpie-plugin.json` 指明文件夹：`{"path": "extensions/magpie"}`；magpie 读该文件夹里的 `package.json`、入口文件、README。这种子文件夹插件须发布到 npm 且 `repository` 指向该仓库才会显示（无法从 GitHub 只装一个文件夹）。
- 发布到 npm 且 `repository` 指向该仓库的从 npm 安装；否则按仓库当前代码安装——所以加载的文件必须提交进仓库（`dist` 只在发布时构建的仓库不会显示）。fork、已归档仓库和 magpie-community 自己的仓库不显示。
- magpie 最多每 10 分钟问一次 GitHub；打标签后几分钟出现。
- 卡片图标取 `package.json` 的 `"magpie": { "icon": "…" }`，没有则拼图图标。许可证取 GitHub 从 `LICENSE` 识别的（`NOASSERTION` 或没有时用 `package.json` 的 `license`）；npm 安装的显示 `package.json` 里的。

### 社区包（`magpie-community/plugins`）

该仓库由 magpie 维护者照看，**不接收外部新包**；自己的插件从自己的仓库发布并打 topic。社区包规则：

- 都在 `packages/<name>`；包名 `@magpie-community/opencode-<name>-auth`（供应商）、`@magpie-community/middleware-<name>`（中间件或路由策略）、`@magpie-community/tools-<name>`（工具）、`@magpie-community/page-<name>`（页面）、`@magpie-community/agent-<name>`（Agent），非必要无运行时依赖。
- 推版本号改动到 `main` 即发布；每个 magpie 默认自动更新（用户可关）。

## pi 扩展包

magpie 也运行 [pi](https://github.com/earendil-works/pi) 扩展包：用 `pi.registerProvider` 注册了供应商的 pi 扩展不改即可用，添加方式相同（`magpie plugin add pi-antigravity`）。

- **怎样算 pi 包**：`package.json` 有 `pi` 清单（`"pi": { "extensions": [...] }`）、有 `pi-package` 关键词、或 `dependencies`/`peerDependencies` 含 `@earendil-works/pi-coding-agent`（或旧 `@mariozechner/pi-coding-agent`）；单个文件导入了 pi 也算。
- **加载**：magpie 在包旁装好 pi，用 pi 自己的加载器在同一插件宿主里加载；它注册的供应商成为 magpie 供应商，模型是 pi 为它们列出的（pi 能拉账号自己的列表时用那份）；它的命令、工具、渲染器、事件处理器不会用到。
- **登录**：OAuth 按 pi 的方式：提问（`onPrompt`）在 magpie 登录流程里问，页面（`onAuth`）在浏览器打开，`refreshToken` 续期；扩展用 `ctx.ui` 弹出的对话框（`select`、`confirm`、`input`、`editor`）和 `ctx.ui.custom` 终端组件都变成 magpie 提问；要 API key 的供应商有输入框；每次登录是一个账号，故多账号可用。
- **pi 的文件**：pi 的设置、`auth.json`（按 pi 方式保存每个供应商第一个账号）和扩展写的文件都放在 magpie 配置目录下的 `pi/`，不动 `~/.pi`（除非设了 `PI_CODING_AGENT_DIR`）；账号存在 `plugin-auth.json`。
- **请求**：pi 供应商的模型接收 Anthropic Messages；网关把 Agent 请求翻译过去，magpie 通过 pi 流式发送，回复里的思考、签名、工具调用保留；厂商错误带状态码传回，故障切换同其他插件。
- **id**：规则同其他插件（见 `package-and-runtime.md`）。

## 答疑

- **OpenCode 插件不改能在 magpie 用吗？** 能，只要通过 `auth`、`config`、`provider`、`chat.headers` 登录和发请求。magpie 增加的（`auth.usage`、`auth.refresh`、`magpie.icon`、`maxConcurrency`、`free`、`rate`、`X-Magpie-Sign-In`）OpenCode 忽略，一个包可同时服务两边。
- **pi 扩展包能用吗？** 能，只要通过 `pi.registerProvider` 登录并提供模型；加 `pi-package` 关键词即可被搜索到。
- **为什么供应商叫 `…-plugin`？** 该 id 在 magpie 里已被占用。
- **辅助函数被当成插件运行了？** 入口模块导出的每个函数都会被当插件调用；只导出插件函数，或用 `export default { id, server }`。
- **可以用 npm 依赖吗？** 可以，随插件一起安装但**不运行安装脚本**；Bun 的 `fetch`、`crypto`、`fs`、`$` 满足大部分需要。
- **插件可以调用厂商 CLI 吗？** 可以，用 Bun 的 `$` 或 `child_process`；考虑到有些机器没装，错误信息里说明怎么安装；供应商回答来自本机某文件夹的 CLI 时在 `package.json` 写明 `localFolder`。
- **插件能看到用户哪些内容？** 发出的请求里的一切（对话、工具及结果）；只发到用户要求的地方，不要记进日志。
- **怎么让 magpie 看到修改？** 终端 `magpie` 命令每次按文件夹当前内容加载；应用里到插件把它关掉再打开。
