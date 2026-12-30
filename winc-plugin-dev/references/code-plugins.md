# Winc 代码插件（code）协议参考

依据：`crates/winc-app/src/app/plugins/code/*`（`messages.rs`、`capabilities.rs`）、`crates/winc-app/src/app/plugins/scaffold/code.rs`、`crates/winc-config/src/plugin/main.rs` 与 `plugin.schema.json`。
版本基线：协议 1，capability revision 47（截至编写时 main 分支；`capabilities.limits` 由 `winc/initialize` 下发）。

## 1. 清单中的 `main`

| 字段 | 说明 |
| --- | --- |
| `command` | 必填。字符串或按系统映射（`macos`/`linux`/`windows`，显式系统优先于默认）。Winc **不经 shell** 直接启动。必须由 `platforms` 与 `process` 权限允许。 |
| `files` | 随主进程打包的额外文件（逐项相对路径；目录、隐藏文件、符号链接不打包）。 |
| `platforms` | 进程可运行的系统。 |
| `documents` | 订阅的文本文档语言 id 数组，`*` 表示所有语言。 |
| `documentPatterns` | 文件名模式（`*`、`?`），限定 `documents` 的订阅范围；没有 `documents` 时匹配任意语言。 |
| `completion` | `{ "languages": [...], "triggerCharacters"?: ["."], "transform"?: false }`：参与补全（`transform: true` 时还可过滤排序语言服务器候选）。 |
| `formatting` | `{ "languages": [...] }`：参与格式化；这些语言同时被 `documents` 跟随。保存时 3 秒内、其余 30 秒内应答。 |
| `worktrees` | 新建工作树后启动进程发送 `winc/worktreeCreated`。 |
| `messages` | 其他窗口发消息时启动进程接收 `winc/postMessage`。 |
| `binaries` | 预编译程序下载表：键 `<系统>-<架构>`（`macos-arm64`、`macos-x64`、`linux-arm64`、`linux-x64`、`windows-arm64`、`windows-x64`），值为 `{ "url", "sha256", "size" }`，指向含可执行文件的 ZIP。安装时按系统/架构下载并校验大小与 SHA-256。 |

```json
{
  "main": {
    "command": { "default": "node ${plugin:dir}/main.js", "windows": "node ${plugin:dir}/main.js" },
    "files": ["lib/helper.js", "data/labels.json"],
    "platforms": ["macos", "linux", "windows"],
    "documents": ["markdown"],
    "documentPatterns": ["*.md"]
  }
}
```

要点：

- 路径必须写成 `${plugin:dir}/…`（即使带解释器参数也一样），否则 `pack` 不会收集入口文件。
- 注释/日志：stdout 只用于协议帧，调试信息写到 stderr（Winc 的插件 Output 面板可见）。
- 进程空闲 5 分钟（无页面、不跟随文档等）时，Winc 发送 `winc/exit`，进程应退出。

## 2. 传输与帧

- 基于 stdin/stdout 的 JSON-RPC 2.0 风格消息，**带 Content-Length 头**：

```text
Content-Length: 123\r\n
\r\n
{ "jsonrpc": "2.0", "method": "winc/render", "params": { ... } }
```

- 读消息：按行读到空行，取 `Content-Length`（大小写不敏感），再读取该字节数的 UTF-8 JSON 正文。写消息同理，写完 flush。
- 大小上限：`winc/render`、`winc/update`、`winc/putImage` 允许 4 MiB；其余消息 1 MiB。请求 id 为字符串时 ≤1024 字节。
- 方向约定：
  - Winc → 插件：**事件**（无 id 的通知，方法名多为 `winc/…`）；**宿主请求**（带 id，需回 JSON-RPC 响应，如 `winc/completion`、`winc/format`、`winc/save`、视图请求）。
  - 插件 → Winc：**通知**（`winc/render`、`winc/notify` 等，无 id）；**请求**（带 id，等 Winc 响应，如 `winc/readFile`）。
  - 取消请求：任一方发 `$/cancelRequest`，参数 `{ "id": <原请求 id> }`。
- 未识别的 `winc/…` 方法会被忽略；参数错误会记入 Output 面板。

## 3. 启动与 `winc/initialize`

