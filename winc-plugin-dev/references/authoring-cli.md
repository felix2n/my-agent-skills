# Winc 插件创作、打包与发布（CLI 与流程）

依据：`crates/winc-app/src/cli/plugin.rs`、`app/plugins/authoring/{new,check,pack,vscode}.rs`、`app/plugins/{sources,install}.rs`、`crates/winc-registry/docs/plugins/README.zh-CN.md`、用户手册 18 章。

## 1. `winc plugin` 子命令

`winc plugin` 仅在第一个参数是 `plugin` 且第二个参数是已知子命令（或 `-h`/`--help`）时按子命令处理；当前目录没有名为 `plugin` 的文件/目录时，`plugin` 后缺命令或命令无法识别也按子命令报错。其余情况仍按「打开目录/文件」处理。

| 命令 | 说明 |
| --- | --- |
| `winc plugin new <id> [-o <目录>] [--code]` | 按插件 id 生成与「新建插件」相同的目录（`--code` 生成代码插件样例），并随即运行 `check`。`-o` 缺省时在当前目录建名为 `<id>` 的目录。 |
| `winc plugin check [目录]` | 按开发插件的加载过程读取插件目录并列出问题（文件:行:列 + 严重度 + 说明），最后给出错误与警告数量。仓库根目录或 `plugins/` 目录会按与安装相同的发现规则逐个检查其中的插件并给汇总。 |
| `winc plugin pack [目录] [-o <zip>]` | 先检查；无错误时把插件可用文件写成 ZIP（确定性：条目按路径排序、修改时间固定、相同文件产生相同压缩包）。`-o` 缺省为当前目录的 `<id>-<version>.zip`。 |
| `winc plugin import-vscode <扩展目录> [-o <目录>]` | 把 VS Code 扩展 `package.json` 中声明式内容转换为新的 Winc 插件目录，随后 `check`。只读取扩展目录内的文件（解析符号链接后位于目录外的文件不读）。 |
| `winc plugin -h` / `--help` | 显示用法。 |

退出码：`0` 通过；`1` 插件有错误或无法写出结果；`2` 插件目录/扩展目录无法读取、输出目录非空等。

创建行为：`new` 在目标目录已存在且非空、或不是目录时拒绝且不写任何文件；写入中途失败会清理已写入内容。新目录生成 6 个文件（声明式）：`plugin.json`、`locales/en-US.json`、`locales/zh-CN.json`、`icons/git-status.svg`、`README.md`、`CHANGELOG.md`；`--code` 生成 `plugin.json`、两份 locale、`main.py`、`OVERVIEW.md`、`CHANGELOG.md`。

`new` 生成的 `winc` 范围是 `>=<当前 Winc 版本>`；`id` 已通过 `valid_id` 校验，`name` 按 id 最后一段的首字母大写拟定（可在语言文件修改）。

## 2. 校验（check）关注点

`winc plugin check [目录]` 与编辑器内清单诊断（`crates/winc-config/src/plugin/authoring`）使用同一套解析与校验：

- JSONC 解析与源码定位：问题定位到键或值（行列从 1 开始）。
- 顶层未知键、类型错误、缺必填、`id`/`version`/`winc` 范围不合法。
- 未知键与枚举非法：`contributes` 及各子结构均为严格字段集（见 `references/manifest.md`、`references/declarative.md`）。
- `type` 与 `main`：声明式禁止 `main`，代码插件必须有 `main`。
- 权限覆盖：每条命令/工具/主进程命令都必须被 `permissions`（及 `platforms`）覆盖；`env` 中改 `PATH` 等需 `process` 权限。
- 文件引用：`grammar`、`snippets.path`、`fileIcons.icon`、`themes`、`localizations.path`、`main.files`、`${plugin:dir}/…` 路径必须存在、合规（不以点开头、无 `..`、非符号链接）。
- 目标引用：菜单/按钮/快捷键/对话框按钮引用的命令、对话框必须存在（命名规则见 `SKILL.md`）。
- 本地化：`%key%` 引用的键必须在语言文件中存在；语言包、片段、词法定义、图标加载问题会带文件与行号。
- `problemPattern` 正则必须有效；自定义变量引用须存在。

输出形态（示意）：

```text
plugin.json:12:5 error: ...
locales/zh-CN.json:3:1 warning: ...
acme-tools: 0 errors, 1 warning
```

## 3. pack 收集规则

`winc plugin pack` 只把「插件可用文件」放进 ZIP，全部位于包根：

- `plugin.json`；
- `locales/` 中的语言文件；
- 清单引用的文件：`main.command` 中出现的 `${plugin:dir}/…` 入口、`main.files` 列出的文件、命令/候选发现命令/进程权限中以 `${plugin:dir}/` 引用的文件、`grammar`、`snippets`、`themes`、`fileIcons`、`localizations`、`OVERVIEW*.md` 等；
- 顶层的 `OVERVIEW.md`、`OVERVIEW.<语言>.md`；
- 顶层以 `README`、`CHANGELOG`、`LICENSE` 开头的文件（不区分大小写）。

