# grok-session-watcher

Stream a live Grok session's conversation, tool calls, and artifacts from the terminal.

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

## What is this?

`grok-watch` is a single-file Python CLI that tails Grok sessions in real time. It reads `~/.grok/sessions/` and streams the conversation with colored output, tool call summaries, and optional artifact tracking.

**Use cases:**
- Watch what a Grok agent is doing in another terminal
- Demo an agent session with a readable live stream
- Build meta-agent workflows where one session observes another
- Debug agent behavior by reviewing conversation flow

## Quick start

```bash
# Clone
git clone https://github.com/Mr-Ashish/grok-session-watcher.git
cd grok-session-watcher

# Make executable and symlink
chmod +x grok-watch
ln -s "$(pwd)/grok-watch" /usr/local/bin/grok-watch

# Stream latest session for current workspace
grok-watch
```

No dependencies. Pure Python 3.10+ stdlib.

## Usage

```bash
# Auto-detect latest session, follow live
grok-watch

# List recent sessions
grok-watch --list

# Watch specific session (prefix match works)
grok-watch -s 019f2a3b

# Watch a different workspace
grok-watch -w /path/to/project

# Track artifact files too
grok-watch --artifacts reproductions/

# JSON output for piping
grok-watch --json | jq '.role'

# Snapshot mode (dump and exit)
grok-watch --no-follow
```

## Output

```
──────────────────────────────────────────────────────────
grok-watch — session 019f2a3b...
/Users/you/.grok/sessions/.../019f2a3b-...
──────────────────────────────────────────────────────────

[14:32:01] USER  reproduce issue #8591 on Plane
[14:32:03] AGENT I'll reproduce this bug. Let me first check... (1247 chars)
[14:32:05] AGENT [tool: run_terminal_command] python scripts/seed.py check
[14:32:08] AGENT [tool: read_file] plane/apps/web/app/...
[14:32:15] AGENT [tool: run_terminal_command] python scripts/drive.py ...
[ARTIFACT] reproductions/8591/screenshot_001.png (45,230 bytes)
```

## Grok Skill

This repo includes a `SKILL.md` for use as a Grok skill. Copy or symlink it:

```bash
cp SKILL.md ~/.grok/skills/grok-session-watcher/SKILL.md
```

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--session` | `-s` | Session UUID or prefix |
| `--workspace` | `-w` | Workspace path (default: cwd) |
| `--list` | `-l` | List recent sessions |
| `--no-follow` | | Dump current state and exit |
| `--artifacts` | `-a` | Watch directories for new files |
| `--json` | | JSON output for piping |
| `--no-color` | | Disable ANSI colors |

## How it works

1. Discovers sessions from `~/.grok/sessions/<encoded-workspace>/<uuid>/`
2. Reads `chat_history.jsonl` line by line
3. Parses message roles, content blocks, and tool calls
4. Filters system noise (prompts, skills lists, reminders)
5. In follow mode, polls every 2s for new lines
6. Detects session completion when idle for 60s

## License

MIT