Winc 在页面打开、动作触发或匹配文档就绪时启动进程（进程可能被多个页面/文档共享）。第一条消息固定是事件 `winc/initialize`，字段：

| 字段 | 内容 |
| --- | --- |
| `protocol` | 协议版本（数字 `1`） |
| `version` | 宿主 Winc 版本字符串 |
| `capabilities` | 能力表：`revision`、`nodes`、`notifications`、`requests`、`events`、`hostRequests`、`builtinIcons`、`nodeProperties`、`changeProperties`、`fields`、`limits`、`largeMessages` 等（按名称协商） |
| `plugin` | 本插件 id（字符串） |
| `locale` | 当前界面语言标签 |
| `window` | 窗口编号 |
| `settings` | 本插件当前设置值（对象） |
| `workspace` | 当前工作区信息 |
| `folders` | 当前文件夹列表（`[{ path, remote }]`） |

示例中的处理方式（Python 模板）：

```python
if method in ("winc/initialize", "winc/settingsChanged"):
    state["settings"] = params.get("settings", {})
    for page in state["open"]:
        render(page)
elif method == "winc/pageOpened":     # params: tab, path, remote, preview, width, height (+ page)
    state["open"].add(params["page"])
    render(params["page"])
elif method == "winc/pageClosed":     # params: tab (+ page)
    state["open"].discard(params["page"])
elif method == "winc/click":          # params: tab, id, item, url, version, ...
    state["count"] = 0 if params.get("id") == "reset" else state["count"] + 1
    render(params["page"])
elif method == "winc/action" and params.get("action") == "wave":  # main:<plugin>.wave
    send("winc/notify", {"message": state["settings"].get("greeting", "Hello")})
elif method == "winc/exit":
    return
```

> 事件字段以 `winc/initialize` 下发的 `capabilities.fields` 为准（如 `winc/pageOpened: tab path remote preview width height`；`winc/click: tab id item url version view snapshot position`）。官方 Python 模板从 `winc/pageOpened`、`winc/pageClosed`、`winc/click` 读取 `params["page"]`（页面标识），再用 `winc/render` 的 `page` 字段回写同一标识；`tab` 区分同一页面的多个标签。

### 3.1 Winc → 插件 事件（通知）

- 生命周期：`winc/initialize`、`winc/exit`
- 设置/环境：`winc/settingsChanged`、`winc/workspaceChanged`、`winc/foldersChanged`、`winc/filesChanged`、`winc/projectsChanged`、`winc/message`、`winc/worktreeCreated`、`winc/connectionChanged`
- 页面：`winc/pageOpened`、`winc/pageClosed`、`winc/pageMoved`、`winc/pageResized`、`winc/click`、`winc/activate`、`winc/focused`、`winc/scrolled`、`winc/input`、`winc/change`、`winc/submit`、`winc/key`、`winc/paste`、`winc/drop`、`winc/action`
- 文档/编辑器：`winc/documentOpened`、`winc/documentChanged`、`winc/documentClosed`、`winc/documentSaved`、`winc/activeEditorChanged`、`winc/selectionChanged`、`winc/editorKey`、`winc/modeChanged`、`winc/keymapChanged`、`winc/statusClicked`、`winc/decorationClicked`
- 终端/项目：`winc/projectsChanged`、`winc/foldersChanged`、`winc/filesChanged`

### 3.2 Winc → 插件 宿主请求（需应答）

`winc/save`、`winc/revert`、`winc/viewLayout`、`winc/viewTile`、`winc/viewLayer`、`winc/viewEdit`、`winc/viewMap`、`winc/canvasFrame`、`winc/completion`、`winc/format`。

## 4. 插件 → Winc

### 4.1 通知（无应答）

