# Everything CLI Skill

**English** · [简体中文](README.zh-CN.md)

Give your AI agent access to Windows file, folder and content searches through the official [Everything CLI](https://www.voidtools.com/support/everything/command_line_interface/) (`es.exe`). The same `content:8080` query you use in the Everything search box works here too.

## Why use this skill?

- **Search file contents with Everything.** Narrow the list by folder, extension or size using the index, then use `content:` to find configuration files that mention a port number.
- **Use ripgrep when it helps.** If `rg` is available, your agent can use it to locate matching lines in plain text. You can also ask the agent to use Everything alone.
- **Match standalone numbers.** `content:8080` also finds `180800`. The skill shows how to check digit boundaries in PowerShell and return only file paths and line numbers.
- **Share one file across agents.** [SKILL.md](skills/everything-cli/SKILL.md) includes PowerShell and Git Bash examples. It requires no Python, Node.js, MCP server or HTTP port.

Native content search, ripgrep verification and pagination were tested on Windows with Everything 1.4.1.1028 and ES 1.1.1.40. This independent community project is unaffiliated with voidtools and distributes no binaries.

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

### Manual installation

1. Download [Everything](https://www.voidtools.com/downloads/) and the [ES command-line client](https://github.com/voidtools/ES/releases). Run Everything in your current Windows session. Place `es.exe` in a trusted directory on `PATH` or give your agent its full path.
2. Copy or link the entire `skills/everything-cli` directory into your agent’s skills directory. For Hermes, use the active profile’s `$HERMES_HOME/skills`. You can also manage the directory in the CC Switch Skills panel.
3. Refresh the skill list and invoke `everything-cli` in a session with local shell access.

## Try it

> Find JSON and INI files in my Documents folder that contain 8080 as a standalone number. Return only the paths. Exclude matches inside longer numbers.

With `es.exe` on `PATH`, run these PowerShell commands to preview candidate files and then search their contents. Each command displays up to 20 results.

```powershell
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini'
es.exe -path "$env:USERPROFILE\Documents" -n 20 'ext:json;ini' 'content:8080'
```

`content:8080` matches substrings. See the skill for the standalone number check, pagination and Git Bash examples. Everything 1.4 reads candidate files on demand, so broad searches can take time. Unindexed locations, limited permissions or missing document filters can cause missed matches. Searches run locally, but paths and excerpts returned to your agent may enter the model’s context.
