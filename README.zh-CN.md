# Everything CLI Skill

[English](README.md) · **简体中文**

这个 [Skill](skills/everything-cli/SKILL.md) 让 Windows 上的 Agent 直接调用官方 [Everything CLI](https://www.voidtools.com/support/everything/command_line_interface/)（`es.exe`）搜索文件。**有 Everything 和官方 CLI 就能用，无需安装其他软件。**

Agent 先用索引按目录、扩展名或大小筛选文件，再查正文，减少不必要的文件读取，只返回所需的路径或行号。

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
