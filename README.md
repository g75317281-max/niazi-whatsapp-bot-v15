# NIAZI WHATSAPP BOT V15 — ULTRA MAX AI EDITION

Single-file Node.js WhatsApp automation bot powered by **Baileys v7** with **1,361 unique registered commands across 18 categories**, a complete `.vv` / `.vv1`–`.vv100` custom command manager (create, edit, delete, aliases, admin-only, media, export/import), a multi-language advanced help system (English • Roman Urdu • اردو), YouTube music/video search, configurable OpenAI-compatible AI engine, group moderation, and a premium local HTTP Control Dashboard at **http://127.0.0.1:8787** with **no dashboard password or login screen**.

- **Project owner:** NIAZI G
- **Version:** 15.0 (Ultra Max AI)
- **Repository:** https://github.com/g75317281-max/niazi-whatsapp-bot-v15
- **Complete Command List:** [`COMMANDS.md`](COMMANDS.md) (all 1,361 commands with description, usage, permission & status) • [`commands.txt`](commands.txt) (plain command names, category-wise)

## Highlights

- **Single-File Architecture:** All JavaScript lives inside `bot.js` (no separate `.js` modules). JSON files store settings, database, custom commands, logs and backups.
- **WhatsApp Connection:** Phone number + pairing code (`--pair`), QR code login (terminal + dashboard), saved auth in `./session/`, auto-reconnect with backoff, live connection status + connected number.
- **1,361 Unique Registered Commands (18 Categories):** Core & System, Custom Commands, Music & Video, AI Assistant, Group Management, Text Formatting, Developer Tools, Unit Converters, Math & Calculators, Education & Info, Islamic & Urdu, Entertainment, Games, Productivity & Economy, Utilities, Search Commands, Download Information, System Commands.
- **Advanced Help System:** `.help` main menu, `.help <command>` full details (what it does, syntax, required/optional arguments, permissions, example, expected result, common errors, steps), `.help <category>` menus (`.help ai`, `.help music`, `.help admin`, `.help group`, `.help games`, `.help utilities`), in English / Roman Urdu / Urdu (`.help play ur` / `.help play roman`).
- **Custom Command Manager:** `.vv` and `.vv1`–`.vv100`, `.addcmd`, `.editcmd`, `.delcmd`, `.custom`, `.exportcmds`, `.importcmds`, plus dashboard Export/Import buttons and `/api/custom/export` / `/api/custom/import`.
- **Premium Local Dashboard (`127.0.0.1` only):** no password, no login screen, no hardcoded password. Sections: Overview, WhatsApp Connection, Pairing Code, QR Login, Live Status, Command Manager, 1300+ Command Catalog, AI Configuration, Music Manager, Video Manager, Group Settings, Custom Commands, Profile Picture, Message Statistics, Error Logs, Backup Manager, Bot Settings, System Info. Mobile-friendly glassmorphism UI (deep black + electric blue + neon cyan + purple gradients).
- **Termux Friendly:** Pure-JS dependencies; `ffmpeg`/`yt-dlp` are optional external tools.

## Android Termux Installation

```bash
pkg update && pkg upgrade -y
pkg install -y git nodejs-lts unzip

git clone https://github.com/g75317281-max/niazi-whatsapp-bot-v15.git
cd niazi-whatsapp-bot-v15
npm install --no-audit --no-fund
npm test
node bot.js
```

### Optional media tools (`.sticker`, `.toimg`, audio filters, authorized downloads)

```bash
pkg install -y ffmpeg python
pip install -U yt-dlp
```

## Starting the Bot

```bash
# Normal: dashboard + QR code connection
node bot.js

# Phone number + pairing code connection (prompts for number with country code)
node bot.js --pair

# Dashboard only (connect WhatsApp later from the UI)
node bot.js --dashboard-only

# Local dashboard opens at:
# http://127.0.0.1:8787   (bound to 127.0.0.1 only — no password/login screen)
```

Time to connect: open the dashboard or terminal, enter your WhatsApp number with country code (e.g. `923001234567`) in **Phone Number Pairing**, or scan the QR code in **QR Login**. The pairing code is shown clearly in both the terminal and the dashboard. Sessions are saved in `./session/` and restored automatically; the bot reconnects after disconnection.

## Advanced Help

```
.help                  → main menu with categories
.help play             → full details for one command
.help vv               → custom .vv / .vv1-.vv100 guide
.help ai               → AI category menu
.help music            → Music & Video category menu
.help admin            → Group Management category menu
.help group            → Group Management category menu
.help games            → Games category menu
.help utilities        → Utilities category menu
.help play ur           → explain in Urdu
.help play roman        → explain in Roman Urdu
```

## Custom Commands (.vv / .vv1–.vv100)

```
.addcmd vv1 Salam sab ko! Niazi bot yahan hai.
.editcmd vv1 New text
.delcmd vv1
.custom                      → custom command manager summary / table
.addcmd hello=hi Salam dost! → custom alias
.exportcmds backup1          → export JSON
.importcmds {"vv2":{"text":"Salam"}}
```

Custom commands can be text, media URL, or both, admin-only, with aliases — managed from chat or the dashboard **Custom Commands & VV** tab (Save / Export JSON / Import JSON / list / delete).

