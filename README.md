# Everything CLI Skill

用 voidtools 官方 `es.exe` 让 Windows 上的 AI Agent 查找文件、文件夹和正文。只需一个 [SKILL.md](skills/everything-cli/SKILL.md)，无需 MCP 服务、HTTP 端口或额外运行时。此社区技能与 voidtools 无隶属关系。

## 安装

1. 从 [voidtools](https://www.voidtools.com/downloads/) 获取 Everything 和 [ES 命令行客户端](https://github.com/voidtools/ES/releases)。在当前 Windows 用户会话中运行 Everything。将 `es.exe` 放在可信的 PATH 目录，或告诉 Agent 完整路径。
2. 将 `skills/everything-cli` 整个目录复制或链接到 Agent 的技能目录。Hermes 使用当前配置的 `$HERMES_HOME/skills`。也可通过 CC Switch 的 Skills 面板管理这个目录。
3. 刷新技能列表，在支持本机终端的会话中调用 `everything-cli`。

## 试一试

> 在我的文档目录中找出正文包含 8080 的 JSON 和 INI 文件，只列路径。区分独立数字与更长数字中的片段。

PowerShell 下可以直接检查候选范围，再搜索正文。

```powershell
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini'
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini' 'content:8080'
```

`content:8080` 是子串查询。技能中另有独立数字复核、分页和 Git Bash 示例。Everything 1.4 会读取候选文件，范围越大耗时越长。未索引、无权限和缺少文档筛选器都可能导致遗漏。搜索在本机执行，返回给 Agent 的路径或片段可能进入模型上下文。

## English

A Markdown-only Agent Skill for Windows. It uses the official [Everything CLI](https://www.voidtools.com/support/everything/command_line_interface/) for indexed discovery and scoped content searches. Install the desktop app and ES, start Everything in the same user session, then copy or link `skills/everything-cli` into your agent’s skills directory. The agent needs local shell access. See the skill for PowerShell and Git Bash examples, numeric matching and pagination.

Tested with Everything 1.4.1.1028 and ES 1.1.1.40 on Windows. This independent project distributes no binaries.
