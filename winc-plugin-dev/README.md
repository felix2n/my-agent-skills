# Winc Plugin Development

面向 AI Agent 的 Winc 插件开发技能：清单（plugin.json）、声明式贡献点、代码插件 JSON-RPC 协议、`winc plugin` CLI、本地调试与 Registry 发布。

## 目录

```text
winc-plugin-dev/
├── SKILL.md
└── references/
    ├── manifest.md          # plugin.json 顶层字段、权限、requires、platforms、main 概览
    ├── declarative.md       # contributes 全部贡献点、when 条件、变量
    ├── code-plugins.md      # main、Content-Length 帧、事件/请求/宿主请求、页面节点
    └── authoring-cli.md     # new/check/pack/import-vscode、开发插件、打包与发布
```

## 依据

- 清单 Schema：`https://winc.si/schema/plugin.schema.json`（仓库 `crates/winc-config/plugin.schema.json`）
- 用户手册 18 章：`https://winc.si/manual/plugins/`
- 官方插件示例：`https://github.com/DEEIX-AI/winc-plugins`
- Registry 插件规范：`https://github.com/DEEIX-AI/winc-registry/blob/main/docs/plugins/README.zh-CN.md`