| 方法 | 用途 / 参数示例 |
| --- | --- |
| `winc/render` | 绘制/整页替换页面：`{ "page": "<page-id>", "tab"?: <number>, "nodes": [...], "width"?: "wide" }` |
| `winc/update` | 按节点 id 更新：`{ "page", "tab"?, "id", "node": {...} \| null }`；`changeProperties` 列出可局部更新的属性：checkbox→value、select→value、slider→value、play→value/playing/repeat、tabs→selected/close、tree→selected/expanded |
| `winc/notify` | 通知消息：`{ "message": "...", "level"?: ... }` |
| `winc/setTitle` | 设置页面标签标题：`{ "page", "tab"?, "title" }` |
| `winc/setDirty` | 页面/编辑器脏标记：`{ "page", "tab"?, "dirty", "version"?, "edits"?, "checkpoint"? }` |
| `winc/setInput` | 设置输入框值：`{ "page", "tab"?, "id", "value" }` |
| `winc/openUrl` | 打开链接：`{ "url" }`（仅 `http`/`https`/`mailto`） |
| `winc/openFile` | 打开文件：`{ "path", "remote"?, "view"?, "line"?, "column"? }` |
| `winc/putImage` | 缓存图片供节点引用（允许 4 MiB 大消息） |
| `winc/setColors` | 文档语法着色：`{ "document", "revision", "lines"?: {"start","end"}, "kinds": ["keyword", ...], "data": [line, column, length, kindIndex, ...] }`（`data` 每 4 项一个 token，行列从 1 开始） |
| `winc/setStatus` | 状态栏项：`{ "text", "tooltip", "align" }` |
| `winc/setBadge` | 徽标：`{ "page"?, "badge", "tooltip" }` |
| `winc/setFileMarks` / `winc/setLineMarks` / `winc/setDecorations` | 文件树/行号/行内装饰 |
| `winc/setDiagnostics` | 提交诊断（Problems 面板） |
| `winc/setGhostText` | 行内灰字建议 |
| `winc/redrawCanvas` | 请求重绘画布 |
| `winc/watchSelection` | 订阅选区变化 |
| `winc/postMessage` | 向其他窗口发送消息 |
| `$/cancelRequest` | 取消请求 |

### 4.2 请求（带 id，等待 Winc 应答）

`winc/focus`、`winc/reveal`、`winc/getEditor`、`winc/applyEdit`、`winc/setSelection`、`winc/run`、`winc/openTerminal`、`winc/terminalOutput`、`winc/waitTerminal`、`winc/killTerminal`、`winc/releaseTerminal`、`winc/showTerminal`、`winc/closeTerminal`、`winc/listTerminals`、`winc/pasteTerminalText`、`winc/readFile`、`winc/writeFile`、`winc/getBaseline`、`winc/listChanges`、`winc/keepChanges`、`winc/rejectChanges`、`winc/showPick`、`winc/showInput`、`winc/chooseFile`、`winc/showDiff`、`winc/openFolder`、`winc/getSymbols`、`winc/getSecret`、`winc/getProjects`、`winc/watchFiles`、`winc/lspServers`、`winc/lspRequest`、`winc/runCommand`、`winc/sendKeys`、`winc/getKeymap`。

权限与请求的对应（来自 Schema permission 描述）：

| 请求 | 需要的权限 |
| --- | --- |
| `winc/readFile`、`winc/writeFile`（读） | `file` |
| `winc/writeFile`（带 text）、`winc/getBaseline`、`winc/listChanges`、`winc/keepChanges`、`winc/rejectChanges` | `edit`（+ 读文件仍需 `file`） |
| `winc/editorKey`（事件） | `keys` |
| `winc/runCommand`、`winc/sendKeys`、`winc/setSelection` | `commands` |
| `winc/getProjects`、`winc/openFolder` | `projects` |
| `winc/listTerminals`、`winc/pasteTerminalText` | `terminals`（插件自己 `winc/openTerminal` 的终端由 `process` 覆盖） |
| `winc/run`、终端/语言服务器/命令启动的程序 | `process`（具名程序权限或全权） |

调用方最好检查 `capabilities` 里是否包含所需方法与节点类型，兼容不同版本。

## 5. 页面节点模型

- 页面标签由声明中的 `contributes.pages` 定义（`page:<plugin>.<page-id>` 打开）；节点数组通过 `winc/render` 发送，每次都是整页替换。
- 节点公共字段：`id`（唯一标识，用于事件与 `winc/update`）、`type`（必填）、`text` 等；`id` 需为合法局部 id。
- 支持的 `type`（`capabilities.nodes`）：`heading`、`text`、`separator`、`button`、`code`、`link`、`list`、`progress`、`input`、`checkbox`、`select`、`slider`、`play`、`markdown`、`math`、`table`、`image`、`svg`、`animation`、`box`、`tabs`、`tree`、`documentView`、`canvas`。

