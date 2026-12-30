# Winc 插件清单（plugin.json）参考

依据：`crates/winc-config/plugin.schema.json`（`$id: https://winc.si/schema/plugin.schema.json`）与 `crates/winc-config/src/plugin/*`（v1 清单，`manifestVersion: 1`）。

清单为 UTF-8 编码的 JSON。本地 Winc 能读 JSONC（允许注释/尾逗号），但提交到 Winc Registry 必须用标准 JSON 且字段名不重复。`$schema` 指向 `https://winc.si/schema/plugin.schema.json` 可获编辑器校验与补全（解析时忽略该键）。

## 顶层字段

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `manifestVersion` | 是 | 整数 `1`。缺失或未知版本被拒绝。 |
| `type` | 是 | `"declarative"`（禁止顶层 `main`）或 `"code"`（必须有 `main`）。 |
| `id` | 是 | 全局唯一。至少两段、英文句点分隔；每段由小写字母、数字、`_`、`-` 组成。`winc.*` 仅官方插件使用。 |
| `name` | 是 | 非空显示名；可写 `%key%` 引用语言文件。 |
| `version` | 是 | SemVer（如 `1.2.0`）；与注册文件一致。 |
| `winc` | 是 | 支持的 Winc 版本范围。示例：`>=0.4.0`、`>=0.4.0,<0.5.0`、`=0.4.0`。支持 `>=`、`>`、`<=`、`<`、`=` 加完整 SemVer；省略比较符表示精确匹配；多条件逗号分隔（AND）。 |
| `license` | 是 | 非空许可证声明，最长 512 字符；优先 SPDX 表达式（如 `MIT`、`Apache-2.0`）。 |
| `description` | 否 | 插件页与市场展示的简短说明；可写 `%key%`。 |
| `categories` | 否 | 分类数组；用于市场筛选，可多个。取值见下。 |
| `permissions` | 否 | 权限数组，见下。 |
| `platforms` | 否 | 插件可运行的宿主系统，取值 `"macos"` / `"linux"` / `"windows"`；缺省视为全部。 |
| `requires` | 否 | 运行前需找到的程序列表，见下。 |
| `problemPatterns` | 否 | 自定义问题匹配模式（正则命名），供 `commands.problemPattern` 等引用。 |
| `main` | 代码插件必填 | 主进程声明，详见 `references/code-plugins.md`。 |
| `contributes` | 否 | 贡献点对象，详见 `references/declarative.md`。 |

`id` 两个等价写法示例：`acme.tools`、`acme-tools.lint`；非法：`tools`（单段）、`Acme.Tools`（大写）、`winc.x`（保留）。

## categories

`languages`、`localizations`、`themes`、`snippets`、`formatters`、`debuggers`、`source-control`、`viewers`、`databases`、`ai`、`tools`。

## permissions

每项可以是短字符串或对象。解析时按字符串、对象严格校验；未知键（对象）会报错。

| 写法 | 含义 |
| --- | --- |
| `"file"` | 等价于 `{"kind":"file","scope":"workspace"}`：读写当前工作区文件 |
| `{"kind":"file","scope":"workspace"}` | 同上；`scope` 必填 |
| `{"kind":"file","scope":"all"}` | 含工作区外文件与本机/连接宿主上的文件 |
| `"edit"` | 通过编辑器修改工作区文本：`winc/writeFile`（带 text）、`winc/getBaseline`、`winc/listChanges`、`winc/keepChanges`、`winc/rejectChanges`；读文件仍需 `file` |
| `"keys"` | 读取编辑器按键；进程收到 `winc/editorKey` |
| `"commands"` | 执行编辑器命令、向编辑器输入按键、设置选区（`winc/runCommand`、`winc/sendKeys`、`winc/setSelection`） |
| `"projects"` | 查看最近项目/其他窗口打开的项目并在用户操作后打开（`winc/getProjects`、`winc/openFolder`） |
| `"terminals"` | 查看窗口内全部终端标签的标题与程序，并在用户操作后粘贴（`winc/listTerminals`、`winc/pasteTerminalText`）；插件自己打开的终端由 `process` 权限覆盖 |
| `"process"` | 启动任意程序 |
| `{"kind":"process","command":"git"}` | 只允许启动指定程序（程序名按 PATH，或 `${plugin:dir}/...` 路径） |
| `{"kind":"process","command":"git","args":["status"]}` | 进一步限定：仅对 `shell:false` 命令且程序与开头参数完全一致时生效 |
| `{"kind":"process","command":"${plugin:dir}/bin/server","args":[]}` | 启动插件自带的程序/脚本 |

