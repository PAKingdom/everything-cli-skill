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

## 发给 Agent 的示例

```text
用 everything-cli 查找我的文档目录中包含独立数字 8080 的 JSON 和 INI 文件。
只返回文件路径和行号。
```

```text
用 everything-cli 在下载目录里找出最近 7 天修改过的 ZIP 文件。
按大小降序列出前 10 个，显示路径、大小和修改时间。
```
