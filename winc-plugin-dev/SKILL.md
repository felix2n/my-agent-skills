---
name: winc-plugin-dev
description: >
  为 Winc（Rust/CPUI 桌面编辑器，github.com/DEEIX-AI/winc）开发、校验、打包与发布插件。当用户提到 Winc 插件、plugin.json、declarative/code 插件、contributes（commands/menus/buttons/settings/inputs/languages/languageServers/formatters/fixers/debuggers/snippets/themes/keybindings/dialogs/pages/pickerProviders/fileIcons/localizations）、`winc plugin new|check|pack|import-vscode`、代码插件主进程 JSON-RPC 协议（Content-Length 帧、winc/initialize、winc/render、winc/click、winc/readFile 等）、permissions/requires/platforms、Winc Registry 发布，或把 VS Code 扩展迁移为 Winc 插件时触发。即使用户没有明确说"Winc 插件"，只要涉及 Winc 编辑器的插件清单或插件主进程协议，也应使用此技能。
---

# Winc 插件开发

Winc 是用 Rust + CPUI 构建的轻量桌面编辑器（官网 <https://winc.si>，仓库 `DEEIX-AI/winc`）。
插件是一个含 `plugin.json`（v1 清单）的目录：**声明式插件（declarative）**只描述贡献点，**代码插件（code）**额外带一个主进程，通过 JSON-RPC 与编辑器交互。

**权威来源（编写本技能时对照）**

| 来源 | 地址 |
| --- | --- |
| 清单 JSON Schema（真身在 `crates/winc-config/plugin.schema.json`） | `https://winc.si/schema/plugin.schema.json` |
| 用户手册 18 章「Plugins」 | `https://winc.si/manual/plugins/` |
| Registry 插件规范 v1 / 收录要求 | `https://github.com/DEEIX-AI/winc-registry/blob/main/docs/plugins/README.zh-CN.md` |
| 官方插件示例（声明式 + 代码插件） | `https://github.com/DEEIX-AI/winc-plugins` |

版本基线：Winc 0.4.0；`manifestVersion: 1`；代码插件协议 1，capability revision 47（随版本递增；字段按名称协商）。
本地 `winc plugin check` 会按开发插件加载过程校验，是判断清单是否有效的第一手依据。

## 两类插件

| 类型 | `type` | 顶层 `main` | 能力 |
| --- | --- | --- | --- |
| 声明式 | `declarative` | 禁止 | 命令、按钮、菜单、快捷键、片段、语言/语法、主题、语言服务器、格式化/修复、调试器、设置/输入、对话框、文件图标、界面语言包、Go to File 来源 |
| 代码 | `code` | 必需 | 继承声明式全部贡献点，另可启动本地进程：交互页面、文档订阅、补全、格式化、编辑器标注/诊断、终端与文件访问等 |

> 代码插件不是新格式：清单仍然是同一份 `plugin.json`，只是 `type: "code"` 且多了 `main`。

## 最小清单

声明式（示例：在 Git 项目终端里执行 `git status`）：

```json
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "manifestVersion": 1,
  "type": "declarative",
  "id": "acme.tools",
  "name": "Acme Tools",
  "version": "1.0.0",
  "winc": ">=0.4.0",
  "license": "MIT",
  "permissions": [{ "kind": "process", "command": "git" }],
  "contributes": {
    "commands": [
      {
        "id": "status",
        "title": "Git Status",
        "command": "git",
        "shell": false,
        "args": ["status", "--short", "--branch"],
        "in": "terminal",
        "when": { "projectFiles": [".git"] }
      }
    ],
    "buttons": [
      { "command": "status", "where": "toolbar", "title": "Git Status", "icon": "winc:run", "when": { "projectFiles": [".git"] } }
    ]
  }
}
```

代码插件（`winc plugin new <id> --code` 生成的结构）：