对象的键只允许：`kind`、`command`、`args`、`scope`。`process` 权限匹配规则（`winc-config/src/plugin/permissions.rs`）：

- `"process"` 覆盖一切。
- 具名程序权限只覆盖**不含变量**的直接程序名；`permits` 还会解析 shell 命令行首程序名（简单命令行）。
- `permissions` 中的 `args` 与启动参数按前缀逐项比较；写 `"shell": false` 才能精确覆盖；shell 命令需要 `"process"` 全权或命中解析出的程序名。
- 程序名在 Windows 下会自动补 `.exe`（纯数字后缀视为版本号）。

> 设计建议：优先用最小权限（具名 `process`、`file` 限定 `workspace`），避免直接 `"process"` + `"file"` 的 `all` 组合；审核页会逐项展示。

## requires（程序依赖）

每项对象（字段只允许以下 5 个）：

| 字段 | 说明 |
| --- | --- |
| `program` | 必须在执行命令/工具前找到的程序：只含字母、数字、`.`、`_`、`-`、`+`，不能带路径或参数，如 `cargo`。也可是 `${setting:<key>}` 引用一个 `file` 设置或选项为程序/路径的 `choice` 设置。每项列表内程序不可重复。 |
| `fallback` | 仅配合 `${setting:<key>}` 的 `program`：设置值为空时改找的备用程序名（或按平台的程序映射）。 |
| `message` | 插件页与缺失通知中显示的说明（`%key%` 或最长 500 字符文本）。 |
| `url` | `https://` 安装/帮助页面地址，通知与插件页以链接打开。 |
| `install` | **本插件某条 `contributes.commands` 的 `id`**（不是命令声明）；程序缺失时通知与插件页提供 Install 按钮运行它，命令结束若程序可用即完成。该命令同样需要权限与程序查找。 |

查找顺序：项目程序文件夹 → 运行主机上的 `PATH`。缺失时命令不运行，并显示 `message` 与 `url`。

## platforms

数组，取值 `"macos"`、`"linux"`、`"windows"`。出现在顶层以及 `contributes` 的各工具条目、`main`、命令、快捷键等。缺省表示所有系统；不匹配的系统上该项不出现/不运行。像 `main.command` 这种支持「按系统映射」的字段，也可以写成对象（`{ "default": "...", "windows": "..." }`）：

- `main.command`：对象时键为系统名（`macos`/`linux`/`windows`），显式系统命令优先于默认；没有命令的系统不能启动插件。
- `commands.command` / `args` / `cwd` / `env`、`windows` 平台命令同理支持按系统写法（参见 Schema `platformCommand`、`platformArgs` 等）。

## problemPatterns（自定义问题模式）

用于把命令输出解析成 Problems 面板条目。顶层 `problemPatterns` 是对象：键为模式名（`^[A-Za-z][A-Za-z0-9._-]*$`），值为 `problemPattern` 对象（或最多 4 个的数组）。

内置模式（引用为 `winc:<name>`）：`winc:gcc`（gcc/clang 等 `file:line:column: severity: message`）、`winc:rustc`、`winc:tsc`、`winc:go`、`winc:python`（traceback、mypy、ruff、flake8）。

`problemPattern` 对象字段：

