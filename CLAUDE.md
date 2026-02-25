# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

This is the workspace and configuration directory for **nanobot**, a personal AI assistant gateway. Nanobot routes messages from chat channels (Telegram, Discord, Slack, etc.) to LLM providers and manages tools, memory, and scheduled tasks. The bot persona is "Andy" — see `workspace/SOUL.md`.

## Architecture

- **config.json** — Main configuration (gitignored, contains API keys). Defines: LLM providers, channel settings, gateway options, tool configs, MCP servers.
- **workspace/** — The agent's working directory. Contains personality (`SOUL.md`), user profile (`USER.md`), agent behavior rules (`AGENTS.md`), tool docs (`TOOLS.md`), heartbeat tasks (`HEARTBEAT.md`), session logs, and memory files.
- **workspace/memory/** — Persistent memory (`MEMORY.md` for facts, `HISTORY.md` for event log). Both gitignored since they're runtime data.
- **workspace/sessions/** — Conversation history per channel/user (gitignored).
- **cron/jobs.json** — Scheduled one-time reminders (gitignored).
- **logs/** — Gateway runtime logs (gitignored).

## Gateway Service

Nanobot runs as a macOS launchd user agent:

```bash
# Start/restart
launchctl kickstart -k gui/$(id -u)/com.nanobot.gateway

# Stop
launchctl kill SIGTERM gui/$(id -u)/com.nanobot.gateway

# Check status
launchctl print gui/$(id -u)/com.nanobot.gateway
```

- Plist: `~/Library/LaunchAgents/com.nanobot.gateway.plist`
- Binary: `~/.local/bin/nanobot` (installed via uv tools)
- Default port: 18790
- Default model: `anthropic/claude-opus-4-5`
- MCP server changes require a gateway restart to take effect.

## Key Conventions

- **config.json is never committed** — it contains API keys and tokens. It's in `.gitignore`.
- **Heartbeat tasks** go in `workspace/HEARTBEAT.md` for recurring/periodic work (checked every 30 min). One-time reminders use `nanobot cron add`.
- **MCP servers** are configured under `tools.mcpServers` in config.json. Currently active: TickTick (task management).
- Workspace files use Markdown. The agent reads `SOUL.md`, `USER.md`, `AGENTS.md`, and `TOOLS.md` as its system context.
