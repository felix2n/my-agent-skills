# Winc 声明式插件 `contributes` 参考

依据：`plugin.schema.json` 的 `$defs.contributes` 与 `crates/winc-config/src/plugin/*`。所有字段名、枚举值、约束以 Schema 为准；`winc plugin check` 会校验未知键与引用。

`contributes` 允许的键（出现其他键报错）：

```text
themes, localizations, languages, fileIcons, grammarFragments, settings, inputs,
languageServers, debuggers, formatters, fixers, snippets, keybindings, commands,
menus, buttons, dialogs, pages, pickerProviders
```

其中 `pages`、`pickerProviders` 主要由代码插件使用（声明式清单也能写，但需要 `main` 才能响应页面事件，见 `references/code-plugins.md`）。

## 通用约定

- **`localized` 字符串**：可直接写字面量，或写 `%key%` 引用 `locales/<语言>.json` 中的键。
- **`localIdentifier`**：小写字母、数字、`-`、`_`，作为本插件的局部 id（命令/页面/对话框/来源的 id）。
- **`relativePath`**：相对插件目录，用 `/` 分隔；不能以点开头、不能含 `..`，也不跟随符号链接。
- **`platforms`**：`"macos"` / `"linux"` / `"windows"` 数组。
- **`when` 条件**（菜单、按钮、命令、快捷键、设置、工具、对话框按钮）：

| 键 | 说明 |
| --- | --- |
| `languages` | 当前文档的语言 id 数组 |
| `extensions` | 当前文档扩展名（不带点） |
| `fileNames` | 当前文档文件名 |
| `projectFiles` | 项目内存在的路径模式；`*` 匹配段内任意文本 |
| `gitHosts` | 项目 git 远端主机（有 origin 用 origin，否则全部 remote）；小写模式，`*` 匹配主机内任意文本；或 `${setting:<key>}` 引用字符串设置（URL/主机精确比较） |
| `settings` | 对象：本插件设置键 → 期望值（标量：字符串/数字/布尔） |
| `remote` | `true` 仅远程项目，`false` 仅本地项目 |
| `platforms` | 运行命令的宿主系统 |

- **`rowWhen`**（对话框行/按钮）在 `when` 基础上多一个 `values`：同一对话框中其他设置/输入键 → 期望值。
- **`tool`/`formatter` 的 `when`** 只读取 `settings`。

## 变量（`${...}`）

命令、工具、菜单等处可用（`cwd`/`command` 支持范围见下）：

| 变量 | 值 |
| --- | --- |
| `${file:path}` | 当前文件绝对路径 |
| `${file:dir}` | 当前文件所在目录 |
| `${file:name}` | 文件名 |
| `${file:stem}` | 去掉最后一个扩展名的文件名 |
| `${file:line}` / `${file:column}` | 主光标行列，从 1 开始（列按 Unicode 标量值计） |
| `${file:nearest:<name>}` | 从当前文件向上查找名为 `<name>` 的最近文件/目录 |
| `${files:paths}` / `${files:names}` | 多选目标的路径/名称 |
| `${project:root}` | 项目根目录 |
| `${selection:text}` | 主选区文本 |
| `${selection:startLine}` / `${selection:startColumn}` / `${selection:endLine}` / `${selection:endColumn}` | 主选区范围（无选区时等于光标） |
| `${host:os}` / `${host:arch}` | 运行主机系统（macos/linux/windows）与架构（与 Rust `std::env::consts::ARCH` 相同） |
| `${plugin:dir}` | 插件目录 |
| `${git:repository}` / `${git:commit}` / `${git:branch}` / `${git:tag}` / `${git:stash}` | Git 菜单所指仓库/对象 |
| `${picker:query}` / `${picker:value}` / `${picker:label}` | Quick Open 来源输入/选中项 |
| `${setting:<key>}` / `${input:<key>}` | 设置值 / 命令运行前询问的输入值 |

- 环境变量名以 `WINC_` 开头为 Winc 保留。
- 用 shell 时（`"shell": true`），含变量的行不可再有反斜杠、反引号、`#`、`((`、`[[`、`$`+非变量名 或换行；涉及变量时优先 `"shell": false` + `args`。
- 列从 1 开始，按 Unicode 标量值（不是字节或 UTF-16 单元）。

## commands（在终端或后台运行程序）

