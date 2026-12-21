# Everything CLI Skill

**English** · [简体中文](README.zh-CN.md)

This [skill](skills/everything-cli/SKILL.md) lets Windows agents search files directly with the official [Everything CLI](https://www.voidtools.com/support/everything/command_line_interface/) (`es.exe`). **Everything and its CLI are the only dependencies.**

The agent uses the index to filter files by folder, extension or size before searching their contents. It reads fewer files and returns only the paths or line numbers you need.

## Installation

### Ask your agent to install it

Click the copy button in the top-right corner of the block, then paste the message into your agent’s chat and send it.

```text
Install the everything-cli skill for my active agent profile on Windows.
Use the skills/everything-cli folder from this repository:
https://github.com/pakingdom/everything-cli-skill

Reuse Everything and es.exe if available. Get any missing components
from voidtools and start Everything in my desktop session if needed.
Skip MCP and ripgrep installation. Refresh the skill list, verify that
the agent recognizes the skill, and run a read-only search for es.exe.
Tell me where you installed the skill and whether the search worked.
```

## Ask your agent

```text
Use everything-cli to find JSON and INI files in my Documents folder that contain
8080 as a standalone number. Return only file paths and line numbers.
```

```text
Use everything-cli to find the 10 largest ZIP files in Downloads modified
in the last 7 days. List their paths, sizes and modification dates.
```
