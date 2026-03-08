---
name: deploying-openclaw
description: Deploys OpenClaw AI agent on a remote Linux server with Anthropic Claude and messaging channel integration. Use when deploying OpenClaw, setting up a Telegram or Slack AI bot, configuring a remote AI agent, or connecting Claude to a messaging platform.
argument-hint: <server-ip>
allowed-tools: Bash, Read, Write, Edit, AskUserQuestion, TodoWrite, WebFetch, WebSearch
---

# Deploying OpenClaw on Remote Linux Server

**Server IP**: `$ARGUMENTS` (if not provided, ask user)

## Pre-flight

Collect via AskUserQuestion:

1. **SSH access** — username (default `root`), auth method (key/password)
2. **Anthropic token** — setup-token (`sk-ant-oat01-...`) or API key (`sk-ant-api03-...`)
3. **Channel** — Telegram, Slack, or both
4. **Channel credentials**:
   - Telegram: Bot Token from @BotFather (`123456789:AAxxxx...`)
   - Slack: Bot Token (`xoxb-...`) + App Token (`xapp-...`)
5. **Model** — default `claude-sonnet-4-6` (alternatives: `claude-opus-4-6`, `claude-haiku-4-5-20251001`)

## Deployment checklist

Copy and track progress:

```
- [ ] Step 1: Connect and verify server
- [ ] Step 2: Install OpenClaw
- [ ] Step 3: Configure gateway, model, and auth
- [ ] Step 4: Configure channel (Telegram/Slack/both)
- [ ] Step 5: Harden and start daemon
- [ ] Step 6: Verify end-to-end
```

## Step 1: Connect and verify server

```bash
ssh -o StrictHostKeyChecking=no -o ConnectTimeout=10 root@<IP> \
  "uname -a && cat /etc/os-release && node --version 2>/dev/null || echo 'Node not installed' && free -h && df -h /"
```

Requirements: Ubuntu/Debian, >1GB free RAM, >2GB free disk.

## Step 2: Install OpenClaw

```bash
ssh root@<IP> "curl -fsSL https://openclaw.ai/install.sh | bash -s -- --no-onboard"
```

`--no-onboard` skips the interactive wizard (no TTY via SSH). If it fails on `/dev/tty`, the binary is still installed. Verify with `openclaw --version`.

## Step 3: Configure gateway, model, and auth

Run sequentially:

```bash
openclaw config set gateway.mode local
openclaw models set anthropic/<MODEL_ID>
```

Then write `~/.openclaw/openclaw.json` with the full config. See [REFERENCE.md](REFERENCE.md) for the complete template.

**Critical config rules:**
- `models.providers.anthropic` requires `baseUrl`, `apiKey`, AND `models` together — partial writes fail validation
- `models` array entries need both `"id"` and `"name"` fields
- Both `sk-ant-oat01-...` (setup-token) and `sk-ant-api03-...` (API key) work in `apiKey`

Verify: `openclaw models status` — must show `anthropic effective=models.json:sk-ant-...`

## Step 4: Configure channel

Add to `channels` section of `openclaw.json`. See [CHANNELS.md](CHANNELS.md) for detailed setup.

**Choosing channel:**
- **Telegram?** → See [CHANNELS.md § Telegram](CHANNELS.md)
- **Slack?** → See [CHANNELS.md § Slack](CHANNELS.md)
- **Both?** → Combine both channel blocks under `"channels"`

**Key rule for both channels:** `dmPolicy: "open"` requires `"allowFrom": ["*"]` or validation fails.

## Step 5: Harden and start daemon

```bash
chmod 700 ~/.openclaw
mkdir -p ~/.openclaw/agents/main/sessions
loginctl enable-linger root
openclaw gateway install
```

Then start:

```bash
export XDG_RUNTIME_DIR=/run/user/0
systemctl --user daemon-reload
systemctl --user start openclaw-gateway
systemctl --user enable openclaw-gateway
```

`loginctl enable-linger root` is **critical** — without it, systemd kills all user services when SSH disconnects.

## Step 6: Verify end-to-end

```bash
export XDG_RUNTIME_DIR=/run/user/0
journalctl --user -u openclaw-gateway --no-pager -n 20
```

**Success indicators:**
- `[gateway] agent model: anthropic/<MODEL_ID>`
- `[telegram] starting provider (@<BOT>)` or `[slack] connected`
- `[gateway] listening on ws://127.0.0.1:18789`

**Failure → fix → verify loop:**

| Error | Cause | Fix |
|-------|-------|-----|
| `HTTP 404 model` | Wrong model ID | `openclaw models set anthropic/claude-sonnet-4-6` |
| `overloaded` | Model capacity | Switch to `claude-sonnet-4-6` (most stable) |
| `ETELEGRAM 401` | Bad Telegram token | Re-check with @BotFather |
| `slack: invalid_auth` | Bad Slack token | Verify bot/app tokens |
| `OAuth refresh failed` | Token expired | Re-run `claude setup-token` |

After fixing, restart and verify again: `systemctl --user restart openclaw-gateway`

## Post-deployment

Print summary table, then confirm with user by sending a test message via channel API.

### Management commands

```bash
systemctl --user status openclaw-gateway   # status
journalctl --user -u openclaw-gateway -f   # live logs
systemctl --user restart openclaw-gateway  # restart
openclaw models set anthropic/<MODEL_ID>   # switch model
openclaw channels status --probe           # check channels
openclaw doctor                            # diagnostics
```