字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 局部命令 id（小写字母/数字/`-`/`_`）。变体可共用 id，条件是 `platforms` 不重叠或 `when` 互斥（settings、remote、platforms、languages、extensions、fileNames）。 |
| `title` | 命令面板显示名（localized）。 |
| `command` | 必填。程序与参数（字符串，或按系统映射）；可用变量。`shell:false` 时是单个程序。 |
| `args` | 额外参数数组（不经过 shell），或按系统映射。 |
| `cwd` | 工作目录：相对路径，或以 `${file:dir}`、`${project:root}`、`${plugin:dir}`、`${file:nearest:<name>}` 开头；`null` 用默认；或按系统映射。 |
| `env` | 环境变量对象（值不能用 `${plugin:dir}`）；改变程序查找/加载的变量（`PATH`、`LD_PRELOAD`、`NODE_OPTIONS` 等）需要 `process` 权限。可按系统给。 |
| `shell` | 默认 `true`；`false` 将 `command` 作为单个程序并传 `args`，不经 shell。 |
| `in` | `"terminal"`（默认）或 `"background"`。 |
| `stdin` | `none` / `selection` / `document` / `selectionJson` / `codeBlockJson`（背景命令输入）。 |
| `output` | 仅 `background`：`notify`、`replaceSelection`、`replaceSelectionAndKeep`、`insert`、`replaceDocument`、`newDocument`、`clipboard`、`open`、`openFolder`、`popup`。 |
| `save` | 启动前保存：`none` / `file` / `all`。 |
| `problemPattern` | 问题匹配模式：自定义名、`winc:<内置>`（`winc:gcc`、`winc:rustc`、`winc:tsc`、`winc:go`、`winc:python`），或对象 / 最多 4 个数组。 |
| `runOnSave` | 文档保存后运行：`true` / `false` / 条件（`when` 形式）。 |
| `when` | 命令可用条件。 |
| `platforms` | 可运行系统。 |
| `confirm` | 运行前的确认消息；不能与 `runOnSave` 同用。 |
| `requires` | 额外程序依赖（覆盖同 `program` 的插件级条目）。 |

示例（含输入与本地化）：

```json
{
  "id": "greet",
  "title": "%cmd.greet.title%",
  "command": "sh",
  "args": ["-c", "echo \"$GREETING, $1\" -- \"$2\"", "greet", "${input:name}", "${file:name}"],
  "shell": false,
  "in": "terminal",
  "when": { "languages": ["markdown"] }
}
```

注意：`args` 不经 shell 展开；要传变量给 shell 时作为独立参数，不要拼进 `-c`/`-Command` 的脚本字符串。

## buttons（按钮）

必填：`command`、`where`、`title`。

| 字段 | 说明 |
| --- | --- |
| `command` | 必填。命令目标（见 SKILL.md「命令与目标引用语法」）。 |
| `where` | 必填。`tabBar`（标签栏）、`statusBar`（状态栏）、`toolbar`（标签栏右侧工具栏）、`sidebar`（文件树上方）。 |
| `title` | 标题/提示（localized）。 |
| `icon` | 内置图标 `winc:<name>`（如 `winc:run`、`winc:layers`、`winc:terminal`、`winc:test`、`winc:check`、`winc:build`、`winc:settings`、`winc:format`、`winc:search` 等）或相对插件目录的 SVG 文件路径。 |
| `when` | 显示条件。 |

## menus（右键菜单）

必填：`command`、`where`。

| 字段 | 说明 |
| --- | --- |
| `command` | 必填。命令目标。 |
| `where` | 必填。`file`、`folder`、`tab`、`editor`、`selection`、`project`、`commit`、`change`、`branch`、`tag`、`stash`、`repository`。 |
| `title` | 菜单文字（localized）。 |
| `icon` | 同按钮（`winc:<name>` 或 SVG 路径）。 |
| `position` | `start` 或 `end`。 |
| `when` | 显示条件。 |

## keybindings（快捷键）

三选一的结构（`key` 必填）：

| 形式 | 字段 | 说明 |
| --- | --- | --- |
| 执行命令 | `command` | 插件命令 id、Winc 命令、`snippet:<plugin>.<name>`、`dialog:<plugin>.<dialog>`、`page:<plugin>.<page>`、`main:<plugin>.<action>`、`picker:<plugin>.<source>`。页面、动作、来源须属于本插件。 |
| 插入片段 | `snippet` | 片段正文：字符串或行数组。 |
| 顺序步骤 | `steps` | 在可编辑文档中顺序执行；每步 `command`（仅 Winc 编辑器命令或 `snippet:<plugin>.<name>`）或 `snippet`。 |