```json
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "manifestVersion": 1,
  "type": "code",
  "id": "acme.hello",
  "name": "%plugin.name%",
  "description": "%plugin.description%",
  "version": "0.1.0",
  "winc": ">=0.4.0",
  "license": "MIT",
  "permissions": [{ "kind": "process", "command": "python3" }],
  "main": { "command": "python3 ${plugin:dir}/main.py" },
  "contributes": {
    "settings": [{ "key": "greeting", "title": "Greeting", "description": "Text shown at the top of the page.", "type": "string", "default": "Hello" }],
    "pages": [{ "id": "hello", "title": "Hello" }],
    "buttons": [{ "command": "page:acme.hello.hello", "where": "tabBar", "title": "Hello", "icon": "winc:layers" }],
    "keybindings": [{ "key": "ctrl+alt+h", "command": "main:acme.hello.wave" }]
  }
}
```

必需字段共 7 个：`manifestVersion`、`type`、`id`、`name`、`version`、`winc`、`license`。
`id` 至少两段（英文句点分隔），每段仅小写字母/数字/`_`/`-`；`winc.*` 留给官方插件。
`%key%` 引用 `locales/<语言>.json` 中的字符串（如 `locales/en-US.json`、`locales/zh-CN.json`）。

## 工作流

1. **判定类型**：只声明贡献点 → `declarative`；需要自绘页面、跟随文档、补全/格式化、调用 Winc 宿主能力 → `code`。
2. **生成骨架**：
   ```bash
   winc plugin new acme.tools -o acme-tools          # 声明式（示例命令在终端跑 git status）
   winc plugin new acme.hello -o acme-hello --code   # 代码插件（Python 3 主进程样例）
   ```
   也可在命令面板执行 `Plugins: New Plugin…` / `Plugins: New Code Plugin…`，Winc 会把目录登记为开发插件并打开 `plugin.json`。
3. **编辑清单与资源**：按 `references/manifest.md` 填字段，按 `references/declarative.md` 或 `references/code-plugins.md` 写贡献点。
4. **静态校验**：
   ```bash
   winc plugin check acme-tools
   ```
   错误/警告逐条给出文件、行列与严重程度；0 errors 才算通过。退出码：`0` 通过、`1` 有错误或写结果失败、`2` 目录不可读/输出目录非空。
5. **在 Winc 中实机测试**：`Settings → Plugins → Add Plugin → Load Development Plugin`，选插件目录 → 审核并按需批准 `permissions` → 启用插件。开发插件优先于同 ID 的已安装副本；修改权限后需要重新批准。
6. **打包与发布**：`winc plugin pack acme-tools -o acme-tools.zip`；发布到 Winc Registry 见 `references/authoring-cli.md`。

## 权限速查

`permissions` 是清单级必批项；未列出的权限所对应请求会被拒绝。

| 权限写法 | 作用 / 覆盖的请求 |
| --- | --- |
| `"file"` 或 `{"kind":"file","scope":"workspace"}` | 读写当前工作区文件；`scope: "all"` 可读写工作区外文件 |
| `"edit"` | 通过编辑器改工作区文本（`winc/writeFile` 带 text、`getBaseline`、`listChanges`、`keepChanges`、`rejectChanges`）；读文件仍需 `file` |
| `"keys"` | 接收编辑器按键（`winc/editorKey`） |
| `"commands"` | 执行编辑器命令、模拟按键、设选区（`winc/runCommand`、`winc/sendKeys`、`winc/setSelection`） |
| `"projects"` | 查看/打开项目（`winc/getProjects`、`winc/openFolder`） |
| `"terminals"` | 查看窗口内终端标签并在用户触发后粘贴（`winc/listTerminals`、`winc/pasteTerminalText`）；插件自己打开的终端另需 `process` |
| `"process"` | 启动任意程序 |
| `{"kind":"process","command":"git"}` | 只允许启动指定程序；可加 `"args"` 限定仅 `shell:false` 且前缀参数一致的命令 |

`process` 权限必须覆盖清单中出现的每个可执行程序：`contributes.commands` 的 `command`、`languageServers`/`formatters`/`fixers`/`debuggers` 的命令、`main.command`、`install` 命令等。`${plugin:dir}/路径` 形式可指向插件目录内的二进制或脚本。

