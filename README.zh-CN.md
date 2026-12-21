# Everything CLI Skill

[English](README.md) · **简体中文**

让 Windows 上的 AI Agent 直接调用 voidtools 官方 [Everything CLI](https://www.voidtools.com/support/everything/command_line_interface/)（`es.exe`） 查找文件、文件夹和正文。你在 Everything 搜索框里熟悉的 `content:8080`，Agent 也能用。

## 为什么选这个 Skill

- **原生搜索正文**。先用 Everything 索引按目录、扩展名或大小缩小范围，再用 `content:` 查正文。即使没装 ripgrep，也能找出哪些配置文件包含某个端口号。
- **ripgrep 可选**。已安装 `rg` 时，Agent 可以用它在已知目录或候选文本文件中定位行号。你也可以明确指定全程用 Everything 搜索。
- **区分相似数字**。`content:8080` 也会匹配 `180800`。需要精确结果时，Agent 可用 PowerShell 复核纯文本文件，只返回路径和行号。
- **方便多个 Agent 共用**。整个技能只有一份 [SKILL.md](skills/everything-cli/SKILL.md)，提供 PowerShell 和 Git Bash 示例。复制或链接即可，无需 Python、Node.js、MCP 服务或 HTTP 端口。

已在 Windows 上用 Everything 1.4.1.1028 和 ES 1.1.1.40 验证原生正文搜索、`rg` 复核和分页。此社区技能与 voidtools 无隶属关系，仓库不包含可执行文件。

## 安装

### 让 Agent 帮你安装

点击下方代码块右上角的复制按钮，将整段内容粘贴到 Agent 对话框并发送。

```text
请在我的 Windows 电脑上，为当前 Agent 配置安装 everything-cli 技能。
从以下仓库获取 skills/everything-cli 目录：
https://github.com/pakingdom/everything-cli-skill

优先复用已有的 Everything 和 es.exe，缺少的组件从 voidtools 官方获取并安装。
如有需要，在当前桌面会话中启动 Everything。无需安装 MCP 或 ripgrep。
刷新技能列表，确认 Agent 能识别该技能，再用它只读搜索 es.exe。
告诉我技能的安装路径和搜索是否成功。
```

### 手动安装

1. 从 [voidtools](https://www.voidtools.com/downloads/) 获取 Everything 和 [ES 命令行客户端](https://github.com/voidtools/ES/releases)。在当前 Windows 用户会话中运行 Everything。将 `es.exe` 放在可信的 PATH 目录，或告诉 Agent 完整路径。
2. 将 `skills/everything-cli` 整个目录复制或链接到 Agent 的技能目录。Hermes 使用当前配置的 `$HERMES_HOME/skills`。也可通过 CC Switch 的 Skills 面板管理这个目录。
3. 刷新技能列表，在支持本机终端的会话中调用 `everything-cli`。

## 试一试

> 在我的文档目录中找出正文包含 8080 的 JSON 和 INI 文件，只列路径。区分独立数字与更长数字中的片段。

如果 `es.exe` 已在 `PATH` 中，可在 PowerShell 中先查看候选文件，再搜索正文。每条命令最多显示 20 条结果。

```powershell
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini'
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini' 'content:8080'
```

`content:8080` 是子串查询。技能中另有独立数字复核、分页和 Git Bash 示例。Everything 1.4 会读取候选文件，范围越大耗时越长。未索引、无权限和缺少文档筛选器都可能导致遗漏。搜索在本机执行，返回给 Agent 的路径或片段可能进入模型上下文。
