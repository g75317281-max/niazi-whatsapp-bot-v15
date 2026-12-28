# NIAZI WHATSAPP BOT V15 — ULTRA MAX REBORN

Single-file Node.js WhatsApp automation bot powered by **Baileys v7**, with phone-number pairing codes, session persistence, reconnect support, command catalog, AI configuration, group moderation, and a password-free dashboard bound to `127.0.0.1:8787`.

## Highlights
- **Phone number pairing only:** The first startup asks for a full international number and requests a real code from Baileys. Existing registered sessions reconnect automatically. No QR login or QR generation is included.
- **Local dashboard:** `http://127.0.0.1:8787` opens without a password. The HTTP server always binds to `127.0.0.1`; do not forward or proxy this port to untrusted networks.
- **Diagnostics:** `.diagnose`, `.fixcheck`, `.repaircheck`, `.health`, `.errors`, `.logs`, `.dependencies`, and `.systeminfo`.
- **Single-file JavaScript:** All bot code remains in `bot.js`; persistent settings/data are JSON.
- **Termux:** Node.js 20+ and npm dependencies; optional `ffmpeg` and `yt-dlp` features require separate installation.

## Android Termux Quick Start (Zero-Error)

```bash
pkg update && pkg upgrade -y
pkg install -y git nodejs-lts

git clone https://github.com/g75317281-max/niazi-whatsapp-bot-v15.git
cd niazi-whatsapp-bot-v15
npm install --no-audit --no-fund
npm test
node bot.js
```

On first run, enter the WhatsApp number with country code using digits only (example `923001234567`). In WhatsApp, open **Linked devices → Link with phone number** and enter the pairing code shown in the terminal. The saved `session/` is restored on later starts; protect it like a password.

To explicitly start pairing again, run `npm run pair`. To run only the local dashboard, use `npm run dashboard`; enter a number in its Pairing Code section to connect WhatsApp.

### Optional Media Tools
```bash
pkg install -y ffmpeg python
pip install yt-dlp
```

### Optional Live AI Configuration (never hardcode API keys)
```bash
export AI_API_KEY="your_api_key_here"
export AI_BASE_URL="https://api.openai.com/v1"
export AI_MODEL="gpt-4o-mini"
node bot.js
```

### Backup & Restore
```bash
node bot.js --backup
```
Backups are stored under `backups/`. Stop the bot before restoring files. Restore session files only on the same account/device you intend to link; never share them or commit them.

## Security Notes
- Never commit or share `./session/`, `data/settings.json`, or API keys.
- The dashboard deliberately has no password and is safe only while it remains loopback-bound. Do not expose port `8787`.
- Direct YouTube downloads default to disabled (`media.authorizedDownload: false`) — enable only for content you own or have permission to download.

## Checks
```bash
npm run check
npm test
```

Real WhatsApp pairing needs an internet connection and an active WhatsApp account. Live AI responses require an external provider API key. Media transformations may require `ffmpeg`; authorized downloads may require `yt-dlp`.