不打包：以点号开头的隐藏文件/目录及其后内容、符号链接、目录（`main.files` 只逐项列文件，不递归目录）、路径两两仅大小写不同（报错）。清单引用但无法打包的文件会报错并失败。

`main.files` 示例：`"files": ["helper.py", "data/labels.json"]`。

## 4. 本地开发插件（Load Development Plugin）

1. 生成/编辑插件目录。
2. 在 Winc 打开 `Settings → Plugins → Add Plugin → Load Development Plugin`，选择插件目录（若 Plugins 页面缺失，先在 `Settings → Modules` 启用 Plugins）。
3. 审核并批准其 `permissions`，启用插件。
4. 修改文件后重新加载/重启插件；Winc 按目录加载开发插件，**开发插件优先于同 ID 的已安装副本**。
5. 移除开发插件会注销它但保留源文件。
6. 也可在命令面板执行 `Plugins: New Plugin…` / `Plugins: New Code Plugin…`，等同 `new` 并用对话框选择标识/名称/位置后登记为开发插件。

其他安装来源（`Settings → Plugins → Add Plugin`）：

- HTTPS Git URL（跟随默认分支；目录内 `plugins/<目录>/` 或单个插件目录；多个插件时选一个安装）；
- 本地文件夹（仓库根、`plugins/` 或单个插件目录）；
- ZIP 压缩包（额外允许一层仓库包装目录）；
- 目录/ZIP 安装更新方式 = 重新安装一份；切换来源会清空已保存的 secrets 并重新要求批准。

来源内查找规则：单个目录自身有 `plugin.json` 即视为一个插件；否则有 `plugins/` 时从其中找；再否则把直接子目录当插件集合。忽略以点开头的目录与符号链接，不递归进入其他目录；一个来源最多 64 个插件。

## 5. 发布到 Winc Registry

登记文件位于 `DEEIX-AI/winc-registry` 仓库的 `plugins/<id>.toml`，包含插件目录、`version` 与完整 commit SHA；代码插件还需源码与按平台的构建（`main.binaries`）。向该仓库提交 PR。

发布前必须：

- 插件目录含 `plugin.json`、`README.md`、`LICENSE`（必填），可选 `README.zh-CN.md`、`CHANGELOG.md`、`locales/`。
- `plugin.json` 使用**标准 JSON**（本地可 JSONC，Registry 要求标准 JSON 且字段名不重复）。
- `plugin.json` 的 `version` 与注册文件中的 `version` 完全一致。
- 版本发布后保持文件不变；更新需提升 `version` 并重新提交 PR。
- 代码插件的预编译程序发布在注册仓库的 GitHub Release；其完整源码须在同一仓库，由 GitHub Actions 从源码构建（PR 附构建记录链接）；README 须说明程序读取、保存和发送给其他服务的数据。
- 社区代码插件显示在 0.4.0 之后版本的 Winc 市场，且不能作为其他插件的 `replacement`。
- 多语言插件介绍：默认 `README.md`，翻译 `README.<语言标识>.md`（如 `README.zh-CN.md`、`README.zh-Hant-TW.md`），UTF-8、≤1 MiB；客户端按完整语言标识 → 纯语言代码 → 默认介绍匹配。

## 6. 从 VS Code 扩展迁移（import-vscode）

`winc plugin import-vscode <扩展目录> [-o <目录>]`：

- 读取扩展的 `package.json`（JSONC）与 `package.nls.json`（解析 `%key%` 默认文字）；
- 转换：代码片段、语言及其 `language-configuration.json`、配色主题；
- 其余贡献点（语法文件、快捷键、命令、菜单等）与扩展代码会在汇总中列出（需手工迁移或改写成 Winc 的 `contributes` 对应项，见 `references/declarative.md`）；
- 写出后按 `check` 检查结果。

## 7. 排障速记

| 现象 | 排查方向 |
| --- | --- |
| `check` 报权限未覆盖 | 在 `permissions` 增加对应 `process`（具名程序名或 `${plugin:dir}/…` 路径）；shell 命令需解析首程序名命中 |
| 打包后缺少文件 | 入口/资源必须通过清单显式引用（`main.command` 的 `${plugin:dir}/…`、`main.files`、`grammar`、`snippets` 等）；目录不会被递归打包 |
| 页面不显示 | 按钮/命令引用是否为 `page:<plugin>.<id>`；页面 `id` 与 `contributes.pages` 一致；进程是否已启动并收到 `winc/pageOpened` |
| 按钮点击无反应 | 节点 `id` 与处理 `winc/click` 的 `params.id` 一致；每次状态变化后重新 `winc/render` 或 `winc/update` |
| 主进程没启动 | `main.command` 路径与权限；插件未启用或未批准权限；`winc` 版本范围不满足当前 Winc |
| 代码插件请求被拒 | 对应权限（`file`/`edit`/`commands`/`projects`/`terminals`/`process`）是否已声明并获批；请求前检查 `capabilities` |
| 跨平台失败 | 用 `platforms` 与按系统 `command` 映射；`main.command` 对象缺少当前系统键且无默认时不会启动 |
