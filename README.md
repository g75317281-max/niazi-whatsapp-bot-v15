# NIAZI WHATSAPP BOT V20 — ULTRA MAX REBORN

Single-file Node.js WhatsApp automation bot powered by **Baileys v7**, with phone-number pairing codes, session persistence, reconnect support, command catalog, AI configuration, group moderation, and a password-free dashboard bound to `127.0.0.1:8787`.

## Highlights
- **Phone number pairing only:** The first startup asks for a full international number and requests a real code from Baileys. Existing registered sessions reconnect automatically. No QR login or QR generation is included.
- **Local dashboard:** `http://127.0.0.1:8787` opens without a password. The HTTP server always binds to `127.0.0.1`; do not forward or proxy this port to untrusted networks.
- **NIAZI NEBULA theme:** Midnight navy dashboard panels, cyan/blue/purple accents, responsive layouts, reduced-motion support, live status highlights, and matching NEBULA-branded group welcome/goodbye cards. Built-in welcome templates upgrade automatically; custom templates remain unchanged.
- **Clean WhatsApp replies:** Commands use a compact NIAZI-branded message frame, with readable labels instead of oversized repeated borders.
- **Group tools:** Use `.grouphelp` for paginated group-command descriptions. Admin tools require the sender to be a group admin and the bot to have the required WhatsApp admin role.
- **Fast media flow:** `.music <query>` / `.video <query>` searches; repeated searches reuse a short-lived in-memory cache and WhatsApp shows a composing indicator while it works. Owner controls Fast / Balanced / Data Saver using `.mediaspeed <profile>` or dashboard Settings. Downloads request up to four concurrent fragments in Fast mode where supported. `.music <query> --i-own-it` or `.video <query> --i-own-it` sends the first result in one command only when authorized downloads are enabled and the content is yours or licensed. `.pick <number> ... --i-own-it` is optional if selecting another result. Speed still depends on the network and source.
- **Group tools:** `.groupstats` shows group/admin counts and moderation status; `.mywarns` checks your warning count. All members can use help/search/ordinary commands even when private mode is enabled; moderation remains admin-only. Link deletion removes each detected non-admin link when the bot is a group admin, while warning replies are throttled to avoid spam. All-member mentions are admin-only, capped, and rate-limited. `.deletionnotice on` posts a visible deletion notice without saving or restoring deleted message contents.
- **Fast audio sends:** `.music <song> --i-own-it` or `.download audio <song> --i-own-it` finds and sends your authorized audio in one command. Normal `.music <song>` remains search-only and shows source links. M4A is used for quick music delivery when available, avoiding slow MP3 conversion; use `.mp3` only when you need MP3 and have ffmpeg installed.
- **Bigger video files:** V20 raises the default video cap to 100 MB (owner can set 20–200 MB with `.videolimit`). Files over 64 MB are sent as documents so they can be downloaded; WhatsApp/device/network limits still apply.
- **Safe scans and image info:** `.scanbot` checks the bot itself; `.scangroup` checks current-group configuration and bot permissions only. Reply to a normal image with `.imginfo` for format/dimensions/file size; it hides EXIF/GPS values and never opens view-once media.
- **NIAZI NEBULA welcome:** New joiners get a compact welcome with `.help`, `.rules`, and the project GitHub link. `.jerry` or an exact `Jerry` message shows a short public bot-owner intro and project link. Personal age, ethnicity, and private details are not broadcast.
- **Diagnostics:** `.diagnose`, `.fixcheck`, `.repaircheck`, `.health`, `.errors`, `.logs`, `.dependencies`, and `.systeminfo`.
- **Single-file JavaScript:** All bot code remains in `bot.js`; persistent settings/data are JSON.
- **Termux:** Node.js 20+ and npm dependencies; optional `ffmpeg` and `yt-dlp` features require separate installation.

## Android Termux Quick Start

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

For group command help, any member can send `.help` or `.grouphelp`; `.grouphelp 2` opens the next page. Useful commands include `.group`, `.groupstats`, `.mywarns`, `.rules`, `.poll Question | Option 1 | Option 2`, and `.tagall <message>` (admin-only, max 20 mentions, 10-minute cooldown). Group chat commands remain usable when the bot is in private mode. Group admins can use `.welcome on` / `.welcome off`, `.setwelcome <message>`, `.welcometest`, `.goodbye on` / `.goodbye off`, and `.setgoodbye <message>`; templates support `{user}`, `{group}`, and `{count}`. Run `.welcome` with no arguments to see its current state, or `.group` to review all group settings. `.welcometest` sends a preview through the same welcome message handler without waiting for someone to join. The bot must be connected and allowed to send messages in the group. If a real welcome does not arrive, check `.group`, run `.welcome on` as an admin, test with `.welcometest`, check `.health` and `.logs`, then have an admin add a test member while the bot is online. `.welcome on` only affects future joins. To enable link filtering for the current group, an admin runs `.antilink on`; the bot must also be a WhatsApp group admin to delete messages. The bot owner can apply it to every saved group and set the default for new groups with `.antilink all on`; turn it off globally with `.antilink all off`. Each detected member link is deleted immediately, with warning replies limited to one per member per 30 seconds. Admins/owners are exempt. If the bot is not an admin, it cannot delete messages. Keep automated notices and mass mentions rate-limited: WhatsApp can restrict accounts/groups for spam-like behavior, and no bot can guarantee against suspension. `.deletionnotice on` announces a revoke event but intentionally never archives deleted text or media. Kick, mute, promote, settings, and other moderation actions require a group admin; the bot must also be an admin for WhatsApp-side changes.

### Update an existing Termux install

Stop the running bot with `Ctrl+C` first. In the already-cloned project folder, update and verify it without deleting your WhatsApp session or settings:
```bash
cd ~/niazi-whatsapp-bot-v15
git pull --ff-only origin main
npm install --no-audit --no-fund
npm run check
npm test
npm start
```
If Git reports local changes, do not reset or delete the folder; inspect them before continuing. On a fresh Termux install, use the setup commands above instead of cloning over an existing directory.

To find a track/video, use `.music <song name>` or `.video <video name>` for search and links. To send a file you own or have permission to download, enable Authorized Media Download in dashboard Settings, install `yt-dlp`, then use `.music <song name> --i-own-it` or `.download audio <song name> --i-own-it`; video equivalent: `.video <title> --i-own-it` or `.download video <title> --i-own-it`. `.pick` is only needed to select another search result. Check `.dlstatus` if it does not send. For Termux, install `pkg install ffmpeg python` then `python -m pip install -U yt-dlp`. M4A music skips MP3 conversion for faster sending. Some sources lack a compatible MP4 format; errors will say when to update the tools or choose another result. The bot enforces the configured file-size limit and never enables unauthorized downloads.

Set download behavior as owner with `.mediaspeed fast`, `.mediaspeed balanced`, or `.mediaspeed saver`, or in dashboard Settings. Fast requests at most four concurrent fragments, Balanced two, and Data Saver one. This setting only helps sources that support segmented downloads; no mode can override a slow source/network.

To prompt the bot in a group, mention its linked number and include a question. Live AI replies require a configured provider API key; `.help` and normal commands do not.

### Optional Media Tools
```bash
pkg install -y ffmpeg python
pip install yt-dlp
```
Only enable **Authorized Media Download** in dashboard settings for media you have permission to download. `.pick 1 audio` or `.pick 1 video` sends the selected authorized result to the requesting chat; it does not bypass source rights.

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