其余字段：`language`（语言 id 或数组）、`platforms`、`when`。`key` 示例 `ctrl+alt+h`、`cmd+shift+t`。

## settings（插件设置页）

| 字段 | 说明 |
| --- | --- |
| `key` | 必填。字母开头，后接字母/数字/`.`/`-`/`_`。 |
| `title` / `description` | 标题与说明（localized）。 |
| `type` | `string` / `boolean` / `number` / `choice` / `flags` / `file` / `folder` / `secret`。 |
| `default` | 该类型的默认值；`secret` 禁止默认值；带 `discover` 的 `choice` 可省略（默认 `""`，显示 Auto）。 |
| `placeholder` | 空输入提示（string/secret/file/folder）。 |
| `multiline` | string 是否多行。 |
| `extensions` | file 允许的小写扩展名（不带点）。 |
| `options` / `optionLabels` | choice/flags 的取值及标签（一一对应）。flags 的每个选项按原样作为参数。 |
| `min` / `max` / `integer` | number 范围与是否只能整数。 |
| `pattern` / `patternMessage` | string/secret 整段文本正则与不匹配提示。 |
| `flag` / `offFlag` | boolean 被整体作为参数引用且为 true/false 时传入的参数（`offFlag` 需先有 `flag`）。 |
| `discover` | choice 打开选项菜单时动态查找候选值：`files`、`path`、`command`（插件命令，逐行输出候选）、`browse`（`file`/`folder`）、`auto`（自动值）。`files`/`path` 只列已有文件、不运行程序；`command` 需权限覆盖。 |
| `page` | `"languageServers"`：同时在语言服务器设置页列出。 |
| `when` | 设置何时显示/生效。 |

## inputs（命令运行前询问的值）

字段：`key`（字母开头，不同于任何 setting key）、`title`、`description`、`type`（`text`/`number`/`boolean`/`choice`/`flags`/`file`/`folder`/`saveFile`/`secret`）、`default`（secret 不允许；可为 `${setting:<key>}` 同类型设置；file/folder 可为项目内候选路径列表）、`required`（text/path 非空，默认 `true`）、`remember`（每项目记住上次值，默认 `true`，secret 必须 `false`）、`placeholder`、`pattern`、`patternMessage`、`min`、`max`、`integer`、`options`、`optionLabels`、`extensions`、`flag`、`offFlag`、`discover`。

- 输入值通过 `${input:<key>}` 在命令/工具中引用；`commands[].requires` 可在值不满足时给出提示。
- 插件最多声明 16 个 input（Schema `maxItems: 16`）。

## dialogs（模态对话框）

| 字段 | 说明 |
| --- | --- |
| `id` | 必填。对话框 id，打开方式 `dialog:<plugin>.<id>`。 |
| `title` / `description` | 标题与副标题（localized）。 |
| `fields` | 行数组（≤32）：设置/输入键字符串、`{ "key": "...", "when": { ... } }`（`rowWhen`），或按钮行 `{ "title", "label", "command", "description?", "when?" }`（`command` 不允许 input/snippet/dialog 目标）。 |
| `footer` | `{ "left": <button>, "right": [<button>...] }`（右侧最多 6 个，默认一个 apply 按钮）。按钮为 `{ "action": "apply" }` 或 `{ "command": "...", "title": "..." }`。 |
| `platforms` | 可用系统。 |

## languages（语言与文件类型）

`contributes.languages` 每项二选一：

### 为已有语言追加文件类型（languageFiles）

| 字段 | 说明 |
| --- | --- |
| `language` | 已存在语言的语言 id。 |
| `extensions` | 扩展名数组（不带点；可为多段如 `blade.php`）。 |
| `fileNames` | 完整文件名数组。 |
| `editor` | 编辑器默认值：`tabWidth`（1–16）、`insertSpaces`、`wordWrap`、`rulers`（≤4，递增，1–400）、`formatOnSave`。 |
| `folding` | `{ "imports": "<正则>" }`：匹配整行的相邻行（连同中间空行、行注释、续行）折叠为一组。 |

### 声明新语言（languageDefinition）