## Optional Live AI Configuration (never hardcode API keys)

```bash
export AI_API_KEY="your_api_key_here"
export AI_BASE_URL="https://api.openai.com/v1"
export AI_MODEL="gpt-4o-mini"
node bot.js
```

See `.env.example` for all supported variables. AI features reply in Roman Urdu, Urdu or English with context; if no API key is configured the bot clearly reports that setup is required instead of pretending to answer.

## Music & Video

`.play`, `.song`, `.music`, `.mp3`, `.audio`, `.video`, `.ytvideo`, `.mp4` search supported sources (YouTube search is built into `bot.js` using native `fetch` — no third-party HTML/scraping library dependency), show numbered results, let you pick a result, and send authorized media files. Downloads default to disabled (`media.authorizedDownload: false`) — enable only for content you own or have permission to download; otherwise official links and source information are returned. File size limits and unsupported sources are reported clearly.

## Group Management

`.welcome`, `.goodbye`, `.rules`, `.warn`, `.kick`, `.promote`, `.demote`, `.poll`, `.tagall`, `.antispam`/anti-link/flood protection, admin verification, group stats and configurable group settings. Actions require the sender to be a group admin and the bot to be a group admin where applicable — unauthorized group administration is refused.

## Backup & Restore

```bash
node bot.js --backup
# Restore (stop bot first):
cp -f backups/backup-<TIMESTAMP>/data/* data/
cp -f backups/backup-<TIMESTAMP>/session/* session/
node bot.js
```

Custom command exports: `.exportcmds` in chat or **⬇ Export JSON** in the dashboard (`/api/custom/export`); import with `.importcmds <json>` or **⬆ Import JSON** (`/api/custom/import`). `.backup` / `.restore` are also available as chat commands (owner).

## Testing

Run the built-in self-test:

```bash
npm test     # node bot.js --selftest
npm run check  # node --check bot.js
```

The self-test checks JavaScript syntax, registry size, all required commands, `.vv1`–`.vv100`, safe math parser, sample command execution, settings persistence, API key redaction, no dashboard password fields, image magic-byte validation, dashboard HTML + APIs without password, legacy auth endpoint removal, CSRF protection on state-changing APIs, loopback binding (`127.0.0.1`), and Baileys ESM loading.

### Verified in this workspace
- `node --check bot.js` — syntax OK.
- `node bot.js --selftest` — **all 39 checks PASS**, 1,361 unique commands.
- Dashboard serves at `http://127.0.0.1:8787` without any password/login; `/api/overview`, `/api/system`, `/api/commands`, `/api/custom` respond.
- Command execution preview (`.help`, `.help <command>` en/ur/roman, category help, `.vv1`), custom command export/import round-trip, and dashboard UI were exercised over HTTP / headless browser.

### Requires real credentials or environment (not testable offline)
- Actual WhatsApp connection, pairing code generation/verification, QR scan, sending/receiving real messages — requires a real WhatsApp account and Baileys connection.
- AI replies, translation, summarization — require a configured AI provider key (`AI_API_KEY` / `OPENAI_API_KEY`); without one the bot reports the missing setup instead of faking answers.
- YouTube media download — requires reachable source and allowed downloads (`yt-dlp` + `media.authorizedDownload: true`); otherwise official links are returned.
- `ffmpeg` features (advanced sticker/video conversion, audio filters) — require `ffmpeg` installed on the host.

## Security Notes

- Dashboard is bound to **127.0.0.1 only**, has no password/login screen and no default/hardcoded password. Do not expose port 8787 to the public internet.
- State-changing dashboard APIs require the `X-Requested-With: niazi-ui` CSRF header.
- Never commit or share `./session/`, `data/`, `backups/`, `.env`, or API keys — `.gitignore` already excludes them.
- Authentication sessions are never included in backups shared/exported from the repo or exposed via the dashboard.
- Uploaded images are validated by magic bytes; file sizes and media URLs are bounded.
- Safe rate limits, unauthorized admin-action rejection, graceful shutdown and logging are implemented.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Pairing code not shown | Run `node bot.js --pair`, enter full number with country code (e.g. `923001234567`); confirm it appears in terminal and Dashboard → WhatsApp Connection. |
| QR not scanning | Delete `./session/` and restart to generate a new QR code. |
| Port 8787 already in use | `DASHBOARD_PORT=8788 node bot.js` or set port in **Bot Settings** (dashboard stays on `127.0.0.1`). |
| `ffmpeg not found` | `pkg install -y ffmpeg` (Termux) — video/sticker advanced conversion is marked unavailable until installed. |
| AI says not configured | Export `AI_API_KEY` (and `AI_BASE_URL`, `AI_MODEL`) before starting, or fill **AI Configuration** in the dashboard. |
| Downloads refused | Enable `media.authorizedDownload` only for content you have rights to; otherwise use the official link provided. |
| Command not found | Type `.help` for the category menu, then `.help <command>`. |
| Session restored but not connected | Check dashboard **Live Status** / **Error Logs**; log out via WhatsApp Connection and re-pair. |

## License

MIT — see `LICENSE`. Project owner: NIAZI G.
