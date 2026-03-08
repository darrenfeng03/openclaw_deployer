# OpenClaw Configuration Reference

## Full openclaw.json template

Replace all `<PLACEHOLDERS>` with actual values. Remove channel blocks you don't need.

```json
{
  "meta": {
    "lastTouchedVersion": "<VERSION>",
    "lastTouchedAt": "<ISO_TIMESTAMP>"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/<MODEL_ID>"
      },
      "models": {
        "anthropic/<MODEL_ID>": {}
      }
    }
  },
  "models": {
    "providers": {
      "anthropic": {
        "baseUrl": "https://api.anthropic.com",
        "apiKey": "<ANTHROPIC_TOKEN>",
        "models": [
          {"id": "<MODEL_ID>", "name": "<MODEL_ID>"}
        ]
      }
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "botToken": "<TELEGRAM_BOT_TOKEN>",
      "dmPolicy": "open",
      "allowFrom": ["*"],
      "groups": {
        "*": { "requireMention": true }
      }
    },
    "slack": {
      "enabled": true,
      "mode": "socket",
      "appToken": "<SLACK_APP_TOKEN>",
      "botToken": "<SLACK_BOT_TOKEN>",
      "dmPolicy": "open",
      "allowFrom": ["*"]
    }
  },
  "commands": {
    "native": "auto",
    "nativeSkills": "auto",
    "restart": true,
    "ownerDisplay": "raw"
  },
  "gateway": {
    "mode": "local"
  }
}
```

## Model IDs

| Model | ID | Notes |
|-------|----|-------|
| Sonnet 4.6 | `claude-sonnet-4-6` | Best stability. Recommended default. |
| Opus 4.6 | `claude-opus-4-6` | Most capable. May hit 529 overload with setup-tokens at peak hours. |
| Haiku 4.5 | `claude-haiku-4-5-20251001` | Fastest, most economical. |

Use short IDs only — date-suffixed variants (e.g., `claude-sonnet-4-5-20250514`) may return 404.

## Known gotchas

1. **No TTY via SSH** — `openclaw onboard` fails. Always use `--no-onboard` or configure manually.
2. **Atomic config validation** — `models.providers.anthropic` requires `baseUrl` + `apiKey` + `models` all together. Individual `openclaw config set` calls fail.
3. **Models array format** — entries need both `"id"` and `"name"`, not plain strings.
4. **dmPolicy "open" requires allowFrom** — must include `"allowFrom": ["*"]` or validation rejects.
5. **systemd XDG_RUNTIME_DIR** — `export XDG_RUNTIME_DIR=/run/user/0` needed when running systemctl as root via SSH.
6. **SSH logout kills services** — `loginctl enable-linger root` is mandatory. Without it, systemd sends SIGTERM to all user services when the last SSH session ends.
7. **Opus overload** — `claude-opus-4-6` frequently returns 529 with setup-tokens during peak. Use `claude-sonnet-4-6` for reliability.
8. **Old sessions block new messages** — if bot doesn't respond, clear `~/.openclaw/agents/main/sessions/` and restart gateway.