| 字段 | 说明 |
| --- | --- |
| `id` | 必填。新语言 id（不能是内置语言）。 |
| `name` | 显示名（缺省取自语法的名字）。 |
| `extensions` / `fileNames` | 文件类型。 |
| `editor` / `folding` | 同上。 |
| `grammar` | 相对插件目录的语法文件（TextMate 风格）；与 `extends` **二选一**。 |
| `extends` | 复用某内置语言的高亮与注释/缩进/引号设置（保持自己的 id，故内置语言的 LSP/格式化/片段不会自动套用）。与 `grammar` 二选一。 |
| `lineComments` | 行注释标记数组。 |
| `blockComments` | 块注释起止标记对数组（`[["/*","*/"]]`）。 |
| `nestedComments` | 块注释是否嵌套。 |
| `indentUnit` | 一个缩进层级（空格或制表符文本）。 |
| `indentAfter` | 下一行需缩进的单字符数组。 |
| `singleQuotes` / `backticks` / `tripleQuotes` | 引号是否界定字符串。 |
| `surround` | 选中文本时按键包裹选区的单字符数组。 |
| `nameChars` | 除字母数字外属于标识名的单字符数组。 |

共享语法片段：`contributes.grammarFragments` = 相对路径数组。

## languageServers（LSP）

每项（`oneOf` 两种形态，`language` 与 `languages` 二选一）：

| 字段 | 说明 |
| --- | --- |
| `language` / `languages` | 服务的语言 id（一个或多个）。 |
| `command` / `args` / `env` | 启动命令、参数、环境变量（`WINC_` 保留）。 |
| `platforms` | 运行系统。 |
| `localBin` | 在 PATH 之前搜索的项目内程序目录（如 `node_modules/.bin`、`.venv/bin`）；从文件所在目录逐级向上查找；Windows 会尝试 `.exe`、`.cmd`、`.bat`，以 `bin` 结尾的目录也会尝试 `Scripts`。 |
| `when` | 只用 `settings`。 |
| `auto` | 默认 `true`：用户未选服务器时自动使用；`false` 仅列为可选项。同语言多个条目按清单顺序成为候选，先安装成功者运行。 |
| `versionArgs` | 打印版本并退出的参数（设置页探测用；不得读 stdin/项目文件；不给则只检查程序存在）。 |
| `settingsSection` | 服务器在 `lsp.servers` 中读取自身选项的键名。 |
| `initializationOptions` / `settings` | 默认初始化选项/设置（用户与项目设置按名覆盖）；值 `${project:python}` 表示项目解释器，找不到时该成员省略。 |
| `rootMarkers` | 定位项目根的标记：`[{ "files": ["Cargo.toml"], "pick": "..." }]` 组数组，从文件所在目录向上找到已打开目录/仓库；第一个命中的组决定。无命中时用已打开目录、仓库或文件所在目录。 |
| `install` | 安装方式数组（按偏好顺序）：`[{ "via": "npm", "command": "npm install -g ..." }]`；服务器缺失时 Winc 提供第一个其包管理器已安装的方式，经用户同意后在终端运行（命令需权限覆盖）。 |
| `features` | 协议外请求支持：`["switchSourceHeader"]`（source/header 切换）。 |
| `tools` | 服务器自带的格式化/检查工具名数组；当其中之一是该语言的 format 命令时，Winc 直接请求运行中的服务器。 |
| `npmPackage` / `companion` | `npmPackage`：服务器所在 npm 包 `{ "name", "loads"?, "without"? }`；`companion`：为同一文档同时运行的另一个服务器（需 `npmPackage`），给定初始化选项并应答本服务器的 `tsserver/request` 通知。 |

LSP 工具命令需在 `permissions` 中声明启动该程序的权限。

## debuggers（调试适配器）

字段（`type` 必填，对应调试配置里的 `type`）：

`type`、`language`/`languages`、`command`（或 `commands`：字符串数组或按系统映射，按序尝试，第一个找到程序的启动；首参为不存在的 `.js` 时跳过）、`args`、`env`、`port`（true 连接适配器在 stdout 打印的端口；默认走 stdin/stdout）、`arguments`（默认启动参数）、`commonArguments`（launch/attach 公用参数；文本可含 `${file}`/`${fileDirname}`/`${workspaceFolder}`）、`envFormat`（`object`/`list`）、`program`（无配置调试当前文件时的 `program` 参数）、`interpreter`（`{ language, paths, args, installArgs }`，用项目解释器替代命令）、`rootMarkers`、`importPathVariable`（如 `PYTHONPATH`）、`nativePrograms`、`install`（仅提示）、`platforms`、`localBin`、`when`。

