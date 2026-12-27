# NIAZI WHATSAPP BOT V15 — ULTRA MAX AI EDITION

Single-file Node.js WhatsApp automation bot powered by **Baileys v7** with **1,155 unique registered commands**, customizable `.vv1`–`.vv100` quick commands, YouTube music/video search, configurable OpenAI-compatible AI engine, group moderation, and an authenticated local HTTP Control Dashboard (`http://127.0.0.1:8787`).

## Highlights
- **Single-File Architecture:** Complete JavaScript source lives inside `bot.js` (zero separate `.js` modules).
- **Login & Session System:** WhatsApp Pairing Code (`--pair`), QR code login (terminal + dashboard), multi-file `./session/`, auto-reconnect with backoff, clean shutdown.
- **1,155 Unique Registered Commands (14 Categories):** Core & System, Custom Commands (`.vv`, `.vv1`–`.vv100`), Music & Video, AI Assistant, Group Management, Text Formatting, Developer Tools, Unit Converters, Math & Calculators, Education & Info, Islamic & Urdu, Entertainment, Games, Productivity & Economy.
- **Authenticated Local Dashboard:** `http://127.0.0.1:8787` (`scrypt` salted password hashing, `HttpOnly` cookie, CSRF header check, rate limiting, DP magic-byte validation).
- **Termux Friendly:** Pure-JS dependencies only (no native `sharp` / `better-sqlite3` build failures on Android ARM64).

## Android Termux Quick Start (Zero-Error)

```bash
pkg update && pkg upgrade -y
pkg install -y git nodejs-lts unzip

git clone https://github.com/g75317281-max/niazi-whatsapp-bot-v15.git
cd niazi-whatsapp-bot-v15
npm install --no-audit --no-fund
npm test
DASHBOARD_PASSWORD="YourStrongPassword" node bot.js
```

### Optional Media Tools (for `.sticker`, `.toimg`, audio filters, authorized downloads)
```bash
pkg install -y ffmpeg python
pip install yt-dlp
```

### Login Modes
```bash
# QR code login + dashboard
DASHBOARD_PASSWORD="YourStrongPassword" node bot.js

# Pairing code login + dashboard
DASHBOARD_PASSWORD="YourStrongPassword" node bot.js --pair

# Dashboard only (connect WhatsApp later from UI)
DASHBOARD_PASSWORD="YourStrongPassword" node bot.js --dashboard-only
```

### Optional Live AI Configuration (never hardcode API keys)
```bash
export AI_API_KEY="your_api_key_here"
export AI_BASE_URL="https://api.openai.com/v1"
export AI_MODEL="gpt-4o-mini"
DASHBOARD_PASSWORD="YourStrongPassword" node bot.js
```

### Backup & Restore
```bash
node bot.js --backup
# Restore (stop bot first):
cp -f backups/backup-<TIMESTAMP>/data/* data/
cp -f backups/backup-<TIMESTAMP>/session/* session/
node bot.js
```

## Security Notes
- Never commit or share `./session/`, `data/settings.json`, or API keys.
- Direct YouTube downloads default to disabled (`media.authorizedDownload: false`) — enable only for content you own or have permission to download.
