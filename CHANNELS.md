# Channel Configuration Guide

## Telegram

### Prerequisites

1. Open Telegram → find **@BotFather**
2. Send `/newbot` → follow prompts → save token (`123456789:AAxxxx...`)
3. Optional: `/setprivacy` → Disable (to receive all group messages)

### Config block

```json
"telegram": {
  "enabled": true,
  "botToken": "<TELEGRAM_BOT_TOKEN>",
  "dmPolicy": "open",
  "allowFrom": ["*"],
  "groups": {
    "*": { "requireMention": true }
  }
}
```

### Verification

Log should show: `[telegram] [default] starting provider (@<BOT_USERNAME>)`

Test sending via API:

```bash
curl -s -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{"chat_id": <USER_CHAT_ID>, "text": "OpenClaw test"}'
```

Find chat ID from gateway logs: look for `chat=<NUMBER>` after user sends first message.

---

## Slack (Socket Mode)

### Prerequisites

1. Go to https://api.slack.com/apps → **Create New App**
2. Enable **Socket Mode** → create App Token (`xapp-...`) with `connections:write` scope
3. Add **Bot Token Scopes**:
   `chat:write`, `channels:history`, `channels:read`, `groups:history`,
   `im:history`, `im:read`, `im:write`, `mpim:history`, `mpim:read`,
   `mpim:write`, `users:read`, `app_mentions:read`, `reactions:read`,
   `reactions:write`, `files:read`, `files:write`, `commands`
4. **Subscribe to Bot Events**:
   `app_mention`, `message.channels`, `message.groups`, `message.im`,
   `message.mpim`, `reaction_added`, `reaction_removed`
5. Enable **App Home → Messages Tab** for DM support
6. **Install to Workspace** → copy Bot Token (`xoxb-...`)

### Config block

```json
"slack": {
  "enabled": true,
  "mode": "socket",
  "appToken": "<SLACK_APP_TOKEN>",
  "botToken": "<SLACK_BOT_TOKEN>",
  "dmPolicy": "open",
  "allowFrom": ["*"]
}
```

Socket Mode requires both `appToken` (xapp-) AND `botToken` (xoxb-). HTTP mode uses `signingSecret` instead of `appToken`.

### Slack-specific options

| Setting | Default | Description |
|---------|---------|-------------|
| `replyToMode` | `off` | Threading: `off`, `first`, or `all` |
| `streaming` | `partial` | Live preview: `off`, `partial`, `block`, `progress` |
| `textChunkLimit` | `4000` | Max message size (characters) |
| `commands.native` | `false` | Enable slash commands (register in Slack settings too) |

### Verification

Log should show: `[slack] [default] connected`

---

## dmPolicy reference (both channels)

| Policy | allowFrom | Behavior |
|--------|-----------|----------|
| `"open"` | `["*"]` (required) | Anyone can DM |
| `"pairing"` | — | Users request access, approve via `openclaw pairing approve <channel> <CODE>` |
| `"allowlist"` | `["<user_id>"]` | Only listed users |
| `"disabled"` | — | No DMs |
