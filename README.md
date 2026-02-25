# nanobot

Personal AI assistant that connects to Telegram (and other chat channels) via a local gateway service.

## Setup

Installed via `uv tool install nanobot`. Config lives in `config.json` (not committed — contains API keys).

## Running

```bash
# Start/restart the gateway
launchctl kickstart -k gui/$(id -u)/com.nanobot.gateway

# Stop
launchctl kill SIGTERM gui/$(id -u)/com.nanobot.gateway

# Logs
tail -f logs/gateway.log
```

## Structure

| Path | Purpose |
|------|---------|
| `config.json` | API keys, channels, providers, tools |
| `workspace/SOUL.md` | Bot personality |
| `workspace/USER.md` | User profile & preferences |
| `workspace/AGENTS.md` | Agent behavior rules |
| `workspace/HEARTBEAT.md` | Recurring tasks (checked every 30 min) |
| `workspace/memory/` | Persistent memory & history |
| `cron/jobs.json` | Scheduled one-time reminders |
