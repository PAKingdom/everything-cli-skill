# Everything CLI Skill

[English](README.md) · **简体中文**

让 AI Agent 在 Windows 上按文件名、属性或正文搜索文件的 [Skill](skills/everything-cli/SKILL.md)。

## 核心特色

- **只需 Everything 和[官方 CLI](https://www.voidtools.com/support/everything/command_line_interface/)**。Agent 直接调用 `es.exe`，无需额外安装 MCP 服务、Python 或 Node.js。
- **减少文件读取**。Agent 先用 Everything 索引按目录、扩展名、大小或日期筛选，再用原生 `content:` 搜索候选文件的正文。
- **节省上下文**。结果多时分页处理，按需返回匹配路径或行号，避免把整份文件塞进对话。

> [!TIP]
> 搜索正文时也可选用 [ripgrep（`rg`）](https://github.com/BurntSushi/ripgrep)。如果你使用 Hermes Desktop，通常已内置 `rg`，无需另行安装。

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

```text
用 everything-cli 查找我的文档目录中包含独立数字 8080 的 JSON 和 INI 文件。
只返回文件路径和行号。
```

```text
用 everything-cli 在下载目录里找出最近 7 天修改过的 ZIP 文件。
按大小降序列出前 10 个，显示路径、大小和修改时间。
```
