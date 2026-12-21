# Everything CLI Skill

**English** · [简体中文](README.zh-CN.md)

A Windows [skill](skills/everything-cli/SKILL.md) for AI agents that search files by name, metadata or content.

## Key features

- **Only Everything and its official [CLI](https://www.voidtools.com/support/everything/command_line_interface/) are required.** The agent calls `es.exe` directly. No MCP server, Python or Node.js needed.
- **Fewer files to read.** The agent uses the Everything index to filter by folder, extension, size or date before searching file contents with `content:`.
- **Less context used.** The agent pages through large result sets and returns matching paths or line numbers without loading entire files into the conversation.

> [!TIP]
> [ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep) is optional for text searches. If you use Hermes Desktop, it should already be included.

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

```text
Use everything-cli to find JSON and INI files in my Documents folder that contain
8080 as a standalone number. Return only file paths and line numbers.
```

```text
Use everything-cli to find the 10 largest ZIP files in Downloads modified
in the last 7 days. List their paths, sizes and modification dates.
```
