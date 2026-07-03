# grok-session-watcher

Stream a live Grok session's conversation, tool calls, and artifacts from the terminal.

## What it does

`grok-watch` is a standalone Python CLI that tails `~/.grok/sessions/` in real time. It auto-discovers the latest session for your workspace, parses `chat_history.jsonl`, filters system noise, colorizes roles, summarizes tool calls, and optionally watches directories for new file artifacts.

Use it to observe what another Grok session is doing — useful for demos, debugging agent behavior, or building meta-agent workflows where one session introspects another.

## Installation

```bash
# Clone and symlink
git clone https://github.com/Mr-Ashish/grok-session-watcher.git
ln -s "$(pwd)/grok-session-watcher/grok-watch" /usr/local/bin/grok-watch

# Or just copy
cp grok-session-watcher/grok-watch /usr/local/bin/grok-watch
```

No dependencies — pure Python 3.10+ stdlib.

## Usage

```bash
# Auto-detect latest session for current workspace, stream live
grok-watch

# List recent sessions
grok-watch --list

# Watch a specific session by UUID (prefix match supported)
grok-watch --session 019f2a3b

# Watch a different workspace
grok-watch --workspace /path/to/project

# Also watch for new artifact files
grok-watch --artifacts reproductions/

# JSON output for piping to other tools
grok-watch --json | jq '.role'

# Dump current state and exit (no follow)
grok-watch --no-follow
```

## How the agent should use this skill

When asked to observe, introspect, or stream another Grok session:

1. Run `grok-watch --list --workspace <path>` to find the session UUID
2. Run `grok-watch --session <uuid> --workspace <path>` to stream it
3. For artifact tracking, add `--artifacts <dir>`
4. For programmatic consumption, use `--json` and parse with `jq` or Python

## What it parses

| Message type | Display |
|---|---|
| User messages | `USER` (green) |
| Agent responses | `AGENT` (blue) — truncated to 500 chars |
| Tool calls | `[tool: name] summary` — commands, file paths, todo items |
| Tool results | `[result] first 150 chars` |
| System messages | Filtered out (noise: skills list, system prompts, etc.) |
| Artifacts | `[ARTIFACT] path (size)` — when `--artifacts` is used |

## Flags

| Flag | Description |
|---|---|
| `--session, -s` | Session UUID (or prefix) |
| `--workspace, -w` | Workspace path (default: cwd) |
| `--list, -l` | List recent sessions |
| `--no-follow` | Dump and exit instead of tailing |
| `--artifacts, -a` | Watch dirs for new files |
| `--json` | Raw JSON output |
| `--no-color` | Disable ANSI colors |