## 命令与目标引用语法

| 目标 | 写法 |
| --- | --- |
| 插件命令（`contributes.commands` 的 `id`） | `status`（不带点的 id 相对本插件） |
| 片段 | `snippet:<plugin-id>.<snippet-name>` |
| 对话框 | `dialog:<plugin-id>.<dialog-id>` |
| 页面 | `page:<plugin-id>.<page-id>` |
| 代码插件动作（`winc/action` 的 `action`） | `main:<plugin-id>.<action>` |
| Quick Open 来源 | `picker:<plugin-id>.<provider-id>` |
| Winc 内置命令 | 完整内置命令 id（无点号视为内置，或按文档写全） |

按钮/菜单/快捷键的 `command`、`contributes.commands` 的 `when`，以及 `dialog`/`page`/`picker` 的标题都可用 `%key%` 本地化。

## 参考文件

| 文件 | 内容 |
| --- | --- |
| `references/manifest.md` | `plugin.json` 全字段：顶层、permissions、requires、platforms、categories、problemPatterns、main 概览、locales、校验与兼容规则 |
| `references/declarative.md` | 全部 `contributes`：commands、buttons、menus、keybindings、settings、inputs、dialogs、languages、languageServers、debuggers、formatters/fixers、snippets、themes、fileIcons、localizations、grammarFragments、pickerProviders、pages；`when` 条件与 `${...}` 变量 |
| `references/code-plugins.md` | 代码插件 `main`、Content-Length 帧、`winc/initialize`、事件/通知/请求/宿主请求全表、页面节点模型、`winc/render`/`winc/update`、文档订阅、补全与格式化、限制 |
| `references/authoring-cli.md` | `winc plugin new/check/pack/import-vscode`、开发插件加载、打包收集规则、发布到 Registry、常见报错定位 |

## 关键约束与常见坑

- **声明式不能写 `main`，代码插件必须写 `main`**；`type` 与 `main` 不匹配会被 `check` 直接判错。
- `winc` 版本范围要覆盖目标 Winc 版本（如 `>=0.4.0,<0.5.0`）；省略比较符按精确匹配处理。
- `main.command` 一律写成 `${plugin:dir}/main.py` 这类显式路径：`pack` 只会收集清单能解析到路径的文件；额外模块/数据用 `main.files` 逐个列出（目录、隐藏文件、符号链接不打包）。
- `main.command` 由 Winc **不经 shell** 直接启动；带解释器时仍要写 `${plugin:dir}` 路径。
- 声明式命令默认 `shell: true`；涉及 `args`/变量安全时应显式 `"shell": false`，并用 `args` 传参。
- `in` 默认 `terminal`；`output`（`notify`、`replaceSelection`、`replaceSelectionAndKeep`、`insert`、`replaceDocument`、`newDocument`、`clipboard`、`open`、`openFolder`、`popup`）只用于 `in: "background"`。
- `confirm` 不适合与 `runOnSave` 同用。
- 页面事件由 Winc 主动推送；先收到 `winc/initialize`（内含 `settings` 等）再收到 `winc/pageOpened`/`winc/click` 等；每次 `winc/render` 整页替换。
- 代码插件进程空闲 5 分钟（没有页面、不跟随文档等）会被 Winc 请求 `winc/exit`；收到后应退出。
- `winc.*` 插件 ID 属于官方；社区插件 ID 用自有前缀（如 `acme.*`）。
- 修改已安装插件的来源会清空已保存的 secrets 并重新要求批准。
- 语言扩展中 `grammar` 与 `extends` 二选一；`extends` 复用内置语言的高亮与注释/缩进设置，但保留自己的 language id，因此内置语言的 LSP/格式化/片段不会自动套用。
- 发布要求：`plugin.json` 用标准 JSON（本地可用 JSONC，但 Registry 要标准 JSON）、字段名不重复；每个版本的已发布文件不可修改，更新要改版本号并重新提交。
