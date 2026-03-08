# openclaw_deployer

A Claude Code skill for deploying [OpenClaw](https://openclaw.ai) AI agent on remote Linux servers with Anthropic Claude and messaging channel integration (Telegram / Slack).

## Installation

Copy the skill files to your Claude Code skills directory:

```bash
# macOS / Linux
cp SKILL.md REFERENCE.md CHANNELS.md ~/.claude/skills/deploy-openclaw/

# Windows
copy SKILL.md REFERENCE.md CHANNELS.md %USERPROFILE%\.claude\skills\deploy-openclaw\
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core deployment workflow (6-step checklist) |
| `REFERENCE.md` | Full `openclaw.json` config template + known gotchas |
| `CHANNELS.md` | Telegram & Slack channel setup details |

## Usage

In Claude Code, trigger the skill with prompts like:

- "Deploy OpenClaw on 1.2.3.4"
- "Set up a Telegram AI bot on my server"
- "Configure OpenClaw with Slack on my VPS"

## What it does

1. Connects to your Linux server via SSH
2. Installs OpenClaw
3. Configures Anthropic Claude as the LLM backend (supports setup-token and API key)
4. Sets up Telegram and/or Slack integration
5. Creates a systemd service with persistence across SSH disconnects
6. Verifies end-to-end connectivity