## formatters / fixers（格式化与修复）

`formatters` 项：`language`（必填）、`command`（必填；可用 `${setting:key}`）、`platforms`、`localBin`、`formatOnSave`（仅当前生效且用户/项目未设置格式命令时生效；`editor.formatOnSave` 优先）、`when`（仅 `settings`）。

`fixers` 项：`tool` 结构：`language`、`command`（必填）、`platforms`、`localBin`、`when`。格式化/修复命令从标准输入读取文档。

## snippets（代码片段文件）

每项：`{ "language": "<语言 id 或 *>", "path": "snippets/xx.json" }`。
片段文件是 JSON 对象：键为片段名；值包含 `prefix`（文本或数组）、`body`（文本或行数组，支持 `$1`、`${2:placeholder}` 等制表位）、可选 `description`、`scope`（逗号分隔的语言列表）。占位符变换有上限（每个片段 ≤64 个变换、正则 ≤512 字节）。

用户/项目的同名片段可覆盖或隐藏（`null`）插件片段。

## themes / fileIcons / localizations

- `themes`：主题文件相对路径数组。主题文件为 JSON/JSONC（含 `base`、`dark`、`colors` 等配色字段，参考 `crates/winc-theme/src/custom.rs`）。
- `fileIcons`：每项 `{ "icon": "icons/x.svg", "extensions": ["x"], "fileNames": ["Makefile"] }`。SVG ≤16 KiB，最长边按 13px 绘制，保留颜色（形状需显式 `fill`，否则黑色）；不跟随外部引用，仅绘制内嵌图片；单个扩展名/文件名在插件内只能出现一次；同名时已启用列表靠前的插件优先。完整文件名优先于扩展名，扩展名长者优先（`spec.ts` 胜过 `ts`）；扩展名匹配忽略大小写，文件名区分大小写。每项最多 128 个扩展名/文件名。
- `localizations`（界面语言包）：每项 `{ "id": "pt-BR", "name": "Português", "path": "locales/pt-BR.ftl" }`，`path` 可为 `.ftl` 文件或包含 `.ftl` 的目录；内容为 Fluent。内置 `zh-CN`、`en-US` 不可覆盖。

## pickerProviders（Quick Open 来源）

必填：`id`、`title`、`command`、`accept`。

| 字段 | 说明 |
| --- | --- |
| `id` | 来源 id，`picker:<plugin>.<id>` 打开。 |
| `title` | 在 Quick Open、命令面板与快捷键设置中显示。 |
| `trigger` | 在 Quick Open 中触发的输入前缀（如 `"= "`、`"npm "`）；须含 `-`/`_` 以外的符号或以空格结尾，不以 `>`、`@`、`#`、`:`、`~` 开头，不含 `.` 或 `/`。 |
| `mode` | `load`（默认）：打开时运行一次 `command`，Winc 按 label/detail 过滤排序；`query`：用户停止输入 150 ms 后重新运行命令，按输出顺序列出。 |
| `command` | 输出候选的命令（`pickerList` 结构：`command`、`args`、`cwd`、`env`、`shell` 等）；每行 `value<Tab>label<Tab>detail`（后两项可省），后台运行最长 10 秒，最多列前 5000 项/256 KiB。可用 `${project:root}`、`${plugin:dir}`、`${host:os}`、`${host:arch}`、非敏感设置，`query` 模式下还可用 `${picker:query}`。需 `process` 权限。 |
| `accept` | 选中后运行的命令（`pickerAccept` 结构：`command`、`args` 等），可用 `${picker:value}`、`${picker:label}`、`${picker:detail}`、`${picker:query}` 及其他命令变量（文件/选区/文档变量不可用）。 |

## pages（页面声明，代码插件核心）

每项：`id`（`page:<plugin>.<id>` 打开）、`title`、`opens`（文件名模式数组，如 `*.py`、`Pipfile`）、`where`（`tab` 默认 / `sidebar` / `section` / `panel` / `dock` / `preview`）。

- 普通 `tab` 页面一个标签；带 `opens` 的是**文件页**，每个文件一个标签，匹配文件在插件启用且进程获批时默认用该页打开（可在 Open With 切换；`sidebar`/`section`/`panel`/`dock`/`preview` 不能带 `opens`）。
- 多个页面匹配时先列出的优先，除非用户显式设了默认；插件不可用时回退内置查看器。
- 页面布局与交互见 `references/code-plugins.md`。