常用节点的属性（`capabilities.nodeProperties`）：

| type | 属性（节选） |
| --- | --- |
| `heading` | `text` |
| `text` | `text`、`muted`、`spans`、`mono`、`tone` |
| `separator` | `bleed` |
| `button` | `text`、`primary`、`subtle`、`style`、`dismiss`、`disabled`、`tooltip`、`icon`、`compact` |
| `code` | `text`、`language`、`editable`、`label`、`disabled`、`tooltip`、`action`（`action.id`/`action.icon`/`action.tooltip`） |
| `link` | `text`、`url`（有 `url` 打开地址，否则回传 `id`） |
| `list` | `items`、`ordered` |
| `progress` | `kind`、`value`、`text`、`tone`、`bleed` |
| `input` | `label`、`tooltip`、`disabled`、`kind`、`multiline`、`minLines`、`submit`、`placeholder`、`value`、`keys`、`images` |
| `checkbox` | `label`、`tooltip`、`disabled`、`value`、`toggle` |
| `select` | `label`、`tooltip`、`disabled`、`kind`、`options`（`options.label`、`options.group`）、`value`、`compact`、`icon`、`opens` |
| `slider` | `label`、`tooltip`、`disabled`、`min`、`max`、`step`、`value`、`integer`、`vertical`、`readout` |
| `play` | `label`、`tooltip`、`disabled`、`min`、`max`、`step`、`value`、`interval`、`playing`、`repeat`、`showRepeat` |
| `markdown` | `source`、`activate` |
| `math` | `latex`、`display` |
| `table` | `caption`、`head`、`body` |
| `image` | `key`、`mime`、`data`、`alt`、`width`、`height`、`hotspots` |
| `svg` | `key`、`source`、`alt`、`width`、`height`、`hotspots` |
| `animation` | `frames`、`width`、`height`、`autoplay`、`loop`、`durations`、`labels` |
| `box` | `direction`、`gap`、`children`、`style`、`selected`、`maxHeight`、`anchor`、`grow`、`align`、`activate`、`backdrop`、`click`、`drop`、`reveal`、`open`、`float` |
| `tabs` | `kind`、`titles`、`children`、`selected`、`bleed`、`loading`、`closable` |
| `tree` | `selected`、`items`（`id`、`text`、`detail`、`icon`、`file`、`mark`、`count`、`tooltip`、`expanded`、`expandable`、`items`） |
| `documentView` | 由 Winc 按视口绘制的只读文档视图（`id`、`version`、`formats`、`features`、`maxTileRequests`、`height`、`tools`、`layoutRevision`） |
| `canvas` | 插件自绘画布（`id`、`version`、`formats`、`height`、`hover`、`label`），配合 `winc/view*`/`winc/canvasFrame` 宿主请求 |

交互事件（Winc → 插件）：

- `winc/click`：`{ page, tab, id, item?, url?, version?, view?, snapshot?, position? }`；按钮/链接/自定义节点点击。
- `winc/activate`：`{ page, tab, id, version }`；链接激活。
- `winc/input` / `winc/change` / `winc/submit`：输入框与控件变化（`change` 带 `item`）。
- `winc/key`：`{ page, tab, id, key }`；输入框按键。
- `winc/paste`：`{ page, tab, id, mime, data }`；`winc/drop`：`{ page, tab, id, paths }`；拖放文件。
- `winc/action`：`{ context: { plugin, page, tab, path, remote }, version }`；由快捷键 `main:<plugin>.<action>` 触发。

## 6. 文档订阅

当 `main.documents`（和/或 `main.formatting.languages`、`documentPatterns`）命中打开的文本文档（≤16 MiB）时，Winc 保持进程运行并推送：

| 事件 | 内容 |
| --- | --- |
| `winc/documentOpened` | `winc/getEditor` 的字段（除选区）+ `path`、`remote`、完整文本 |
| `winc/documentChanged` | `baseRevision` 与相对上次的变更（每项 `start`/`end` 为变更前文本的 1-based 行列，字符计数，按序应用，附新文本）；或 `refresh` 重发全文 |
| `winc/documentClosed` | 取消订阅（语言或路径变化时先关闭旧订阅，再在仍匹配时重开） |
| `winc/documentSaved` | 含 `revision` |