| 字段 | 说明 |
| --- | --- |
| `regexp` | 必填。逐行匹配的正则（≤1024 字符）。 |
| `file`、`line`、`message` | 必填。对应捕获组编号（`group`）。 |
| `column`、`endLine`、`endColumn`、`severity`、`code` | 可选捕获组。 |

用法：`commands[].problemPattern` 可以是模式名字符串、单个模式对象，或数组（最多 4 个）。

## 本地化：`%key%` 与 locales/

- 凡 `localized` 类型的字段（`name`、`description`、`title`、`message`、`optionLabels` 等）都可写成整段 `%key%`，引用插件语言文件中的键。
- 语言文件放在 `locales/`，文件名是 BCP 47 语言标签（如 `en-US.json`、`zh-CN.json`、`zh-Hant-TW.json`），内容是扁平的 `{ "key": "值" }`：

```json
{
  "plugin.name": "Acme Tools",
  "plugin.description": "显示项目的 Git 状态。",
  "command.git-status": "Git 状态"
}
```

- 缺失键回退到其他语言（按 Winc 语言匹配规则），并在 `check` 中报告。
- 另可贡献**界面语言包**（`contributes.localizations`），用 Fluent `.ftl` 文件；内置 `zh-CN`、`en-US` 不可被覆盖（见 `references/declarative.md`）。
- 插件介绍：`OVERVIEW.md` / `OVERVIEW.<语言>.md`（如 `OVERVIEW.zh-CN.md`）；`README.md` / `CHANGELOG.md` / `LICENSE` 随包保留（`pack` 按文件名前缀 `README`、`CHANGELOG`、`LICENSE` 收集）。

## main 概览（代码插件）

`main` 对象字段（封闭对象，详见 `references/code-plugins.md`）：

| 字段 | 说明 |
| --- | --- |
| `command` | 启动命令行（字符串或按系统映射）。Winc 直接启动、不经 shell；必须由 `platforms` 与 `process` 权限允许。 |
| `files` | 随主进程打包的额外文件（逐项相对路径，不递归目录；隐藏文件/目录/符号链接排除）。 |
| `platforms` | 进程运行的系统。 |
| `documents` | 进程跟随的文本文档语言 id（`*` 表示全部）。 |
| `documentPatterns` | 文件名模式（如 `*.http`、`Taskfile.*`），限定 `documents` 跟随范围。 |
| `completion` | 参与补全的声明：`{ languages: [...], triggerCharacters: [...], transform?: bool }`。 |
| `formatting` | 参与格式化的声明：`{ languages: [...] }`（文档被当作 `documents` 跟随；保存时 3 秒、其余 30 秒内应答）。 |
| `worktrees` | 新建工作树后是否启动进程通知（`winc/worktreeCreated`）。 |
| `messages` | 其他窗口发来消息时是否启动进程接收（`winc/postMessage`）。 |
| `binaries` | 预编译程序：按 `<系统>-<架构>`（如 `macos-arm64`、`windows-x64`）给出 `{ url, sha256, size }` ZIP 包；安装时按系统/架构下载并校验。 |

## 校验与兼容

- `winc plugin check [目录]` 按开发插件加载过程读取：清单、权限、引用文件、语言包、代码片段、图标，逐条报文件+行列+严重度；错误 → 退出码 1。
- 清单问题常由这些原因触发：未知键、类型不对、缺必填、`id`/版本非法、`winc` 范围不匹配、引用了不存在的文件/命令/对话框、`type` 与 `main` 矛盾、权限未覆盖某条命令。
- 同一 id 的多条命令变体只有在 `platforms` 不重叠或 `when` 条件互斥（settings、remote、platforms、languages、extensions、fileNames）时才合法。
- `check` 对无点号命令名按 Winc 内置命令校验；引用不存在的内置命令/编辑器命令会报问题。
- 面向新版 Winc 的清单即使带新字段，也会先按 `winc` 兼容范围判定为"不兼容"而不是"损坏"。
- 提交 Registry 前用标准 JSON；已发布的版本文件不得修改，升级需改 `version` 并重新注册。