进程可回应 `winc/setColors`（着色）、`winc/setLineMarks`（行号区标记修改行）、`winc/setDecorations`（行旁文字/图标）、`winc/setDiagnostics`、`winc/setGhostText` 等。

## 7. 补全与格式化（`main.completion` / `main.formatting`）

- **补全**：Winc 发宿主请求 `winc/completion`，参数：`document`、`revision`、`position`、`trigger`（`character` 等）；还可收到 `items`（语言服务器候选）与 `keep`；应答项字段：`label`、`kind`、`detail`、`documentation`、`filterText`、`sortText`、`insertText`、`snippet`、`range`、`additionalEdits`；可带 `isIncomplete`。
- **格式化**：Winc 发宿主请求 `winc/format`：`document`、`revision`、`language`、`options`（`tabSize`、`insertSpaces`）、`range`（`start`/`end`）；应答 `edits` 数组（`start`、`end`、`text`，最多 1000 项）。
- `winc/applyEdit` 也用于回写编辑（`edits` 可带 `snippet`）；`winc/applyEdit`/`winc/format` 应答中的编辑数上限为 1000。

## 8. 限制（`capabilities.limits` 节选）

- 消息正文：普通 1 MiB；`winc/render`、`winc/update`、`winc/putImage` 4 MiB；请求 id 字符串 ≤1024 字节；方法名记录 ≤100 字符。
- 页面：单插件 ≤32 个页面、最多 32 个 `opens` 模式；节点数、深度、单元格、图片尺寸、SVG 大小、帧数、热点数等均有上限（如 `MAX_NODES`、`MAX_DEPTH`、`MAX_CELL_TEXT`、`MAX_SVG`、`MAX_IMAGE`、`MAX_PIXELS`、`MAX_FRAMES`、`MAX_HOTSPOTS`）。
- 文档：单文档 ≤16 MiB；开启补全的语言 ≤64 个、触发字符 ≤16 个。
- 超限的节点会被丢弃并在 Output 面板记录；参数非法会返回 `-32602`（INVALID_PARAMS）或记录忽略。

## 9. 最小 Python 主进程（来自 `winc plugin new --code` 模板）

```python
import json, sys

state = {"settings": {}, "count": 0, "open": set()}

def read_message():
    length = None
    while True:
        line = sys.stdin.buffer.readline()
        if not line:
            return None
        line = line.strip()
        if not line:
            break
        name, _, value = line.partition(b":")
        if name.lower() == b"content-length":
            length = int(value)
    if length is None:
        return None
    return json.loads(sys.stdin.buffer.read(length))

def send(method, params):
    body = json.dumps({"jsonrpc": "2.0", "method": method, "params": params}).encode()
    sys.stdout.buffer.write(b"Content-Length: %d\r\n\r\n" % len(body) + body)
    sys.stdout.buffer.flush()

def render(page):
    nodes = [
        {"type": "heading", "text": state["settings"].get("greeting", "Hello")},
        {"type": "text", "text": f"The button was clicked {state['count']} times."},
        {"type": "button", "id": "count", "text": "Count", "primary": True},
    ]
    send("winc/render", {"page": page, "nodes": nodes})

# 主循环：按 method 分发 winc/initialize、winc/settingsChanged、winc/pageOpened、
# winc/pageClosed、winc/click、winc/action、winc/exit（见模板文件）
```

对应的清单片段（`type: "code"`）：

```json
{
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

## 10. 常见实现要点

- 主进程是单个长驻进程，可能同时服务多个页面/文档：以 `page`/`tab` 区分状态；不要假设只有一个页面。
- 对宿主请求（`winc/completion`/`winc/format`/`winc/save` 等）必须回 JSON-RPC 响应；对通知不要回响应。
- 收到 `winc/exit` 立即退出；stdin 关闭也应退出。
- 只读能力（`readFile` 等）与写能力（`writeFile`、`applyEdit`）分开申请权限；缺少权限的请求会被拒绝并记录。
- 事件字段与节点属性随 revision 增加，实现前先读 `winc/initialize` 的 `capabilities` 做兼容判断。
