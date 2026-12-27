# NIAZI WHATSAPP BOT V15 — ULTRA MAX AI EDITION : Complete Command List

**Total registered commands:** 1,361 unique commands across 18 categories — generated from the live `bot.js` command registry (aliases are not counted as separate commands).

- **Command prefix:** `.` (default; changeable in settings)
- **Help:** `.help <command>` (English), `.help <command> ur` (Urdu), `.help <command> roman` (Roman Urdu), `.help <category>` for a category menu
- **Full catalog in chat:** `.allmenu` — or in the dashboard at **http://127.0.0.1:8787** → *1300+ Command Catalog*

## Summary

| # | Category | Commands |
|---|---|---|
| 1 | Core & System | 37 |
| 2 | Custom Commands | 113 |
| 3 | Music & Video | 37 |
| 4 | AI Assistant | 30 |
| 5 | Group Management | 43 |
| 6 | Text Formatting | 168 |
| 7 | Developer Tools | 126 |
| 8 | Unit Converters | 167 |
| 9 | Math & Calculators | 152 |
| 10 | Education & Info | 133 |
| 11 | Islamic & Urdu | 85 |
| 12 | Entertainment | 120 |
| 13 | Games | 33 |
| 14 | Productivity & Economy | 59 |
| 15 | Utilities | 30 |
| 16 | Search Commands | 14 |
| 17 | Download Information | 8 |
| 18 | System Commands | 6 |
| | **TOTAL** | **1361** |

**Permissions:** `public` = everyone, `admin` = WhatsApp group admin, `owner` = bot owner number, `group` = must be used inside a group.
**Status:** `active` = works directly; `requires_ffmpeg` = needs ffmpeg installed for media conversion.

## Core & System (37)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`alive | Check if Niazi V15 is online | `.alive` | public | active | — |
| `.`allmenu | Show full catalog of all registered commands | `.allmenu [page]` | public | active | — |
| `.`backup | Create backup of data and session (owner) | `.backup` | owner | active | — |
| `.`blocklist | View blocked contact count (owner) | `.blocklist` | owner | active | — |
| `.`categories | List all command categories and counts | `.categories` | public | active | — |
| `.`changelog | Show V15 release highlights | `.changelog` | public | active | — |
| `.`cmdinfo | Show metadata for any command | `.cmdinfo <cmd>` | public | active | — |
| `.`cpu | Show CPU model and load average | `.cpu` | public | active | — |
| `.`dashboard | Show local dashboard address | `.dashboard` | public | active | — |
| `.`disk | Show bot folder storage summary | `.disk` | public | active | — |
| `.`help | Advanced multi-language help: main menu, command details, category menus | `.help [command\|category] [en\|ur\|roman]` | public | active | — |
| `.`info | Show detailed bot information | `.info` | public | active | — |
| `.`menu | Show main categorized bot menu | `.menu [category]` | public | active | .m, .cmds |
| `.`mode | Switch bot mode public/private (owner) | `.mode <public\|private>` | owner | active | — |
| `.`nodever | Show Node.js & V8 versions | `.nodever` | public | active | — |
| `.`owner | Show bot owner details | `.owner` | public | active | — |
| `.`ping | Check bot response latency | `.ping` | public | active | .p |
| `.`prefix | Show or change bot command prefix (owner) | `.prefix [new]` | owner | active | — |
| `.`ram | Show system memory usage | `.ram` | public | active | — |
| `.`restart | Reconnect WhatsApp session safely (owner) | `.restart` | owner | active | — |
| `.`restore | List backups or restore data/settings from a backup snapshot (owner) | `.restore [backup-folder-name]` | owner | active | — |
| `.`restoreinfo | Show backup restore instructions | `.restoreinfo` | public | active | — |
| `.`runtime | Show process runtime stats | `.runtime` | public | active | — |
| `.`searchcmd | Search commands by keyword | `.searchcmd <keyword>` | public | active | — |
| `.`setbio | Update WhatsApp profile bio (owner) | `.setbio <text>` | owner | active | — |
| `.`setdp | Set bot DP from replied image (owner) | `.setdp` | owner | active | — |
| `.`setname | Update WhatsApp profile name (owner) | `.setname <name>` | owner | active | — |
| `.`setowner | Add owner phone number (owner) | `.setowner <digits>` | owner | active | — |
| `.`settings | View current bot settings (redacted) | `.settings` | public | active | — |
| `.`shutdown | Gracefully stop the bot and dashboard (owner) | `.shutdown` | owner | active | — |
| `.`speed | Run quick JS CPU benchmark | `.speed` | public | active | — |
| `.`stats | Show bot message and command statistics | `.stats` | public | active | — |
| `.`status | Show live runtime and WhatsApp status | `.status` | public | active | — |
| `.`sysinfo | Show full host OS overview | `.sysinfo` | public | active | — |
| `.`topcmds | Show most frequently used commands | `.topcmds` | public | active | — |
| `.`uptime | Display bot uptime | `.uptime` | public | active | — |
| `.`version | Show version banner | `.version` | public | active | — |

## Custom Commands (113)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`addcmd | Create a custom short command | `.addcmd <name> <text>` | owner | active | — |
| `.`cmdalias | Add alias to custom command | `.cmdalias <cmd> <alias>` | owner | active | — |
| `.`cmdperm | Toggle admin-only on custom command | `.cmdperm <name> <admin\|all>` | owner | active | — |
| `.`custom | Custom command manager hub (create/edit/delete/export/import) | `.custom [list\|add\|edit\|del\|export\|import]` | public | active | .customhub |
| `.`delcmd | Delete a custom command | `.delcmd <name>` | owner | active | — |
| `.`editcmd | Edit an existing custom command | `.editcmd <name> <new text>` | owner | active | — |
| `.`exportcmds | Export all custom commands as JSON (safe, no credentials) | `.exportcmds [filename]` | admin | active | — |
| `.`importcmds | Import custom commands from exported JSON text | `.importcmds <json>` | owner | active | — |
| `.`listcmds | List custom user-created commands | `.listcmds` | public | active | — |
| `.`resetvv | Reset a .vv slot to default preset | `.resetvv <1-100>` | owner | active | — |
| `.`setcmdmedia | Attach image/audio/video URL to custom cmd | `.setcmdmedia <name> <image\|audio\|video> <url> [caption]` | owner | active | — |
| `.`setvv | Customize any .vv1–.vv100 slot | `.setvv <1-100> <text>` | owner | active | — |
| `.`vv | Custom quick command hub (.vv1–.vv100) & view-once helper | `.vv [num\|list\|search]` | public | active | — |
| `.`vv1 | Custom quick slot #1: Assalam-o-Alaikum! Kia haal hain? Umeed ha | `.vv1` | public | active | — |
| `.`vv10 | Custom quick slot #10: Message mil gaya hai, shukriya! Jald jawab | `.vv10` | public | active | — |
| `.`vv100 | Custom quick slot #100: NIAZI V15 ULTRA MAX — Always fast, clean,  | `.vv100` | public | active | — |
| `.`vv11 | Custom quick slot #11: Good Morning! Naya din, nayi umeedein, nay | `.vv11` | public | active | — |
| `.`vv12 | Custom quick slot #12: Good Afternoon! Apna khayal rakhein aur pa | `.vv12` | public | active | — |
| `.`vv13 | Custom quick slot #13: Good Evening! Din kaisa guzra? Umeed hai a | `.vv13` | public | active | — |
| `.`vv14 | Custom quick slot #14: Good Night! Allah Hafiz, sukoon bhari neen | `.vv14` | public | active | — |
| `.`vv15 | Custom quick slot #15: Jummah Mubarak! Durood Sharif zaroor parhe | `.vv15` | public | active | — |
| `.`vv16 | Custom quick slot #16: Eid Mubarak! Khushiyan aur barkatein aap k | `.vv16` | public | active | — |
| `.`vv17 | Custom quick slot #17: Happy Birthday! Allah aapko sehat, izzat a | `.vv17` | public | active | — |
| `.`vv18 | Custom quick slot #18: Mubarak ho! Allah is khushi ko hamesha qai | `.vv18` | public | active | — |
| `.`vv19 | Custom quick slot #19: Get Well Soon! Allah aapko jald mukammal s | `.vv19` | public | active | — |
| `.`vv2 | Custom quick slot #2: Wa-Alaikum-Assalam wa Rahmatullahi wa Bara | `.vv2` | public | active | — |
| `.`vv20 | Custom quick slot #20: Chai pi lo! Thakan door aur dimagh fresh.  | `.vv20` | public | active | — |
| `.`vv21 | Custom quick slot #21: Khana kha liya? Sehat sab se pehle hai. 🍽 | `.vv21` | public | active | — |
| `.`vv22 | Custom quick slot #22: Call karne se pehle message kar dein, shuk | `.vv22` | public | active | — |
| `.`vv23 | Custom quick slot #23: Please wait 5 minutes, I am checking it ri | `.vv23` | public | active | — |
| `.`vv24 | Custom quick slot #24: Done! Kaam mukammal ho gaya hai. Check kar | `.vv24` | public | active | — |
| `.`vv25 | Custom quick slot #25: Pending hai, update milte hi inform kar do | `.vv25` | public | active | — |
| `.`vv26 | Custom quick slot #26: Sorry for the late reply! Thank you for wa | `.vv26` | public | active | — |
| `.`vv27 | Custom quick slot #27: No problem at all! Anytime you need help.  | `.vv27` | public | active | — |
| `.`vv28 | Custom quick slot #28: Thank you so much for your kind support an | `.vv28` | public | active | — |
| `.`vv29 | Custom quick slot #29: Welcome to the group! Respect everyone and | `.vv29` | public | active | — |
| `.`vv3 | Custom quick slot #3: JazakAllah Khair! Allah aapko khush aur sa | `.vv3` | public | active | — |
| `.`vv30 | Custom quick slot #30: Spam aur unauthorized links group mein man | `.vv30` | public | active | — |
| `.`vv31 | Custom quick slot #31: Please apni baat clearly aur politely likh | `.vv31` | public | active | — |
| `.`vv32 | Custom quick slot #32: Kisi masle ki soorat mein group admin se r | `.vv32` | public | active | — |
| `.`vv33 | Custom quick slot #33: Group rules parhne ke liye .rules type kar | `.vv33` | public | active | — |
| `.`vv34 | Custom quick slot #34: Full menu dekhne ke liye .menu ya .allmenu | `.vv34` | public | active | — |
| `.`vv35 | Custom quick slot #35: Music search karne ke liye .play <song nam | `.vv35` | public | active | — |
| `.`vv36 | Custom quick slot #36: Video search karne ke liye .video <name> l | `.vv36` | public | active | — |
| `.`vv37 | Custom quick slot #37: AI se baat karne ke liye .ai <sawāl> likhe | `.vv37` | public | active | — |
| `.`vv38 | Custom quick slot #38: Translation ke liye .translate en\|ur <text | `.vv38` | public | active | — |
| `.`vv39 | Custom quick slot #39: Weather check karne ke liye .weather <city | `.vv39` | public | active | — |
| `.`vv4 | Custom quick slot #4: Alhamdulillah, sab theek hai! Aap sunayein | `.vv4` | public | active | — |
| `.`vv40 | Custom quick slot #40: Reminder lagane ke liye .remind <mins> <ms | `.vv40` | public | active | — |
| `.`vv41 | Custom quick slot #41: Apna daily bonus lene ke liye .daily likhe | `.vv41` | public | active | — |
| `.`vv42 | Custom quick slot #42: Level aur XP dekhne ke liye .profile likhe | `.vv42` | public | active | — |
| `.`vv43 | Custom quick slot #43: Kamyabi ka raaz: rozana thori magar musals | `.vv43` | public | active | — |
| `.`vv44 | Custom quick slot #44: Sabr aur shukar do aise par hain jo insaan | `.vv44` | public | active | — |
| `.`vv45 | Custom quick slot #45: Jo log waqt ki qadar karte hain, waqt unki | `.vv45` | public | active | — |
| `.`vv46 | Custom quick slot #46: Apne khwabon ka peecha karo, log kya kehen | `.vv46` | public | active | — |
| `.`vv47 | Custom quick slot #47: Acha akhlaq duniya ki sab se mehengi daula | `.vv47` | public | active | — |
| `.`vv48 | Custom quick slot #48: Har mushkil ke baad aasani hai — Quran 94: | `.vv48` | public | active | — |
| `.`vv49 | Custom quick slot #49: Knowledge is power, action makes it unstop | `.vv49` | public | active | — |
| `.`vv5 | Custom quick slot #5: InshaAllah zaroor hoga, bas dua aur mehnat | `.vv5` | public | active | — |
| `.`vv50 | Custom quick slot #50: Stay consistent, stay humble, keep buildin | `.vv50` | public | active | — |
| `.`vv51 | Custom quick slot #51: Code clean, test often, deploy with confid | `.vv51` | public | active | — |
| `.`vv52 | Custom quick slot #52: Backup your data today so tomorrow stays p | `.vv52` | public | active | — |
| `.`vv53 | Custom quick slot #53: Kabhi bhi kisi stranger ko apna OTP ya pas | `.vv53` | public | active | — |
| `.`vv54 | Custom quick slot #54: Two-factor authentication on rakhein, acco | `.vv54` | public | active | — |
| `.`vv55 | Custom quick slot #55: Official links hi open karein, suspicious  | `.vv55` | public | active | — |
| `.`vv56 | Custom quick slot #56: Order receive ho gaya hai! Confirmation ja | `.vv56` | public | active | — |
| `.`vv57 | Custom quick slot #57: Payment verify hone ke baad dispatch updat | `.vv57` | public | active | — |
| `.`vv58 | Custom quick slot #58: Delivery timing: 2–5 working days (locatio | `.vv58` | public | active | — |
| `.`vv59 | Custom quick slot #59: Customer support timings: 10:00 AM se 10:0 | `.vv59` | public | active | — |
| `.`vv6 | Custom quick slot #6: MashaAllah! Bohat khoobsurat aur behtareen | `.vv6` | public | active | — |
| `.`vv60 | Custom quick slot #60: Pricing aur details ke liye apna requireme | `.vv60` | public | active | — |
| `.`vv61 | Custom quick slot #61: Meeting start hone wali hai, 5 minute mein | `.vv61` | public | active | — |
| `.`vv62 | Custom quick slot #62: Notes aur files share kar di gayi hain, ve | `.vv62` | public | active | — |
| `.`vv63 | Custom quick slot #63: Aaj ka task update bhej dein, deadline qar | `.vv63` | public | active | — |
| `.`vv64 | Custom quick slot #64: Team work makes the dream work! Keep shini | `.vv64` | public | active | — |
| `.`vv65 | Custom quick slot #65: Class / study session time! Phone silent a | `.vv65` | public | active | — |
| `.`vv66 | Custom quick slot #66: Rozana 20 minute reading dimagh ko tezz ba | `.vv66` | public | active | — |
| `.`vv67 | Custom quick slot #67: Subah jaldi uthne se din ka productive his | `.vv67` | public | active | — |
| `.`vv68 | Custom quick slot #68: Paani zyada piyein, kam az kam 8 glass roz | `.vv68` | public | active | — |
| `.`vv69 | Custom quick slot #69: Thori walk aur stretch zaroor karein, heal | `.vv69` | public | active | — |
| `.`vv7 | Custom quick slot #7: SubhanAllah! Allah ki qudrat har cheez se  | `.vv7` | public | active | — |
| `.`vv70 | Custom quick slot #70: Screen se har 20 minute baad 20 second doo | `.vv70` | public | active | — |
| `.`vv71 | Custom quick slot #71: Duaon mein yaad rakhna! Fi Amanillah. 🤲 | `.vv71` | public | active | — |
| `.`vv72 | Custom quick slot #72: Khush raho, aabad raho, aur muskurate raho | `.vv72` | public | active | — |
| `.`vv73 | Custom quick slot #73: Dosti wo nahi jo sirf khushi mein ho, jo m | `.vv73` | public | active | — |
| `.`vv74 | Custom quick slot #74: Gussa kam aur samajhdari zyada — zindagi a | `.vv74` | public | active | — |
| `.`vv75 | Custom quick slot #75: Aaj ka din kal se behtar banane ki koshish | `.vv75` | public | active | — |
| `.`vv76 | Custom quick slot #76: Pakistan Zindabad! Peace, unity, and progr | `.vv76` | public | active | — |
| `.`vv77 | Custom quick slot #77: Lahore ho, Karachi ho ya Islamabad — sab k | `.vv77` | public | active | — |
| `.`vv78 | Custom quick slot #78: Apni zaban, apni pehchan, aur sab ki izzat | `.vv78` | public | active | — |
| `.`vv79 | Custom quick slot #79: Khamoshi kabhi kabhi sab se behtareen jawa | `.vv79` | public | active | — |
| `.`vv8 | Custom quick slot #8: Ameen Summa Ameen! Allah sab ki jayez duae | `.vv8` | public | active | — |
| `.`vv80 | Custom quick slot #80: Chhoti chhoti khushiyon ko celebrate karna | `.vv80` | public | active | — |
| `.`vv81 | Custom quick slot #81: Ghalti insaan se hoti hai, seekh lena sama | `.vv81` | public | active | — |
| `.`vv82 | Custom quick slot #82: Sawaal poochna kamzori nahi, seekhne ki ni | `.vv82` | public | active | — |
| `.`vv83 | Custom quick slot #83: Hard work beats talent when talent does no | `.vv83` | public | active | — |
| `.`vv84 | Custom quick slot #84: Be the reason someone smiles today. ☀️ | `.vv84` | public | active | — |
| `.`vv85 | Custom quick slot #85: Do good, stay kind, expect miracles. ✨ | `.vv85` | public | active | — |
| `.`vv86 | Custom quick slot #86: Focus on progress, not perfection. 🎯 | `.vv86` | public | active | — |
| `.`vv87 | Custom quick slot #87: Less noise, more signal, better results. ? | `.vv87` | public | active | — |
| `.`vv88 | Custom quick slot #88: Respect privacy — never forward private ch | `.vv88` | public | active | — |
| `.`vv89 | Custom quick slot #89: Forward karne se pehle khabar ki tasdeeq z | `.vv89` | public | active | — |
| `.`vv9 | Custom quick slot #9: Abhi thora busy hoon, farigh hokar reply k | `.vv9` | public | active | — |
| `.`vv90 | Custom quick slot #90: Emergency? Apne qareebi trusted contact se | `.vv90` | public | active | — |
| `.`vv91 | Custom quick slot #91: Bot status check karne ke liye .ping ya .a | `.vv91` | public | active | — |
| `.`vv92 | Custom quick slot #92: Bot version aur info dekhne ke liye .info  | `.vv92` | public | active | — |
| `.`vv93 | Custom quick slot #93: Dashboard aur settings owner control ke li | `.vv93` | public | active | — |
| `.`vv94 | Custom quick slot #94: Custom command banane ke liye .addcmd <nam | `.vv94` | public | active | — |
| `.`vv95 | Custom quick slot #95: Is command ko edit karne ke liye .setvv <n | `.vv95` | public | active | — |
| `.`vv96 | Custom quick slot #96: Quick games khelne ke liye .dice, .coin ya | `.vv96` | public | active | — |
| `.`vv97 | Custom quick slot #97: Cricket mini game ke liye .cricket likhein | `.vv97` | public | active | — |
| `.`vv98 | Custom quick slot #98: Islamic reminders ke liye .ayat, .hadith y | `.vv98` | public | active | — |
| `.`vv99 | Custom quick slot #99: Urdu poetry ke liye .sher, .iqbal, .faiz y | `.vv99` | public | active | — |

## Music & Video (37)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`album | Search album tracks via YouTube | `.album <album name>` | public | active | — |
| `.`audio | Search audio results | `.audio <query>` | public | active | — |
| `.`audioreverse | Reverse replied audio clip | `.audioreverse (reply to media)` | public | requires_ffmpeg | — |
| `.`bass | Apply bass-boost filter to replied audio | `.bass (reply to media)` | public | requires_ffmpeg | — |
| `.`blur | Apply Gaussian blur to replied image | `.blur (reply to media)` | public | requires_ffmpeg | — |
| `.`compress | Compress media file size for WhatsApp | `.compress (reply to media)` | public | requires_ffmpeg | — |
| `.`dlstatus | Check media downloader & ffmpeg status | `.dlstatus` | public | active | — |
| `.`flip | Flip replied image horizontally | `.flip (reply to media)` | public | requires_ffmpeg | — |
| `.`grayscale | Convert replied image to grayscale | `.grayscale (reply to media)` | public | requires_ffmpeg | — |
| `.`lyrics | Search song lyrics via public lyrics API | `.lyrics <artist - title>` | public | active | — |
| `.`mediainfo | Inspect codec, bitrate & duration of media | `.mediainfo (reply to media)` | public | requires_ffmpeg | — |
| `.`mp3 | Search audio for authorized MP3 fetch | `.mp3 <song name>` | public | active | — |
| `.`mp4 | Search MP4 videos for authorized fetch | `.mp4 <video name>` | public | active | — |
| `.`music | Search songs & audio tracks | `.music <song name>` | public | active | — |
| `.`nightcore | Apply nightcore speed+pitch effect to audio | `.nightcore (reply to media)` | public | requires_ffmpeg | — |
| `.`nowplaying | Show last searched track in this chat | `.nowplaying` | public | active | — |
| `.`pick | Select a numbered result from last search | `.pick <1-6> [audio\|video]` | public | active | — |
| `.`play | Search music tracks and return results | `.play <song name>` | public | active | — |
| `.`playlist | Save favorite song links to personal playlist | `.playlist <add\|list\|del> [value]` | public | active | — |
| `.`qr | Generate a QR code PNG from text or URL | `.qr <text>` | public | active | — |
| `.`readqr | Explain QR decoding support status | `.readqr` | public | requires_ffmpeg | — |
| `.`resize | Resize image dimensions | `.resize (reply to media)` | public | requires_ffmpeg | — |
| `.`slowed | Apply slowed+reverb effect to replied audio | `.slowed (reply to media)` | public | requires_ffmpeg | — |
| `.`song | Find song details and official links | `.song <song name>` | public | active | — |
| `.`sticker | Convert replied image/video to WhatsApp sticker | `.sticker (reply to media)` | public | requires_ffmpeg | — |
| `.`toaudio | Extract audio track from replied video | `.toaudio (reply to media)` | public | requires_ffmpeg | — |
| `.`togif | Convert replied video clip to GIF-style loop | `.togif (reply to media)` | public | requires_ffmpeg | — |
| `.`toimg | Convert replied sticker back to PNG image | `.toimg (reply to media)` | public | requires_ffmpeg | — |
| `.`tomp3 | Convert replied audio/voice note to MP3 | `.tomp3 (reply to media)` | public | requires_ffmpeg | — |
| `.`tovideo | Convert replied sticker/GIF to MP4 video | `.tovideo (reply to media)` | public | requires_ffmpeg | — |
| `.`tovn | Convert replied audio to WhatsApp voice note | `.tovn (reply to media)` | public | requires_ffmpeg | — |
| `.`trim | Trim audio/video clip (usage: .trim 0 15) | `.trim (reply to media)` | public | requires_ffmpeg | — |
| `.`video | Search videos and return official results | `.video <video name>` | public | active | — |
| `.`watermark | Overlay text watermark on replied image | `.watermark (reply to media)` | public | requires_ffmpeg | — |
| `.`ytinfo | Fetch metadata for a YouTube video/query | `.ytinfo <query\|url>` | public | active | — |
| `.`ytsearch | Search YouTube catalog | `.ytsearch <query>` | public | active | .yts |
| `.`ytvideo | Search YouTube videos | `.ytvideo <video name>` | public | active | — |

## AI Assistant (30)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`ai | Smart AI conversation (Roman Urdu/Urdu/English) | `.ai <message>` | public | active | — |
| `.`aimem | Show stored AI turn count for this chat | `.aimem` | public | active | — |
| `.`aisettings | View AI provider configuration | `.aisettings` | public | active | — |
| `.`ask | Ask any question to the AI assistant | `.ask <question>` | public | active | — |
| `.`brainstorm | Brainstorm creative ideas | `.brainstorm <topic>` | public | active | — |
| `.`chat | Context-aware multi-turn AI chat | `.chat <message>` | public | active | — |
| `.`clearmem | Clear AI conversation memory for this chat | `.clearmem` | public | active | — |
| `.`code | Generate clean code snippets | `.code <task>` | public | active | — |
| `.`debug | Analyze and debug code error | `.debug <error or code>` | public | active | — |
| `.`eli5 | Explain like I am 5 years old | `.eli5 <topic>` | public | active | — |
| `.`email | Draft a professional email | `.email <topic>` | public | active | — |
| `.`engai | AI conversation in clear English | `.engai <message>` | public | active | — |
| `.`essay | Outline or write a short essay | `.essay <topic>` | public | active | — |
| `.`explain | Explain a topic step by step | `.explain <topic>` | public | active | — |
| `.`gpt | Chat with configured LLM endpoint | `.gpt <prompt>` | public | active | — |
| `.`grammar | Fix grammar and spelling errors | `.grammar <text>` | public | active | — |
| `.`ideas | Generate business/content ideas | `.ideas <niche>` | public | active | — |
| `.`letter | Draft formal or casual letter | `.letter <topic>` | public | active | — |
| `.`paraphrase | Paraphrase text keeping original meaning | `.paraphrase <text>` | public | active | — |
| `.`persona | View or set AI system personality (owner) | `.persona [new prompt]` | owner | active | — |
| `.`plan | Build a concise step-by-step plan | `.plan <goal>` | public | active | — |
| `.`poem | Write a poem on any topic | `.poem <topic>` | public | active | — |
| `.`proscons | List pros and cons of a decision | `.proscons <topic>` | public | active | — |
| `.`rewrite | Rewrite text more clearly & professionally | `.rewrite <text>` | public | active | — |
| `.`romanai | AI conversation in natural Roman Urdu | `.romanai <message>` | public | active | — |
| `.`story | Generate short creative story | `.story <idea>` | public | active | — |
| `.`summarize | Summarize long text into key bullet points | `.summarize <text>` | public | active | — |
| `.`summary | Create executive summary of text | `.summary <text>` | public | active | — |
| `.`translate | Translate text (e.g. .translate ur Hello) | `.translate <lang> <text>` | public | active | .tr |
| `.`urduai | AI conversation strictly in Urdu script | `.urduai <message>` | public | active | — |

## Group Management (43)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`add | Add member by phone number (admin) | `.add <digits>` | admin | active | — |
| `.`addbadword | Add word to group filter list | `.addbadword <word>` | admin | active | — |
| `.`admins | List all group admins | `.admins` | group | active | — |
| `.`announce | Post formatted group announcement | `.announce <message>` | admin | active | — |
| `.`antibadword | Toggle bad-word filter | `.antibadword <on\|off>` | admin | active | — |
| `.`antiflood | Toggle flood rate limiting | `.antiflood <on\|off>` | admin | active | — |
| `.`antilink | Toggle group link filtering | `.antilink <on\|off>` | admin | active | — |
| `.`antispam | Toggle anti-spam protection | `.antispam <on\|off>` | admin | active | — |
| `.`antiviewonce | Toggle view-once notice flag | `.antiviewonce` | admin | active | — |
| `.`delbadword | Remove word from group filter list | `.delbadword <word>` | admin | active | — |
| `.`demote | Demote admin to regular member | `.demote` | admin | active | — |
| `.`desc | Change group description | `.desc <text>` | admin | active | — |
| `.`ginfo | Show full group metadata | `.ginfo` | group | active | — |
| `.`glink | Get group invite link (admin) | `.glink` | admin | active | — |
| `.`goodbye | Toggle group goodbye messages | `.goodbye <on\|off>` | admin | active | — |
| `.`group | Show group status & moderation settings | `.group` | group | active | — |
| `.`gsettings | Show group moderation summary | `.gsettings` | group | active | — |
| `.`hidetag | Send announcement silently mentioning all | `.hidetag <message>` | admin | active | — |
| `.`kick | Remove member from group (admin) | `.kick` | admin | active | — |
| `.`leave | Make bot leave current group (owner) | `.leave` | owner | active | — |
| `.`listbadword | Show count of filtered words | `.listbadword` | admin | active | — |
| `.`lock | Lock group info editing to admins only | `.lock` | admin | active | — |
| `.`maxwarn | Set max warning limit before kick | `.maxwarn <1-10>` | admin | active | — |
| `.`memberinfo | Show info about mentioned member | `.memberinfo` | group | active | — |
| `.`members | Show total member count | `.members` | group | active | — |
| `.`mute | Set group chat to admins-only | `.mute` | admin | active | — |
| `.`poll | Create WhatsApp poll | `.poll Question \| Opt1 \| Opt2 \| Opt3` | group | active | — |
| `.`promote | Promote member to admin | `.promote` | admin | active | — |
| `.`resetwarn | Reset all warnings for a user | `.resetwarn` | admin | active | — |
| `.`revoke | Reset group invite link | `.revoke` | admin | active | — |
| `.`rules | Display group rules | `.rules` | group | active | — |
| `.`setgoodbye | Customize group goodbye message | `.setgoodbye <template>` | admin | active | — |
| `.`setrules | Set group rules (admin) | `.setrules <rules>` | admin | active | — |
| `.`setwelcome | Customize group welcome message | `.setwelcome <template>` | admin | active | — |
| `.`subject | Change group name/subject | `.subject <new name>` | admin | active | — |
| `.`tagadmin | Tag all group admins | `.tagadmin` | group | active | — |
| `.`tagall | Tag all group members with message | `.tagall [message]` | admin | active | — |
| `.`unlock | Unlock group info editing | `.unlock` | admin | active | — |
| `.`unmute | Allow all members to send messages | `.unmute` | admin | active | — |
| `.`unwarn | Remove 1 warning from user | `.unwarn` | admin | active | — |
| `.`warn | Warn a group member (auto-kick at limit) | `.warn @user [reason]` | admin | active | — |
| `.`warns | Check warnings for user or group | `.warns` | group | active | — |
| `.`welcome | Toggle group welcome messages | `.welcome <on\|off>` | admin | active | — |

## Text Formatting (168)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`altcase | Alternate upper/lower case (aBaB…) | `.altcase <text>` | public | active | — |
| `.`alternating | Alternate capitalization per word | `.alternating <text>` | public | active | — |
| `.`anagramcheck | Check if two words are anagrams | `.anagramcheck <word1> <word2>` | public | active | — |
| `.`banner | Create decorative star banner | `.banner <text>` | public | active | — |
| `.`bin2text | Convert binary (8-bit) back to text | `.bin2text <text>` | public | active | — |
| `.`blanklines | Remove empty blank lines | `.blanklines <text>` | public | active | — |
| `.`blocks | Wrap text characters in bracket blocks | `.blocks <text>` | public | active | — |
| `.`bold | Convert text to bold Unicode | `.bold <text>` | public | active | — |
| `.`boldfraktur | Convert text to bold Fraktur Unicode | `.boldfraktur <text>` | public | active | — |
| `.`bolditalic | Convert text to bold italic Unicode | `.bolditalic <text>` | public | active | — |
| `.`boldquote | Format bold WhatsApp blockquote | `.boldquote <text>` | public | active | — |
| `.`boldscript | Convert text to bold script Unicode | `.boldscript <text>` | public | active | — |
| `.`border | Add cyan diamond border to text | `.border <text>` | public | active | — |
| `.`box | Frame text inside light box border | `.box <text>` | public | active | — |
| `.`bubbles | Wrap text characters in bubble accents | `.bubbles <text>` | public | active | — |
| `.`bytesutf8 | Show exact UTF-8 byte length | `.bytesutf8 <text>` | public | active | — |
| `.`camel | Convert text to camelCase | `.camel <text>` | public | active | — |
| `.`capitalize | Capitalize first letter of text | `.capitalize <text>` | public | active | — |
| `.`capwords | Capitalize first letter of each word | `.capwords <text>` | public | active | — |
| `.`center | Center text inside 30-char frame | `.center <text>` | public | active | — |
| `.`charfreq | Count frequency of each character | `.charfreq <text>` | public | active | — |
| `.`circled | Put letters inside Unicode circles | `.circled <text>` | public | active | — |
| `.`clap | Insert clap emoji between words | `.clap <text>` | public | active | — |
| `.`consonantcount | Count consonant letters | `.consonantcount <text>` | public | active | — |
| `.`consonants | Count consonants in text | `.consonants <text>` | public | active | — |
| `.`constant | Convert text to CONSTANT_CASE | `.constant <text>` | public | active | — |
| `.`countchars | Count characters (with & without spaces) | `.countchars <text>` | public | active | — |
| `.`countlines | Count lines in text | `.countlines <text>` | public | active | — |
| `.`countsentences | Count sentences in text | `.countsentences <text>` | public | active | — |
| `.`countwords | Count words in text | `.countwords <text>` | public | active | — |
| `.`decangle | Wrap text in angle brackets | `.decangle <text>` | public | active | — |
| `.`decarrow | Wrap text in double arrows | `.decarrow <text>` | public | active | — |
| `.`decbolt | Wrap text in lightning bolts | `.decbolt <text>` | public | active | — |
| `.`decbrace | Wrap text in curly braces | `.decbrace <text>` | public | active | — |
| `.`decbracket | Wrap text in square brackets | `.decbracket <text>` | public | active | — |
| `.`decbullet | Prefix lines with cyan bullets | `.decbullet <text>` | public | active | — |
| `.`deccheck | Prefix lines with checkmarks | `.deccheck <text>` | public | active | — |
| `.`deccode | Wrap text in monospace backticks | `.deccode <text>` | public | active | — |
| `.`deccross | Prefix lines with crosses | `.deccross <text>` | public | active | — |
| `.`deccrown | Wrap text in crowns | `.deccrown <text>` | public | active | — |
| `.`decdash | Separate words with dashes | `.decdash <text>` | public | active | — |
| `.`decdiamond | Wrap text in diamonds | `.decdiamond <text>` | public | active | — |
| `.`decdot | Separate words with dots | `.decdot <text>` | public | active | — |
| `.`decfire | Wrap text in fire accents | `.decfire <text>` | public | active | — |
| `.`decfloral | Wrap text in floral bullets | `.decfloral <text>` | public | active | — |
| `.`decgem | Wrap text in gemstones | `.decgem <text>` | public | active | — |
| `.`decheart | Wrap text in hearts | `.decheart <text>` | public | active | — |
| `.`decmoon | Wrap text in crescent moons | `.decmoon <text>` | public | active | — |
| `.`decmusic | Wrap text in music notes | `.decmusic <text>` | public | active | — |
| `.`decnum | Format lines as bold numbered list | `.decnum <text>` | public | active | — |
| `.`decpak | Wrap text with Pakistan flags | `.decpak <text>` | public | active | — |
| `.`decparen | Wrap text in fancy parens | `.decparen <text>` | public | active | — |
| `.`decpipe | Wrap text in pipe rails | `.decpipe <text>` | public | active | — |
| `.`decplus | Separate words with plus signs | `.decplus <text>` | public | active | — |
| `.`decshield | Wrap text in shields | `.decshield <text>` | public | active | — |
| `.`decspark | Wrap text in sparkles | `.decspark <text>` | public | active | — |
| `.`decstar | Wrap text in stars | `.decstar <text>` | public | active | — |
| `.`decstep | Format lines as step-by-step guide | `.decstep <text>` | public | active | — |
| `.`dectilde | Wrap text in tildes | `.dectilde <text>` | public | active | — |
| `.`decwave | Wrap text in wave lines | `.decwave <text>` | public | active | — |
| `.`dedupwords | Remove duplicate words (keep first) | `.dedupwords <text>` | public | active | — |
| `.`dotcase | Convert text to dot.case | `.dotcase <text>` | public | active | — |
| `.`dotjoin | Join words with dots | `.dotjoin <text>` | public | active | — |
| `.`doublebox | Frame text inside double-line box | `.doublebox <text>` | public | active | — |
| `.`doublechars | Double every character | `.doublechars <text>` | public | active | — |
| `.`doublestruck | Convert text to blackboard bold Unicode | `.doublestruck <text>` | public | active | — |
| `.`doubleunderline | Apply double combining underline | `.doubleunderline <text>` | public | active | — |
| `.`escapehtml | Escape HTML special characters | `.escapehtml <text>` | public | active | — |
| `.`extractemails | Extract email addresses from text | `.extractemails <text>` | public | active | — |
| `.`extractmentions | Extract @mentions from text | `.extractmentions <text>` | public | active | — |
| `.`extractnumbers | Extract all numbers from text | `.extractnumbers <text>` | public | active | — |
| `.`extracttags | Extract #hashtags from text | `.extracttags <text>` | public | active | — |
| `.`extracturls | Extract URLs from text | `.extracturls <text>` | public | active | — |
| `.`filledcircled | Put letters inside filled dark circles | `.filledcircled <text>` | public | active | — |
| `.`filledsquared | Put letters inside filled squares | `.filledsquared <text>` | public | active | — |
| `.`firstword | Extract first word | `.firstword <text>` | public | active | — |
| `.`fraktur | Convert text to gothic Fraktur Unicode | `.fraktur <text>` | public | active | — |
| `.`fullwidth | Convert to fullwidth vaporwave text | `.fullwidth <text>` | public | active | — |
| `.`hexdecode | Convert hexadecimal back to text | `.hexdecode <text>` | public | active | — |
| `.`hexencode | Convert text to hexadecimal | `.hexencode <text>` | public | active | — |
| `.`initials | Extract initials from full name | `.initials <text>` | public | active | — |
| `.`isogramcheck | Check for repeated letters (isogram) | `.isogramcheck <text>` | public | active | — |
| `.`italic | Convert text to italic Unicode | `.italic <text>` | public | active | — |
| `.`kebab | Convert text to kebab-case | `.kebab <text>` | public | active | — |
| `.`keepdigits | Keep only digits from text | `.keepdigits <text>` | public | active | — |
| `.`lastword | Extract last word | `.lastword <text>` | public | active | — |
| `.`leet | Convert text to leetspeak (l33t) | `.leet <text>` | public | active | — |
| `.`leetspeak | Convert text to l33t sp34k | `.leetspeak <text>` | public | active | — |
| `.`linecount | Count total lines in text | `.linecount <text>` | public | active | — |
| `.`linerev | Reverse line order | `.linerev <text>` | public | active | — |
| `.`longestword | Find longest word in text | `.longestword <text>` | public | active | — |
| `.`lower | Convert text to lowercase | `.lower <text>` | public | active | — |
| `.`maskemail | Mask email privacy style | `.maskemail <text>` | public | active | — |
| `.`maskphone | Mask phone middle digits | `.maskphone <text>` | public | active | — |
| `.`mirror | Show original and mirrored text | `.mirror <text>` | public | active | — |
| `.`mock | Apply alternating mocking case | `.mock <text>` | public | active | — |
| `.`mono | Convert text to monospace Unicode | `.mono <text>` | public | active | — |
| `.`morsedecode | Decode Morse code to text | `.morsedecode <text>` | public | active | — |
| `.`morseencode | Encode text to Morse code | `.morseencode <text>` | public | active | — |
| `.`nodoubles | Collapse consecutive duplicate chars | `.nodoubles <text>` | public | active | — |
| `.`novowels | Remove vowels from text | `.novowels <text>` | public | active | — |
| `.`numlines | Prefix each line with line number | `.numlines <text>` | public | active | — |
| `.`onlyalpha | Keep only alphabetic letters | `.onlyalpha <text>` | public | active | — |
| `.`onlynums | Extract only digits from text | `.onlynums <text>` | public | active | — |
| `.`overline | Apply combining overline | `.overline <text>` | public | active | — |
| `.`palcheck | Check whether text is a palindrome | `.palcheck <text>` | public | active | — |
| `.`pangramcheck | Check if English pangram (all A-Z letters) | `.pangramcheck <text>` | public | active | — |
| `.`pascal | Convert text to PascalCase | `.pascal <text>` | public | active | — |
| `.`pathcase | Convert text to path/case | `.pathcase <text>` | public | active | — |
| `.`piglatin | Convert text to Pig Latin | `.piglatin <text>` | public | active | — |
| `.`quotebox | Format text as clean quote block | `.quotebox <text>` | public | active | — |
| `.`removedigits | Remove all digits from text | `.removedigits <text>` | public | active | — |
| `.`removehtml | Strip HTML tags from text | `.removehtml <text>` | public | active | — |
| `.`removespaces | Remove all whitespace from text | `.removespaces <text>` | public | active | — |
| `.`repeat2 | Repeat text 2 times | `.repeat2 <text>` | public | active | — |
| `.`repeat3 | Repeat text 3 times | `.repeat3 <text>` | public | active | — |
| `.`repeat5 | Repeat text 5 times | `.repeat5 <text>` | public | active | — |
| `.`reverse | Reverse entire text string | `.reverse <text>` | public | active | — |
| `.`revlines | Reverse the order of lines | `.revlines <text>` | public | active | — |
| `.`revwords | Reverse the order of words | `.revwords <text>` | public | active | — |
| `.`sans | Convert text to sans-serif Unicode | `.sans <text>` | public | active | — |
| `.`sansbold | Convert text to bold sans-serif Unicode | `.sansbold <text>` | public | active | — |
| `.`sansbolditalic | Convert text to bold italic sans Unicode | `.sansbolditalic <text>` | public | active | — |
| `.`sansitalic | Convert text to italic sans-serif Unicode | `.sansitalic <text>` | public | active | — |
| `.`script | Convert text to script cursive Unicode | `.script <text>` | public | active | — |
| `.`sentence | Convert text to Sentence case | `.sentence <text>` | public | active | — |
| `.`shortestword | Find shortest word in text | `.shortestword <text>` | public | active | — |
| `.`shuffletext | Randomly shuffle words | `.shuffletext <text>` | public | active | — |
| `.`slash | Apply diagonal slash through characters | `.slash <text>` | public | active | — |
| `.`slashjoin | Join words with slashes | `.slashjoin <text>` | public | active | — |
| `.`slugify | Convert text to URL-safe slug | `.slugify <text>` | public | active | — |
| `.`smallcaps | Convert letters to small capitals | `.smallcaps <text>` | public | active | — |
| `.`snake | Convert text to snake_case | `.snake <text>` | public | active | — |
| `.`sortlines | Sort lines alphabetically | `.sortlines <text>` | public | active | — |
| `.`sortwords | Sort words alphabetically | `.sortwords <text>` | public | active | — |
| `.`spaceout | Insert double space between letters | `.spaceout <text>` | public | active | — |
| `.`sparkle | Decorate text with sparkle accents | `.sparkle <text>` | public | active | — |
| `.`squared | Put letters inside Unicode squares | `.squared <text>` | public | active | — |
| `.`squash | Collapse multiple spaces to one | `.squash <text>` | public | active | — |
| `.`squish | Collapse multiple spaces into one | `.squish <text>` | public | active | — |
| `.`strikethrough | Apply combining strikethrough | `.strikethrough <text>` | public | active | — |
| `.`stripnums | Remove all digits from text | `.stripnums <text>` | public | active | — |
| `.`strippunct | Remove punctuation characters | `.strippunct <text>` | public | active | — |
| `.`strtrim | Trim leading/trailing spaces | `.strtrim <text>` | public | active | — |
| `.`subscript | Convert digits/letters to subscript | `.subscript <text>` | public | active | — |
| `.`superscript | Convert text to superscript symbols | `.superscript <text>` | public | active | — |
| `.`swapcase | Swap uppercase and lowercase letters | `.swapcase <text>` | public | active | — |
| `.`tabs2spaces | Convert tabs to 2 spaces | `.tabs2spaces <text>` | public | active | — |
| `.`text2bin | Convert text to 8-bit binary | `.text2bin <text>` | public | active | — |
| `.`textstats | Show full text statistics | `.textstats <text>` | public | active | — |
| `.`title | Convert text to Title Case | `.title <text>` | public | active | — |
| `.`truncate | Shorten text cleanly to 60 characters | `.truncate <text>` | public | active | — |
| `.`underline | Apply combining underline | `.underline <text>` | public | active | — |
| `.`underscorejoin | Join words with underscores | `.underscorejoin <text>` | public | active | — |
| `.`uniq | Remove duplicate words | `.uniq <text>` | public | active | — |
| `.`uniqlines | Remove duplicate lines | `.uniqlines <text>` | public | active | — |
| `.`unleet | Convert basic l33t back to letters | `.unleet <text>` | public | active | — |
| `.`upper | Convert text to UPPERCASE | `.upper <text>` | public | active | — |
| `.`upsidedown | Flip text upside down | `.upsidedown <text>` | public | active | — |
| `.`vaporwave | Space out text in aesthetic wide style | `.vaporwave <text>` | public | active | — |
| `.`vowelcount | Count vowels (a e i o u) | `.vowelcount <text>` | public | active | — |
| `.`vowels | Count vowels in text | `.vowels <text>` | public | active | — |
| `.`vowelsonly | Keep only vowels from text | `.vowelsonly <text>` | public | active | — |
| `.`wordfreq | Count frequency of every word | `.wordfreq <text>` | public | active | — |
| `.`wordrev | Reverse word order | `.wordrev <text>` | public | active | — |
| `.`wordwrap | Wrap text to a fixed characters-per-line width | `.wordwrap <width> <text>` | public | active | — |
| `.`wrap | Wrap text to 32-char column width | `.wrap <text>` | public | active | — |
| `.`zalgo | Apply subtle glitch/zalgo diacritics | `.zalgo <text>` | public | active | — |

## Developer Tools (126)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`ascii | Show ASCII/Unicode code points | `.ascii <input>` | public | active | — |
| `.`atbash | Apply Atbash mirror alphabet cipher | `.atbash <input>` | public | active | — |
| `.`b64dec | Base64 decode text | `.b64dec <input>` | public | active | — |
| `.`b64enc | Base64 encode text | `.b64enc <input>` | public | active | — |
| `.`bindec | Decode binary bytes to text | `.bindec <input>` | public | active | — |
| `.`binenc | Convert text to binary bytes | `.binenc <input>` | public | active | — |
| `.`caesar | Caesar cipher shift (.caesar 3 hello) | `.caesar <input>` | public | active | — |
| `.`caesardec | Decrypt Caesar cipher (.caesardec 3 khoor) | `.caesardec <input>` | public | active | — |
| `.`chmod | Convert chmod octal (755) to rwx string | `.chmod <input>` | public | active | — |
| `.`cidr | Calculate IPv4 CIDR subnet range | `.cidr <input>` | public | active | — |
| `.`colorhex | Show random aesthetic hex color | `.colorhex` | public | active | — |
| `.`crc32 | Compute CRC32 checksum | `.crc32 <input>` | public | active | — |
| `.`cron | Explain basic 5-field cron expression | `.cron <input>` | public | active | — |
| `.`csvtojson | Convert simple CSV lines to JSON | `.csvtojson <input>` | public | active | — |
| `.`cuid | Generate collision-resistant ID string | `.cuid` | public | active | — |
| `.`decodeb64 | Base64-decode text | `.decodeb64 <base64>` | public | active | — |
| `.`diff | Compare two strings (.diff str1 \| str2) | `.diff <input>` | public | active | — |
| `.`encodeb64 | Base64-encode text | `.encodeb64 <text>` | public | active | — |
| `.`envcheck | Check runtime env feature flags (safe) | `.envcheck` | public | active | — |
| `.`escapejs | Escape string safely for JS literal | `.escapejs <input>` | public | active | — |
| `.`fromascii | Convert space-separated ASCII codes to text | `.fromascii <input>` | public | active | — |
| `.`fromts | Convert Unix timestamp to readable date | `.fromts <input>` | public | active | — |
| `.`hashid | Identify probable hash algorithm by length | `.hashid <input>` | public | active | — |
| `.`hashmd5 | MD5 hash of text | `.hashmd5 <text>` | public | active | — |
| `.`hashsha256 | SHA-256 hash of text | `.hashsha256 <text>` | public | active | — |
| `.`hellobash | Starter Hello World snippet in BASH | `.hellobash` | public | active | — |
| `.`helloc | Starter Hello World snippet in C | `.helloc` | public | active | — |
| `.`hellocpp | Starter Hello World snippet in CPP | `.hellocpp` | public | active | — |
| `.`hellocsharp | Starter Hello World snippet in CSHARP | `.hellocsharp` | public | active | — |
| `.`hellocss | Starter Hello World snippet in CSS | `.hellocss` | public | active | — |
| `.`hellodart | Starter Hello World snippet in DART | `.hellodart` | public | active | — |
| `.`hellogo | Starter Hello World snippet in GO | `.hellogo` | public | active | — |
| `.`hellohtml | Starter Hello World snippet in HTML | `.hellohtml` | public | active | — |
| `.`hellojava | Starter Hello World snippet in JAVA | `.hellojava` | public | active | — |
| `.`hellojs | Starter Hello World snippet in JS | `.hellojs` | public | active | — |
| `.`hellojson | Starter Hello World snippet in JSON | `.hellojson` | public | active | — |
| `.`hellokotlin | Starter Hello World snippet in KOTLIN | `.hellokotlin` | public | active | — |
| `.`hellophp | Starter Hello World snippet in PHP | `.hellophp` | public | active | — |
| `.`hellopy | Starter Hello World snippet in PY | `.hellopy` | public | active | — |
| `.`helloruby | Starter Hello World snippet in RUBY | `.helloruby` | public | active | — |
| `.`hellorust | Starter Hello World snippet in RUST | `.hellorust` | public | active | — |
| `.`hellosql | Starter Hello World snippet in SQL | `.hellosql` | public | active | — |
| `.`helloswift | Starter Hello World snippet in SWIFT | `.helloswift` | public | active | — |
| `.`hellots | Starter Hello World snippet in TS | `.hellots` | public | active | — |
| `.`helloyaml | Starter Hello World snippet in YAML | `.helloyaml` | public | active | — |
| `.`hexdec | Hex decode to UTF-8 text | `.hexdec <input>` | public | active | — |
| `.`hexenc | Hex encode text | `.hexenc <input>` | public | active | — |
| `.`hextorgb | Convert Hex color to RGB (#00E5FF) | `.hextorgb <input>` | public | active | — |
| `.`hmac | HMAC-SHA256 (.hmac secret message) | `.hmac <input>` | public | active | — |
| `.`htmldec | Unescape HTML entities | `.htmldec <input>` | public | active | — |
| `.`htmlenc | Escape HTML entities | `.htmlenc <input>` | public | active | — |
| `.`httpcode | Lookup HTTP status code meaning | `.httpcode <input>` | public | active | — |
| `.`ipinfo | Validate IPv4/IPv6 address class | `.ipinfo <input>` | public | active | — |
| `.`jsonfmt | Pretty-print JSON input | `.jsonfmt <input>` | public | active | — |
| `.`jsonkeys | Extract top-level keys from JSON object | `.jsonkeys <input>` | public | active | — |
| `.`jsonmin | Minify JSON input | `.jsonmin <input>` | public | active | — |
| `.`jsontocsv | Convert JSON array of objects to CSV | `.jsontocsv <input>` | public | active | — |
| `.`jsonval | Validate JSON syntax | `.jsonval <input>` | public | active | — |
| `.`jwtdec | Decode JWT header & payload (no verify) | `.jwtdec <input>` | public | active | — |
| `.`lorem | Generate placeholder Lorem Ipsum paragraphs | `.lorem` | public | active | — |
| `.`md5 | Compute MD5 hash | `.md5 <input>` | public | active | — |
| `.`mime | Lookup MIME type by file extension | `.mime <input>` | public | active | — |
| `.`morse | Encode text to Morse code | `.morse <input>` | public | active | — |
| `.`morsedec | Decode Morse code to text | `.morsedec <input>` | public | active | — |
| `.`nanoid | Generate compact random ID (default 21 chars) | `.nanoid` | public | active | — |
| `.`nato | Spell text in NATO phonetic alphabet | `.nato <input>` | public | active | — |
| `.`octdec | Decode octal bytes to text | `.octdec <input>` | public | active | — |
| `.`octenc | Convert text to octal bytes | `.octenc <input>` | public | active | — |
| `.`palcoffee | COFFEE 5-color UI palette hex codes | `.palcoffee` | public | active | — |
| `.`palcrimson | CRIMSON 5-color UI palette hex codes | `.palcrimson` | public | active | — |
| `.`palcyberpunk | CYBERPUNK 5-color UI palette hex codes | `.palcyberpunk` | public | active | — |
| `.`palemerald | EMERALD 5-color UI palette hex codes | `.palemerald` | public | active | — |
| `.`palgold | GOLD 5-color UI palette hex codes | `.palgold` | public | active | — |
| `.`palice | ICE 5-color UI palette hex codes | `.palice` | public | active | — |
| `.`palmatrix | MATRIX 5-color UI palette hex codes | `.palmatrix` | public | active | — |
| `.`palmidnight | MIDNIGHT 5-color UI palette hex codes | `.palmidnight` | public | active | — |
| `.`palmono | MONO 5-color UI palette hex codes | `.palmono` | public | active | — |
| `.`palneon | NEON 5-color UI palette hex codes | `.palneon` | public | active | — |
| `.`palnord | NORD 5-color UI palette hex codes | `.palnord` | public | active | — |
| `.`palocean | OCEAN 5-color UI palette hex codes | `.palocean` | public | active | — |
| `.`palpakistan | PAKISTAN 5-color UI palette hex codes | `.palpakistan` | public | active | — |
| `.`palpastel | PASTEL 5-color UI palette hex codes | `.palpastel` | public | active | — |
| `.`palroyal | ROYAL 5-color UI palette hex codes | `.palroyal` | public | active | — |
| `.`palsunset | SUNSET 5-color UI palette hex codes | `.palsunset` | public | active | — |
| `.`passstrength | Evaluate password strength locally (no storage) | `.passstrength <input>` | public | active | — |
| `.`password | Generate strong random password (.password 16) | `.password` | public | active | — |
| `.`pin | Generate secure numeric PIN (.pin 6) | `.pin` | public | active | — |
| `.`regex | Test regex (.regex /pattern/flags text) | `.regex <input>` | public | active | — |
| `.`rgbtohex | Convert RGB to Hex (.rgbtohex 0 229 255) | `.rgbtohex <input>` | public | active | — |
| `.`rgbtohsl | Convert RGB to HSL | `.rgbtohsl <input>` | public | active | — |
| `.`rot13 | Apply ROT13 cipher | `.rot13 <input>` | public | active | — |
| `.`rot47 | Apply ROT47 ASCII cipher | `.rot47 <input>` | public | active | — |
| `.`semver | Compare two semantic versions | `.semver <input>` | public | active | — |
| `.`sha1 | Compute SHA-1 hash | `.sha1 <input>` | public | active | — |
| `.`sha256 | Compute SHA-256 hash | `.sha256 <input>` | public | active | — |
| `.`sha3 | Compute SHA3-256 hash | `.sha3 <input>` | public | active | — |
| `.`sha384 | Compute SHA-384 hash | `.sha384 <input>` | public | active | — |
| `.`sha512 | Compute SHA-512 hash | `.sha512 <input>` | public | active | — |
| `.`timestamp | Show current Unix timestamp (s & ms) | `.timestamp` | public | active | — |
| `.`token | Generate hex API token (.token 32) | `.token` | public | active | — |
| `.`unescapejs | Unescape JSON/JS quoted string | `.unescapejs <input>` | public | active | — |
| `.`urldec | URL percent-decode text | `.urldec <input>` | public | active | — |
| `.`urlenc | URL percent-encode text | `.urlenc <input>` | public | active | — |
| `.`uuid | Generate cryptographically random UUID v4 | `.uuid` | public | active | — |
| `.`valalnum | Check alphanumeric only | `.valalnum <value>` | public | active | — |
| `.`valalpha | Check alphabetic only | `.valalpha <value>` | public | active | — |
| `.`valb64 | Validate Base64 string | `.valb64 <value>` | public | active | — |
| `.`valcard | Luhn checksum validator (test numbers) | `.valcard <value>` | public | active | — |
| `.`valdate | Validate YYYY-MM-DD date | `.valdate <value>` | public | active | — |
| `.`valemail | Validate email format | `.valemail <value>` | public | active | — |
| `.`valhex | Validate Hex color (#RGB/#RRGGBB) | `.valhex <value>` | public | active | — |
| `.`valibanpk | Validate Pakistan IBAN length (24) | `.valibanpk <value>` | public | active | — |
| `.`valip4 | Validate IPv4 address | `.valip4 <value>` | public | active | — |
| `.`valjson | Quick JSON validity check | `.valjson <value>` | public | active | — |
| `.`valmac | Validate MAC address | `.valmac <value>` | public | active | — |
| `.`valnum | Check digits only | `.valnum <value>` | public | active | — |
| `.`valphone | Validate international digits phone | `.valphone <value>` | public | active | — |
| `.`valpkphone | Validate Pakistan mobile number | `.valpkphone <value>` | public | active | — |
| `.`valsemver | Validate semantic version (x.y.z) | `.valsemver <value>` | public | active | — |
| `.`valslug | Validate URL slug format | `.valslug <value>` | public | active | — |
| `.`valstrong | Check if password has upper/lower/num/sym | `.valstrong <value>` | public | active | — |
| `.`valtime | Validate 24h HH:MM time | `.valtime <value>` | public | active | — |
| `.`valurl | Validate HTTP/HTTPS URL | `.valurl <value>` | public | active | — |
| `.`valuuid | Validate UUID v1–v5 format | `.valuuid <value>` | public | active | — |
| `.`vigenere | Vigenere encrypt (.vigenere KEY text) | `.vigenere <input>` | public | active | — |
| `.`vigeneredec | Vigenere decrypt (.vigeneredec KEY text) | `.vigeneredec <input>` | public | active | — |

## Unit Converters (167)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`acre2ha | Acres → Hectares | `.acre2ha <value>` | public | active | — |
| `.`atm2bar | Atmospheres → Bar | `.atm2bar <value>` | public | active | — |
| `.`atm2pa | Atmospheres → Pascals | `.atm2pa <value>` | public | active | — |
| `.`b2kb | Bytes → KB (1024) | `.b2kb <value>` | public | active | — |
| `.`bar2atm | Bar → Atmospheres | `.bar2atm <value>` | public | active | — |
| `.`bar2pa | Bar → Pascals | `.bar2pa <value>` | public | active | — |
| `.`bar2psi | Bar → PSI | `.bar2psi <value>` | public | active | — |
| `.`bin2dec | Binary → Decimal integer | `.bin2dec <binary>` | public | active | — |
| `.`bit2byte | Bits → Bytes | `.bit2byte <value>` | public | active | — |
| `.`btu2j | BTU → Joules | `.btu2j <value>` | public | active | — |
| `.`byte2bit | Bytes → Bits | `.byte2bit <value>` | public | active | — |
| `.`c2f | Celsius → Fahrenheit | `.c2f <value>` | public | active | — |
| `.`c2k | Celsius → Kelvin | `.c2k <value>` | public | active | — |
| `.`cal2j | Calories → Joules | `.cal2j <value>` | public | active | — |
| `.`chain2m | Chains → Meters | `.chain2m <value>` | public | active | — |
| `.`cm2in | Centimeters → Inches | `.cm2in <value>` | public | active | — |
| `.`cm2m | Centimeters → Meters | `.cm2m <value>` | public | active | — |
| `.`cm2mm | Centimeters → Millimeters | `.cm2mm <value>` | public | active | — |
| `.`cup2ml | US Cups → Milliliters | `.cup2ml <value>` | public | active | — |
| `.`day2sec | Days → Seconds | `.day2sec <value>` | public | active | — |
| `.`day2week | Days → Weeks | `.day2week <value>` | public | active | — |
| `.`day2year | Days → Years | `.day2year <value>` | public | active | — |
| `.`dec2bin | Decimal integer → Binary | `.dec2bin <value>` | public | active | — |
| `.`dec2hex | Decimal integer → Hexadecimal | `.dec2hex <value>` | public | active | — |
| `.`dec2oct | Decimal integer → Octal | `.dec2oct <value>` | public | active | — |
| `.`deg2rad | Degrees → Radians | `.deg2rad <value>` | public | active | — |
| `.`f2c | Fahrenheit → Celsius | `.f2c <value>` | public | active | — |
| `.`f2k | Fahrenheit → Kelvin | `.f2k <value>` | public | active | — |
| `.`floz2ml | Fluid ounces → Milliliters | `.floz2ml <value>` | public | active | — |
| `.`fps2mps | Feet per second → Meters per second | `.fps2mps <value>` | public | active | — |
| `.`fromroman | Roman numeral → Integer | `.fromroman <roman>` | public | active | — |
| `.`ft2inch | Feet → Inches | `.ft2inch <value>` | public | active | — |
| `.`ft2km | Feet → Kilometers | `.ft2km <value>` | public | active | — |
| `.`ft2m | Feet → Meters | `.ft2m <value>` | public | active | — |
| `.`ft2mi | Feet → Miles | `.ft2mi <value>` | public | active | — |
| `.`g2mg | Grams → Milligrams | `.g2mg <value>` | public | active | — |
| `.`g2oz | Grams → Ounces | `.g2oz <value>` | public | active | — |
| `.`g2tola | Grams → Tola (gold) | `.g2tola <value>` | public | active | — |
| `.`gal2l | US Gallons → Liters | `.gal2l <value>` | public | active | — |
| `.`gal2qt | US gallons → Quarts | `.gal2qt <value>` | public | active | — |
| `.`gb2mb | GB → MB (1024) | `.gb2mb <value>` | public | active | — |
| `.`gb2tb | GB → TB (1024) | `.gb2tb <value>` | public | active | — |
| `.`ha2acre | Hectares → Acres | `.ha2acre <value>` | public | active | — |
| `.`hex2dec | Hexadecimal → Decimal integer | `.hex2dec <hex>` | public | active | — |
| `.`hp2kw | Horsepower → Kilowatts | `.hp2kw <value>` | public | active | — |
| `.`hr2day | Hours → Days | `.hr2day <value>` | public | active | — |
| `.`hr2week | Hours → Weeks | `.hr2week <value>` | public | active | — |
| `.`in2cm | Inches → Centimeters | `.in2cm <value>` | public | active | — |
| `.`in2mm | Inches → Millimeters | `.in2mm <value>` | public | active | — |
| `.`inch2ft | Inches → Feet | `.inch2ft <value>` | public | active | — |
| `.`j2btu | Joules → BTU | `.j2btu <value>` | public | active | — |
| `.`j2cal | Joules → Calories | `.j2cal <value>` | public | active | — |
| `.`j2kwh | Joules → Kilowatt-hours | `.j2kwh <value>` | public | active | — |
| `.`j2wh | Joules → Watt-hours | `.j2wh <value>` | public | active | — |
| `.`k2c | Kelvin → Celsius | `.k2c <value>` | public | active | — |
| `.`k2f | Kelvin → Fahrenheit | `.k2f <value>` | public | active | — |
| `.`kanal2marla | Kanal (PK) → Marla | `.kanal2marla <value>` | public | active | — |
| `.`kanal2murabba | Kanal → Murabba | `.kanal2murabba <value>` | public | active | — |
| `.`kanal2sqft | Kanal → Square feet | `.kanal2sqft <value>` | public | active | — |
| `.`kb2b | KB → Bytes (1024) | `.kb2b <value>` | public | active | — |
| `.`kb2mb | KB → MB (1024) | `.kb2mb <value>` | public | active | — |
| `.`kbit2kbyte | Kilobits → Kilobytes | `.kbit2kbyte <value>` | public | active | — |
| `.`kbyte2kbit | Kilobytes → Kilobits | `.kbyte2kbit <value>` | public | active | — |
| `.`kcal2kj | Kilocalories → Kilojoules | `.kcal2kj <value>` | public | active | — |
| `.`kg2lb | Kilograms → Pounds | `.kg2lb <value>` | public | active | — |
| `.`kg2st | Kilograms → Stone | `.kg2st <value>` | public | active | — |
| `.`kg2t | Kilograms → Metric Tons | `.kg2t <value>` | public | active | — |
| `.`kj2kcal | Kilojoules → Kilocalories | `.kj2kcal <value>` | public | active | — |
| `.`km2ft | Kilometers → Feet | `.km2ft <value>` | public | active | — |
| `.`km2m | Kilometers → Meters | `.km2m <value>` | public | active | — |
| `.`km2mi | Kilometers → Miles | `.km2mi <value>` | public | active | — |
| `.`km2nm | Kilometers → Nautical Miles | `.km2nm <value>` | public | active | — |
| `.`kmh2knot | Kilometers per hour → Knots | `.kmh2knot <value>` | public | active | — |
| `.`kmh2kt | km/h → Knots | `.kmh2kt <value>` | public | active | — |
| `.`kmh2mph | km/h → mph | `.kmh2mph <value>` | public | active | — |
| `.`kmh2mps | Kilometers per hour → Meters per second | `.kmh2mps <value>` | public | active | — |
| `.`kmh2ms | km/h → m/s | `.kmh2ms <value>` | public | active | — |
| `.`knot2kmh | Knots → Kilometers per hour | `.knot2kmh <value>` | public | active | — |
| `.`kpa2psi | Kilopascals → PSI | `.kpa2psi <value>` | public | active | — |
| `.`kt2kmh | Knots → km/h | `.kt2kmh <value>` | public | active | — |
| `.`kw2hp | Kilowatts → Horsepower | `.kw2hp <value>` | public | active | — |
| `.`kw2mw | Kilowatts → Megawatts | `.kw2mw <value>` | public | active | — |
| `.`kw2w | Kilowatts → Watts | `.kw2w <value>` | public | active | — |
| `.`kwh2j | Kilowatt-hours → Joules | `.kwh2j <value>` | public | active | — |
| `.`l2gal | Liters → US Gallons | `.l2gal <value>` | public | active | — |
| `.`l2m3 | Liters → Cubic meters | `.l2m3 <value>` | public | active | — |
| `.`l2ml | Liters → Milliliters | `.l2ml <value>` | public | active | — |
| `.`l2pt | Liters → Pints | `.l2pt <value>` | public | active | — |
| `.`lb2kg | Pounds → Kilograms | `.lb2kg <value>` | public | active | — |
| `.`m2chain | Meters → Chains | `.m2chain <value>` | public | active | — |
| `.`m2cm | Meters → Centimeters | `.m2cm <value>` | public | active | — |
| `.`m2ft | Meters → Feet | `.m2ft <value>` | public | active | — |
| `.`m2km | Meters → Kilometers | `.m2km <value>` | public | active | — |
| `.`m2mm | Meters → Millimeters | `.m2mm <value>` | public | active | — |
| `.`m2yd | Meters → Yards | `.m2yd <value>` | public | active | — |
| `.`m3l | Cubic meters → Liters | `.m3l <value>` | public | active | — |
| `.`marla2kanal | Marla → Kanal (PK) | `.marla2kanal <value>` | public | active | — |
| `.`marla2sqft | Marla (PK) → Square Feet (272.25) | `.marla2sqft <value>` | public | active | — |
| `.`marla2sqm | Marla → Square meters | `.marla2sqm <value>` | public | active | — |
| `.`mb2gb | MB → GB (1024) | `.mb2gb <value>` | public | active | — |
| `.`mb2kb | MB → KB (1024) | `.mb2kb <value>` | public | active | — |
| `.`mbps2mbs | Mbps → MB/s | `.mbps2mbs <value>` | public | active | — |
| `.`mbs2mbps | MB/s → Mbps | `.mbs2mbps <value>` | public | active | — |
| `.`mg2g | Milligrams → Grams | `.mg2g <value>` | public | active | — |
| `.`mi2ft | Miles → Feet | `.mi2ft <value>` | public | active | — |
| `.`mi2km | Miles → Kilometers | `.mi2km <value>` | public | active | — |
| `.`mi2yd | Miles → Yards | `.mi2yd <value>` | public | active | — |
| `.`min2sec | Minutes → Seconds | `.min2sec <value>` | public | active | — |
| `.`ml2cup | Milliliters → US Cups | `.ml2cup <value>` | public | active | — |
| `.`ml2floz | Milliliters → Fluid ounces | `.ml2floz <value>` | public | active | — |
| `.`ml2l | Milliliters → Liters | `.ml2l <value>` | public | active | — |
| `.`ml2oz | Milliliters → Fluid Oz | `.ml2oz <value>` | public | active | — |
| `.`ml2tbsp | Milliliters → Tablespoons | `.ml2tbsp <value>` | public | active | — |
| `.`ml2tsp | Milliliters → Teaspoons | `.ml2tsp <value>` | public | active | — |
| `.`mm2cm | Millimeters → Centimeters | `.mm2cm <value>` | public | active | — |
| `.`mm2in | Millimeters → Inches | `.mm2in <value>` | public | active | — |
| `.`mm2m | Millimeters → Meters | `.mm2m <value>` | public | active | — |
| `.`mmhg2pa | mmHg → Pascals | `.mmhg2pa <value>` | public | active | — |
| `.`mph2kmh | mph → km/h | `.mph2kmh <value>` | public | active | — |
| `.`mph2mps | Miles per hour → Meters per second | `.mph2mps <value>` | public | active | — |
| `.`mps2fps | Meters per second → Feet per second | `.mps2fps <value>` | public | active | — |
| `.`mps2kmh | Meters per second → Kilometers per hour | `.mps2kmh <value>` | public | active | — |
| `.`mps2mph | Meters per second → Miles per hour | `.mps2mph <value>` | public | active | — |
| `.`ms2kmh | m/s → km/h | `.ms2kmh <value>` | public | active | — |
| `.`ms2sec | Milliseconds → Seconds | `.ms2sec <value>` | public | active | — |
| `.`murabba2kanal | Murabba → Kanal | `.murabba2kanal <value>` | public | active | — |
| `.`mw2kw | Megawatts → Kilowatts | `.mw2kw <value>` | public | active | — |
| `.`nm2km | Nautical Miles → Kilometers | `.nm2km <value>` | public | active | — |
| `.`oct2dec | Octal → Decimal integer | `.oct2dec <octal>` | public | active | — |
| `.`oz2g | Ounces → Grams | `.oz2g <value>` | public | active | — |
| `.`oz2ml | Fluid Oz → Milliliters | `.oz2ml <value>` | public | active | — |
| `.`pa2atm | Pascals → Atmospheres | `.pa2atm <value>` | public | active | — |
| `.`pa2bar | Pascals → Bar | `.pa2bar <value>` | public | active | — |
| `.`pa2mmhg | Pascals → mmHg | `.pa2mmhg <value>` | public | active | — |
| `.`pb2tb | Petabytes → Terabytes | `.pb2tb <value>` | public | active | — |
| `.`psi2bar | PSI → Bar | `.psi2bar <value>` | public | active | — |
| `.`psi2kpa | PSI → Kilopascals | `.psi2kpa <value>` | public | active | — |
| `.`pt2l | Pints → Liters | `.pt2l <value>` | public | active | — |
| `.`qt2gal | Quarts → US gallons | `.qt2gal <value>` | public | active | — |
| `.`rad2deg | Radians → Degrees | `.rad2deg <value>` | public | active | — |
| `.`roman | Integer (1–3999) → Roman numeral | `.roman <value>` | public | active | — |
| `.`sec2day | Seconds → Days | `.sec2day <value>` | public | active | — |
| `.`sec2min | Seconds → Minutes | `.sec2min <value>` | public | active | — |
| `.`sec2ms | Seconds → Milliseconds | `.sec2ms <value>` | public | active | — |
| `.`sqft2kanal | Square feet → Kanal | `.sqft2kanal <value>` | public | active | — |
| `.`sqft2marla | Square Feet → Marla (PK) | `.sqft2marla <value>` | public | active | — |
| `.`sqft2sqm | Square Feet → Square Meters | `.sqft2sqm <value>` | public | active | — |
| `.`sqkm2sqmi | Square km → Square miles | `.sqkm2sqmi <value>` | public | active | — |
| `.`sqm2marla | Square meters → Marla | `.sqm2marla <value>` | public | active | — |
| `.`sqm2sqft | Square Meters → Square Feet | `.sqm2sqft <value>` | public | active | — |
| `.`sqm2sqyd | Square meters → Square yards | `.sqm2sqyd <value>` | public | active | — |
| `.`sqmi2sqkm | Square miles → Square km | `.sqmi2sqkm <value>` | public | active | — |
| `.`sqyd2sqm | Square yards → Square meters | `.sqyd2sqm <value>` | public | active | — |
| `.`st2kg | Stone → Kilograms | `.st2kg <value>` | public | active | — |
| `.`t2kg | Metric Tons → Kilograms | `.t2kg <value>` | public | active | — |
| `.`tb2gb | TB → GB (1024) | `.tb2gb <value>` | public | active | — |
| `.`tb2pb | Terabytes → Petabytes | `.tb2pb <value>` | public | active | — |
| `.`tbsp2ml | Tablespoons → Milliliters | `.tbsp2ml <value>` | public | active | — |
| `.`tola2g | Tola (gold) → Grams | `.tola2g <value>` | public | active | — |
| `.`tsp2ml | Teaspoons → Milliliters | `.tsp2ml <value>` | public | active | — |
| `.`w2kw | Watts → Kilowatts | `.w2kw <value>` | public | active | — |
| `.`week2day | Weeks → Days | `.week2day <value>` | public | active | — |
| `.`week2hr | Weeks → Hours | `.week2hr <value>` | public | active | — |
| `.`wh2j | Watt-hours → Joules | `.wh2j <value>` | public | active | — |
| `.`yd2m | Yards → Meters | `.yd2m <value>` | public | active | — |
| `.`yd2mi | Yards → Miles | `.yd2mi <value>` | public | active | — |
| `.`year2day | Years → Days | `.year2day <value>` | public | active | — |

## Math & Calculators (152)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`abs | Absolute value | `.abs <numbers>` | public | active | — |
| `.`acos | Inverse cosine → degrees | `.acos <numbers>` | public | active | — |
| `.`age | Calculate age from birth year (.age 2000) | `.age <numbers>` | public | active | — |
| `.`areasquare | Area of square (side²) | `.areasquare <number>` | public | active | — |
| `.`asin | Inverse sine → degrees | `.asin <numbers>` | public | active | — |
| `.`atan | Inverse tangent → degrees | `.atan <numbers>` | public | active | — |
| `.`bmi | Body Mass Index (.bmi kg cm) | `.bmi <numbers>` | public | active | — |
| `.`bmr | Mifflin BMR (.bmr kg cm age) | `.bmr <numbers>` | public | active | — |
| `.`breakeven | Break-even units (.breakeven fixed price var) | `.breakeven <numbers>` | public | active | — |
| `.`bytespretty | Format byte count prettily | `.bytespretty <number>` | public | active | — |
| `.`calc | Evaluate math expression safely | `.calc <expr>` | public | active | .math |
| `.`calorieburn | Est. calories burned walking (.calorieburn mins kg) | `.calorieburn <numbers>` | public | active | — |
| `.`cbrt | Cube root | `.cbrt <numbers>` | public | active | — |
| `.`ceil | Round up (ceil) | `.ceil <number>` | public | active | — |
| `.`circle | Circle area & circumference (.circle r) | `.circle <numbers>` | public | active | — |
| `.`collatz | Collatz steps to reach 1 | `.collatz <number>` | public | active | — |
| `.`comb | Combinations C(n, r) | `.comb <numbers>` | public | active | — |
| `.`compound | Compound interest (.compound P r% years) | `.compound <numbers>` | public | active | — |
| `.`cos | Cosine of degrees | `.cos <numbers>` | public | active | — |
| `.`cube | Compute n³ | `.cube <number>` | public | active | — |
| `.`datediff | Days between two YYYY-MM-DD dates | `.datediff 2026-01-01 2026-12-31` | public | active | — |
| `.`day2hr | Days → Hours | `.day2hr <number>` | public | active | — |
| `.`day2min | Days → Minutes | `.day2min <number>` | public | active | — |
| `.`daysuntil | Days remaining until target date | `.daysuntil YYYY-MM-DD` | public | active | — |
| `.`dicepool | Roll N 6-sided dice (.dicepool 5) | `.dicepool <number>` | public | active | — |
| `.`digitcount | Count digits in integer | `.digitcount <number>` | public | active | — |
| `.`digitsum | Sum of digits in integer | `.digitsum <number>` | public | active | — |
| `.`discount | Final price (.discount price pct) | `.discount <numbers>` | public | active | — |
| `.`distance | 2D distance (.distance x1 y1 x2 y2) | `.distance <numbers>` | public | active | — |
| `.`double | Multiply by 2 | `.double <number>` | public | active | — |
| `.`emi | Loan EMI (.emi principal annual% months) | `.emi <numbers>` | public | active | — |
| `.`exp | Compute eⁿ | `.exp <number>` | public | active | — |
| `.`factorial | Factorial (0–170) | `.factorial <numbers>` | public | active | — |
| `.`factors | Find all positive factors of integer | `.factors <numbers>` | public | active | — |
| `.`fib | First N Fibonacci numbers (max 40) | `.fib <numbers>` | public | active | — |
| `.`floor | Round down (floor) | `.floor <number>` | public | active | — |
| `.`fuelcost | Trip fuel cost (.fuelcost km kmPerL pricePerL) | `.fuelcost <numbers>` | public | active | — |
| `.`gcd | Greatest common divisor | `.gcd <numbers>` | public | active | — |
| `.`gst | Calculate 18% GST on amount | `.gst <numbers>` | public | active | — |
| `.`half | Divide by 2 | `.half <number>` | public | active | — |
| `.`hexnum | Nth hexagonal number | `.hexnum <number>` | public | active | — |
| `.`hr2min | Hours → Minutes | `.hr2min <number>` | public | active | — |
| `.`idealweight | Ideal weight range (.idealweight cm) | `.idealweight <numbers>` | public | active | — |
| `.`inheritance | Simple Islamic fixed share guide (.inheritance amt sons daughters) | `.inheritance <numbers>` | public | active | — |
| `.`isarmstrong | Check Armstrong number | `.isarmstrong <number>` | public | active | — |
| `.`iseven | Check even number | `.iseven <number>` | public | active | — |
| `.`isodd | Check odd number | `.isodd <number>` | public | active | — |
| `.`ispalnum | Check numeric palindrome | `.ispalnum <number>` | public | active | — |
| `.`isperfect | Check perfect number | `.isperfect <number>` | public | active | — |
| `.`isprime | Check if integer is prime | `.isprime <numbers>` | public | active | — |
| `.`lcm | Least common multiple | `.lcm <numbers>` | public | active | — |
| `.`ln | Natural logarithm | `.ln <numbers>` | public | active | — |
| `.`loan | Quick loan summary (.loan amt rate% years) | `.loan <numbers>` | public | active | — |
| `.`log10 | Base-10 logarithm | `.log10 <numbers>` | public | active | — |
| `.`log2 | Base-2 logarithm | `.log2 <number>` | public | active | — |
| `.`madd | Add numbers (.madd 10 20 30) | `.madd <numbers>` | public | active | — |
| `.`margin | Profit margin (.margin cost price) | `.margin <numbers>` | public | active | — |
| `.`markup | Markup % (.markup cost price) | `.markup <numbers>` | public | active | — |
| `.`max | Maximum value | `.max <numbers>` | public | active | — |
| `.`mdiv | Divide first by second | `.mdiv <numbers>` | public | active | — |
| `.`mean | Arithmetic average | `.mean <numbers>` | public | active | — |
| `.`median | Median value of list | `.median <numbers>` | public | active | — |
| `.`min | Minimum value | `.min <numbers>` | public | active | — |
| `.`min2hr | Minutes → Hours & Minutes | `.min2hr <number>` | public | active | — |
| `.`mmul | Multiply numbers | `.mmul <numbers>` | public | active | — |
| `.`modeval | Most frequent number(s) | `.modeval <numbers>` | public | active | — |
| `.`msub | Subtract numbers sequentially | `.msub <numbers>` | public | active | — |
| `.`ohm | Ohms law voltage (.ohm amps ohms) | `.ohm <numbers>` | public | active | — |
| `.`pct10 | Calculate 10% of any number | `.pct10 <number>` | public | active | — |
| `.`pct12 | Calculate 12% of any number | `.pct12 <number>` | public | active | — |
| `.`pct15 | Calculate 15% of any number | `.pct15 <number>` | public | active | — |
| `.`pct18 | Calculate 18% of any number | `.pct18 <number>` | public | active | — |
| `.`pct20 | Calculate 20% of any number | `.pct20 <number>` | public | active | — |
| `.`pct25 | Calculate 25% of any number | `.pct25 <number>` | public | active | — |
| `.`pct30 | Calculate 30% of any number | `.pct30 <number>` | public | active | — |
| `.`pct40 | Calculate 40% of any number | `.pct40 <number>` | public | active | — |
| `.`pct5 | Calculate 5% of any number | `.pct5 <number>` | public | active | — |
| `.`pct50 | Calculate 50% of any number | `.pct50 <number>` | public | active | — |
| `.`pct60 | Calculate 60% of any number | `.pct60 <number>` | public | active | — |
| `.`pct70 | Calculate 70% of any number | `.pct70 <number>` | public | active | — |
| `.`pct75 | Calculate 75% of any number | `.pct75 <number>` | public | active | — |
| `.`pct80 | Calculate 80% of any number | `.pct80 <number>` | public | active | — |
| `.`pct90 | Calculate 90% of any number | `.pct90 <number>` | public | active | — |
| `.`pctchange | Percentage change (.pctchange old new) | `.pctchange <numbers>` | public | active | — |
| `.`pctof | X% of Y (.pctof 15 400) | `.pctof <numbers>` | public | active | — |
| `.`pentnum | Nth pentagonal number | `.pentnum <number>` | public | active | — |
| `.`percent | X as % of Y (.percent 25 200) | `.percent <numbers>` | public | active | — |
| `.`perimsquare | Perimeter of square (4×side) | `.perimsquare <number>` | public | active | — |
| `.`perm | Permutations P(n, r) | `.perm <numbers>` | public | active | — |
| `.`pow | Power (.pow base exp) | `.pow <numbers>` | public | active | — |
| `.`primes | List primes up to N (max 500) | `.primes <numbers>` | public | active | — |
| `.`pythag | Hypotenuse (.pythag a b) | `.pythag <numbers>` | public | active | — |
| `.`quadratic | Solve ax²+bx+c=0 (.quadratic a b c) | `.quadratic <numbers>` | public | active | — |
| `.`range | Range (max - min) | `.range <numbers>` | public | active | — |
| `.`recip | Reciprocal 1/n | `.recip <number>` | public | active | — |
| `.`revnum | Reverse digits of integer | `.revnum <number>` | public | active | — |
| `.`roi | Return on Investment (.roi cost gain) | `.roi <numbers>` | public | active | — |
| `.`round | Round to nearest integer | `.round <number>` | public | active | — |
| `.`safecube | Surface area of cube (6×side²) | `.safecube <number>` | public | active | — |
| `.`sec2time | Seconds → HH:MM:SS | `.sec2time <number>` | public | active | — |
| `.`sign | Sign of number (-1/0/+1) | `.sign <number>` | public | active | — |
| `.`simpleint | Simple interest (.simpleint P r% years) | `.simpleint <numbers>` | public | active | — |
| `.`sin | Sine of degrees | `.sin <numbers>` | public | active | — |
| `.`slope | Line slope (.slope x1 y1 x2 y2) | `.slope <numbers>` | public | active | — |
| `.`speedcalc | Average speed (.speedcalc km hours) | `.speedcalc <numbers>` | public | active | — |
| `.`sphere | Sphere volume & surface area (.sphere r) | `.sphere <numbers>` | public | active | — |
| `.`splitbill | Split bill evenly (.splitbill total people) | `.splitbill <numbers>` | public | active | — |
| `.`sqrt | Square root | `.sqrt <numbers>` | public | active | — |
| `.`square | Compute n² | `.square <number>` | public | active | — |
| `.`stdev | Standard deviation (population) | `.stdev <numbers>` | public | active | — |
| `.`sum | Sum of numbers | `.sum <numbers>` | public | active | — |
| `.`table10 | Multiplication table of 10 (1 to 12) | `.table10` | public | active | — |
| `.`table11 | Multiplication table of 11 (1 to 12) | `.table11` | public | active | — |
| `.`table12 | Multiplication table of 12 (1 to 12) | `.table12` | public | active | — |
| `.`table13 | Multiplication table of 13 (1 to 12) | `.table13` | public | active | — |
| `.`table14 | Multiplication table of 14 (1 to 12) | `.table14` | public | active | — |
| `.`table15 | Multiplication table of 15 (1 to 12) | `.table15` | public | active | — |
| `.`table16 | Multiplication table of 16 (1 to 12) | `.table16` | public | active | — |
| `.`table17 | Multiplication table of 17 (1 to 12) | `.table17` | public | active | — |
| `.`table18 | Multiplication table of 18 (1 to 12) | `.table18` | public | active | — |
| `.`table19 | Multiplication table of 19 (1 to 12) | `.table19` | public | active | — |
| `.`table2 | Multiplication table of 2 (1 to 12) | `.table2` | public | active | — |
| `.`table20 | Multiplication table of 20 (1 to 12) | `.table20` | public | active | — |
| `.`table21 | Multiplication table of 21 (1 to 12) | `.table21` | public | active | — |
| `.`table22 | Multiplication table of 22 (1 to 12) | `.table22` | public | active | — |
| `.`table23 | Multiplication table of 23 (1 to 12) | `.table23` | public | active | — |
| `.`table24 | Multiplication table of 24 (1 to 12) | `.table24` | public | active | — |
| `.`table25 | Multiplication table of 25 (1 to 12) | `.table25` | public | active | — |
| `.`table3 | Multiplication table of 3 (1 to 12) | `.table3` | public | active | — |
| `.`table4 | Multiplication table of 4 (1 to 12) | `.table4` | public | active | — |
| `.`table5 | Multiplication table of 5 (1 to 12) | `.table5` | public | active | — |
| `.`table6 | Multiplication table of 6 (1 to 12) | `.table6` | public | active | — |
| `.`table7 | Multiplication table of 7 (1 to 12) | `.table7` | public | active | — |
| `.`table8 | Multiplication table of 8 (1 to 12) | `.table8` | public | active | — |
| `.`table9 | Multiplication table of 9 (1 to 12) | `.table9` | public | active | — |
| `.`tan | Tangent of degrees | `.tan <numbers>` | public | active | — |
| `.`tax | Add tax (.tax amount tax%) | `.tax <numbers>` | public | active | — |
| `.`tdee | Daily calories (.tdee bmr factor) | `.tdee <numbers>` | public | active | — |
| `.`tip | Tip split (.tip bill tip% people) | `.tip <numbers>` | public | active | — |
| `.`tofixed2 | Format to 2 decimal places | `.tofixed2 <number>` | public | active | — |
| `.`tofixed4 | Format to 4 decimal places | `.tofixed4 <number>` | public | active | — |
| `.`tosci | Scientific notation | `.tosci <number>` | public | active | — |
| `.`triangle | Triangle area (.triangle base height) | `.triangle <numbers>` | public | active | — |
| `.`trianglenum | Nth triangular number n(n+1)/2 | `.trianglenum <number>` | public | active | — |
| `.`variance | Population variance | `.variance <numbers>` | public | active | — |
| `.`volcube | Volume of cube (side³) | `.volcube <number>` | public | active | — |
| `.`waterintake | Daily water target (.waterintake kg) | `.waterintake <numbers>` | public | active | — |
| `.`watt | Electric power (.watt volts amps) | `.watt <numbers>` | public | active | — |
| `.`wk2day | Weeks → Days | `.wk2day <number>` | public | active | — |
| `.`yr2day | Years → Days (approx) | `.yr2day <number>` | public | active | — |
| `.`yr2hr | Years → Hours (approx) | `.yr2hr <number>` | public | active | — |
| `.`zakat | Zakat 2.5% calculator (.zakat totalWealth) | `.zakat <numbers>` | public | active | — |

## Education & Info (133)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`acronym | Build acronym from phrase | `.acronym` | public | active | — |
| `.`anagram | Check if two words are anagrams (.anagram listen \| silent) | `.anagram` | public | active | — |
| `.`asciichart | Printable ASCII ranges guide | `.asciichart` | public | active | — |
| `.`calendar | Show current month text calendar | `.calendar` | public | active | — |
| `.`capital | Capital lookup (.capital pakistan) | `.capital` | public | active | — |
| `.`charcount | Count exact characters in text | `.charcount` | public | active | — |
| `.`chemformula | Common chemical formulas | `.chemformula` | public | active | — |
| `.`constabs | Scientific constant: Absolute zero | `.constabs` | public | active | — |
| `.`constatm | Scientific constant: Standard atmosphere | `.constatm` | public | active | — |
| `.`constau | Scientific constant: Astronomical Unit (AU) | `.constau` | public | active | — |
| `.`constbigg | Scientific constant: Gravitational constant (G) | `.constbigG` | public | active | — |
| `.`constc | Scientific constant: Speed of light (c) | `.constc` | public | active | — |
| `.`conste | Scientific constant: Euler number (e) | `.conste` | public | active | — |
| `.`constellation | Famous constellations guide | `.constellation` | public | active | — |
| `.`consteps | Scientific constant: Vacuum permittivity (ε₀) | `.consteps` | public | active | — |
| `.`constg | Scientific constant: Earth gravity (g) | `.constg` | public | active | — |
| `.`consth | Scientific constant: Planck constant (h) | `.consth` | public | active | — |
| `.`constk | Scientific constant: Boltzmann constant (k) | `.constk` | public | active | — |
| `.`constly | Scientific constant: Light-year | `.constly` | public | active | — |
| `.`constme | Scientific constant: Electron mass (mₑ) | `.constme` | public | active | — |
| `.`constmp | Scientific constant: Proton mass (mₚ) | `.constmp` | public | active | — |
| `.`constmu | Scientific constant: Vacuum permeability (μ₀) | `.constmu` | public | active | — |
| `.`constna | Scientific constant: Avogadro constant (Nₐ) | `.constna` | public | active | — |
| `.`constphi | Scientific constant: Golden ratio (φ) | `.constphi` | public | active | — |
| `.`constpi | Scientific constant: Pi (π) | `.constpi` | public | active | — |
| `.`constqe | Scientific constant: Elementary charge (e) | `.constqe` | public | active | — |
| `.`constr | Scientific constant: Gas constant (R) | `.constr` | public | active | — |
| `.`constsound | Scientific constant: Speed of sound (air 20°C) | `.constsound` | public | active | — |
| `.`country | Quick country info (.country pakistan) | `.country` | public | active | — |
| `.`cssprop | Modern CSS layout essentials | `.cssprop` | public | active | — |
| `.`currency | Currency code lookup (.currency pakistan) | `.currency` | public | active | — |
| `.`dayofweek | Find day of week for YYYY-MM-DD | `.dayofweek` | public | active | — |
| `.`define | Look up English word definition | `.define <word>` | public | active | — |
| `.`dialcode | Phone dial code lookup (.dialcode pakistan) | `.dialcode` | public | active | — |
| `.`distabbottabad | Pakistan district profile: Abbottabad | `.distabbottabad` | public | active | — |
| `.`distbahawalpur | Pakistan district profile: Bahawalpur | `.distbahawalpur` | public | active | — |
| `.`distchagai | Pakistan district profile: Chagai | `.distchagai` | public | active | — |
| `.`distdera | Pakistan district profile: D.G. Khan | `.distdera` | public | active | — |
| `.`distfaisalabad | Pakistan district profile: Faisalabad | `.distfaisalabad` | public | active | — |
| `.`distgilgit | Pakistan district profile: Gilgit | `.distgilgit` | public | active | — |
| `.`distgujranwala | Pakistan district profile: Gujranwala | `.distgujranwala` | public | active | — |
| `.`distgwadar | Pakistan district profile: Gwadar | `.distgwadar` | public | active | — |
| `.`disthunza | Pakistan district profile: Hunza | `.disthunza` | public | active | — |
| `.`disthyderabad | Pakistan district profile: Hyderabad | `.disthyderabad` | public | active | — |
| `.`distislamabad | Pakistan district profile: Islamabad | `.distislamabad` | public | active | — |
| `.`distjhelum | Pakistan district profile: Jhelum | `.distjhelum` | public | active | — |
| `.`distkarachi | Pakistan district profile: Karachi | `.distkarachi` | public | active | — |
| `.`distkasur | Pakistan district profile: Kasur | `.distkasur` | public | active | — |
| `.`distlahore | Pakistan district profile: Lahore | `.distlahore` | public | active | — |
| `.`distlarkana | Pakistan district profile: Larkana | `.distlarkana` | public | active | — |
| `.`distmardan | Pakistan district profile: Mardan | `.distmardan` | public | active | — |
| `.`distmirpur | Pakistan district profile: Mirpur | `.distmirpur` | public | active | — |
| `.`distmultan | Pakistan district profile: Multan | `.distmultan` | public | active | — |
| `.`distmuzaffarabad | Pakistan district profile: Muzaffarabad | `.distmuzaffarabad` | public | active | — |
| `.`distokara | Pakistan district profile: Okara | `.distokara` | public | active | — |
| `.`distpeshawar | Pakistan district profile: Peshawar | `.distpeshawar` | public | active | — |
| `.`distquetta | Pakistan district profile: Quetta | `.distquetta` | public | active | — |
| `.`distrawalpindi | Pakistan district profile: Rawalpindi | `.distrawalpindi` | public | active | — |
| `.`distsahiwal | Pakistan district profile: Sahiwal | `.distsahiwal` | public | active | — |
| `.`distsargodha | Pakistan district profile: Sargodha | `.distsargodha` | public | active | — |
| `.`distsialkot | Pakistan district profile: Sialkot | `.distsialkot` | public | active | — |
| `.`distskardu | Pakistan district profile: Skardu | `.distskardu` | public | active | — |
| `.`distsukkur | Pakistan district profile: Sukkur | `.distsukkur` | public | active | — |
| `.`distswat | Pakistan district profile: Swat | `.distswat` | public | active | — |
| `.`dnsinfo | Explain common DNS record types | `.dnsinfo` | public | active | — |
| `.`dockercmd | Common Docker commands | `.dockercmd` | public | active | — |
| `.`element | Periodic table lookup (.element au) | `.element` | public | active | — |
| `.`flashcard | Random computer science flashcard | `.flashcard` | public | active | — |
| `.`frequency | Show top character frequencies | `.frequency` | public | active | — |
| `.`gitcmd | Useful Git command cheat sheet | `.gitcmd` | public | active | — |
| `.`hijri | Show current approximate Hijri date | `.hijri` | public | active | — |
| `.`htmltag | Essential HTML5 semantic tags | `.htmltag` | public | active | — |
| `.`httpheader | Common HTTP headers reference | `.httpheader` | public | active | — |
| `.`idiom | Random English idiom & meaning | `.idiom` | public | active | — |
| `.`isogram | Check if word has no repeating letters | `.isogram` | public | active | — |
| `.`jstip | JavaScript pro tips | `.jstip` | public | active | — |
| `.`keyshortcut | Handy editor shortcuts | `.keyshortcut` | public | active | — |
| `.`leapyear | Check if a year is a leap year | `.leapyear` | public | active | — |
| `.`linuxcmd | Essential Linux/Termux commands | `.linuxcmd` | public | active | — |
| `.`mathformula | Essential math formulas | `.mathformula` | public | active | — |
| `.`moonphase | Approximate current moon phase | `.moonphase` | public | active | — |
| `.`morsechart | A–Z Morse code quick chart | `.morsechart` | public | active | — |
| `.`pakcities | Lookup Pakistani city info (.pakcities lahore) | `.pakcities` | public | active | — |
| `.`pakholiday | Major Pakistan national holidays | `.pakholiday` | public | active | — |
| `.`pakinfo | Overview of Pakistan facts | `.pakinfo` | public | active | — |
| `.`pakpostal | Quick Pakistan postal code lookup | `.pakpostal` | public | active | — |
| `.`palindrome | Check if text is a palindrome | `.palindrome` | public | active | — |
| `.`pangram | Check if text contains all 26 letters | `.pangram` | public | active | — |
| `.`physicsformula | Essential physics formulas | `.physicsformula` | public | active | — |
| `.`planet | Solar system planet info (.planet mars) | `.planet` | public | active | — |
| `.`pomodoro | Classic Pomodoro technique guide | `.pomodoro` | public | active | — |
| `.`portinfo | Common TCP/UDP network ports | `.portinfo` | public | active | — |
| `.`proverb | Classic world proverb | `.proverb` | public | active | — |
| `.`pytip | Python pro tips | `.pytip` | public | active | — |
| `.`readtime | Estimate reading time (200 wpm) | `.readtime` | public | active | — |
| `.`regexref | Quick Regex syntax guide | `.regexref` | public | active | — |
| `.`romaninfo | Roman numeral values guide | `.romaninfo` | public | active | — |
| `.`sqlcmd | Essential SQL cheat sheet | `.sqlcmd` | public | active | — |
| `.`studyplan | Simple 4-block study plan | `.studyplan` | public | active | — |
| `.`time | Current local bot time | `.time` | public | active | — |
| `.`timebeijing | Live current time in Beijing | `.timebeijing` | public | active | — |
| `.`timeberlin | Live current time in Berlin | `.timeberlin` | public | active | — |
| `.`timecairo | Live current time in Cairo | `.timecairo` | public | active | — |
| `.`timechicago | Live current time in Chicago | `.timechicago` | public | active | — |
| `.`timedelhi | Live current time in New Delhi | `.timedelhi` | public | active | — |
| `.`timedhaka | Live current time in Dhaka | `.timedhaka` | public | active | — |
| `.`timedubai | Live current time in Dubai | `.timedubai` | public | active | — |
| `.`timeislamabad | Live current time in Islamabad | `.timeislamabad` | public | active | — |
| `.`timeistanbul | Live current time in Istanbul | `.timeistanbul` | public | active | — |
| `.`timekabul | Live current time in Kabul | `.timekabul` | public | active | — |
| `.`timekarachi | Live current time in Karachi | `.timekarachi` | public | active | — |
| `.`timekl | Live current time in Kuala Lumpur | `.timekl` | public | active | — |
| `.`timela | Live current time in Los Angeles | `.timela` | public | active | — |
| `.`timelahore | Live current time in Lahore | `.timelahore` | public | active | — |
| `.`timelondon | Live current time in London | `.timelondon` | public | active | — |
| `.`timemakkah | Live current time in Makkah | `.timemakkah` | public | active | — |
| `.`timenyc | Live current time in New York | `.timenyc` | public | active | — |
| `.`timeparis | Live current time in Paris | `.timeparis` | public | active | — |
| `.`timeriyadh | Live current time in Riyadh | `.timeriyadh` | public | active | — |
| `.`timeseoul | Live current time in Seoul | `.timeseoul` | public | active | — |
| `.`timesingapore | Live current time in Singapore | `.timesingapore` | public | active | — |
| `.`timesydney | Live current time in Sydney | `.timesydney` | public | active | — |
| `.`timetehran | Live current time in Tehran | `.timetehran` | public | active | — |
| `.`timetokyo | Live current time in Tokyo | `.timetokyo` | public | active | — |
| `.`timetoronto | Live current time in Toronto | `.timetoronto` | public | active | — |
| `.`timezone | Show configured timezone | `.timezone` | public | active | — |
| `.`unitlist | Show supported converter units | `.unitlist` | public | active | — |
| `.`vocab | Random high-value English word | `.vocab` | public | active | — |
| `.`weather | Get live weather for any city (wttr.in) | `.weather <city>` | public | active | — |
| `.`weeknum | Show current ISO week number | `.weeknum` | public | active | — |
| `.`wiki | Fetch concise Wikipedia summary | `.wiki <topic>` | public | active | — |
| `.`wordcount | Count words, chars, lines & sentences | `.wordcount` | public | active | — |
| `.`worldtime | Current time in major world cities | `.worldtime` | public | active | — |

## Islamic & Urdu (85)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`asmaulhusna | Random Name of Allah with meaning | `.asmaulhusna` | public | active | — |
| `.`ayat | Random Quranic ayah reminder | `.ayat` | public | active | — |
| `.`bismillah | Bismillah calligraphy & meaning | `.bismillah` | public | active | — |
| `.`dhikr | Random daily dhikr reminder | `.dhikr` | public | active | — |
| `.`duadifficulty | Dua for ease in hardship | `.duadifficulty` | public | active | — |
| `.`duaeat | Dua before eating | `.duaeat` | public | active | — |
| `.`duaeven | Evening remembrance dua | `.duaeven` | public | active | — |
| `.`duaforgiveness | Sayyid-ul-Istighfar summary | `.duaforgiveness` | public | active | — |
| `.`duaftereat | Dua after eating | `.duaftereat` | public | active | — |
| `.`duagratitude | Dua for gratitude | `.duagratitude` | public | active | — |
| `.`duagrief | Dua against anxiety & grief | `.duagrief` | public | active | — |
| `.`duahealth | Dua for health & wellbeing | `.duahealth` | public | active | — |
| `.`duahome | Dua when leaving home | `.duahome` | public | active | — |
| `.`duajourney | Safe journey wish & dua | `.duajourney` | public | active | — |
| `.`duaknowledge | Dua for clarity & ease in speaking | `.duaknowledge` | public | active | — |
| `.`duamarriage | Dua for righteous spouse & family | `.duamarriage` | public | active | — |
| `.`duamorn | Morning remembrance dua | `.duamorn` | public | active | — |
| `.`duamosque | Dua entering the mosque | `.duamosque` | public | active | — |
| `.`duanight | Ayat reminder for night peace | `.duanight` | public | active | — |
| `.`duaparents | Dua for parents | `.duaparents` | public | active | — |
| `.`duapatience | Dua for patience (sabr) | `.duapatience` | public | active | — |
| `.`duaprotection | Dua for protection | `.duaprotection` | public | active | — |
| `.`duarain | Dua when it rains | `.duarain` | public | active | — |
| `.`duarizq | Dua for halal rizq | `.duarizq` | public | active | — |
| `.`duasafehome | Dua returning home safely | `.duasafehome` | public | active | — |
| `.`duasickness | Dua for the sick | `.duasickness` | public | active | — |
| `.`duasleep | Dua before sleeping | `.duasleep` | public | active | — |
| `.`duastudy | Dua for knowledge & study | `.duastudy` | public | active | — |
| `.`duathunder | Dua hearing thunder | `.duathunder` | public | active | — |
| `.`duatravel | Dua for traveling | `.duatravel` | public | active | — |
| `.`duawaking | Dua upon waking up | `.duawaking` | public | active | — |
| `.`duawudu | Dua after wudu | `.duawudu` | public | active | — |
| `.`eidwish | Premium Eid greeting card | `.eidwish` | public | active | — |
| `.`faiz | Faiz Ahmed Faiz couplet | `.faiz` | public | active | — |
| `.`ghalib | Mirza Ghalib couplet | `.ghalib` | public | active | — |
| `.`ghazal | Romantic Roman Urdu ghazal lines | `.ghazal` | public | active | — |
| `.`hadith | Random authentic hadith reminder | `.hadith` | public | active | — |
| `.`iqbal | Allama Iqbal poetry couplet | `.iqbal` | public | active | — |
| `.`islamicquote | Inspiring Islamic wisdom quote | `.islamicquote` | public | active | — |
| `.`jummah | Friday (Jummah) Sunnah checklist | `.jummah` | public | active | — |
| `.`kalma | Six Kalimas quick reference | `.kalma` | public | active | — |
| `.`namaztimes | Fetch live prayer times (.namaztimes Lahore) | `.namaztimes` | public | active | — |
| `.`nikahwish | Nikah & wedding Mubarak message | `.nikahwish` | public | active | — |
| `.`pakwish | Pakistan patriotic message | `.pakwish` | public | active | — |
| `.`phbye | Phrasebook: "Goodbye" | `.phbye` | public | active | — |
| `.`phcare | Phrasebook: "Take care" | `.phcare` | public | active | — |
| `.`phchai | Phrasebook: "Want some tea?" | `.phchai` | public | active | — |
| `.`phcongrats | Phrasebook: "Congratulations" | `.phcongrats` | public | active | — |
| `.`phdontknow | Phrasebook: "I do not know" | `.phdontknow` | public | active | — |
| `.`phfine | Phrasebook: "I am fine" | `.phfine` | public | active | — |
| `.`phfood | Phrasebook: "Have you eaten?" | `.phfood` | public | active | — |
| `.`phgood | Phrasebook: "Very good" | `.phgood` | public | active | — |
| `.`phhello | Phrasebook: "Hello / Peace" | `.phhello` | public | active | — |
| `.`phhelp | Phrasebook: "Can you help me?" | `.phhelp` | public | active | — |
| `.`phhow | Phrasebook: "How are you?" | `.phhow` | public | active | — |
| `.`phluck | Phrasebook: "Good luck" | `.phluck` | public | active | — |
| `.`phmorning | Phrasebook: "Good morning" | `.phmorning` | public | active | — |
| `.`phname | Phrasebook: "What is your name?" | `.phname` | public | active | — |
| `.`phnight | Phrasebook: "Good night" | `.phnight` | public | active | — |
| `.`phno | Phrasebook: "No" | `.phno` | public | active | — |
| `.`phplease | Phrasebook: "Please" | `.phplease` | public | active | — |
| `.`phpray | Phrasebook: "Remember me in prayers" | `.phpray` | public | active | — |
| `.`phprice | Phrasebook: "How much is this?" | `.phprice` | public | active | — |
| `.`phsafe | Phrasebook: "Have a safe trip" | `.phsafe` | public | active | — |
| `.`phsoon | Phrasebook: "See you soon" | `.phsoon` | public | active | — |
| `.`phsorry | Phrasebook: "I am sorry" | `.phsorry` | public | active | — |
| `.`phthanks | Phrasebook: "Thank you" | `.phthanks` | public | active | — |
| `.`phunderstand | Phrasebook: "I understand" | `.phunderstand` | public | active | — |
| `.`phwait | Phrasebook: "Please wait" | `.phwait` | public | active | — |
| `.`phwater | Phrasebook: "Give me water please" | `.phwater` | public | active | — |
| `.`phwelcome | Phrasebook: "You are welcome" | `.phwelcome` | public | active | — |
| `.`phwhen | Phrasebook: "When are you coming?" | `.phwhen` | public | active | — |
| `.`phwhere | Phrasebook: "Where are you?" | `.phwhere` | public | active | — |
| `.`phyes | Phrasebook: "Yes" | `.phyes` | public | active | — |
| `.`pillars | Five Pillars of Islam | `.pillars` | public | active | — |
| `.`qibla | Calculate Qibla bearing from lat lon | `.qibla` | public | active | — |
| `.`ramadan | Ramadan reflection reminder | `.ramadan` | public | active | — |
| `.`romanurduquote | Inspirational Roman Urdu quote | `.romanurduquote` | public | active | — |
| `.`salam | Islamic greeting card | `.salam` | public | active | — |
| `.`sher | Random 2-line Roman Urdu sher | `.sher` | public | active | — |
| `.`surahinfo | Lookup Surah info (e.g. .surahinfo 1) | `.surahinfo` | public | active | — |
| `.`tasbeeh | Increment personal digital tasbeeh | `.tasbeeh` | public | active | — |
| `.`urdupoetry | Random classic Urdu poetry couplet | `.urdupoetry` | public | active | — |
| `.`urduproverb | Classic Urdu/Desi proverb | `.urduproverb` | public | active | — |
| `.`urduquote | Meaningful Urdu quote | `.urduquote` | public | active | — |

## Entertainment (120)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`advice | Practical random advice | `.advice` | public | active | — |
| `.`affirm | Positive affirmation | `.affirm` | public | active | — |
| `.`anniversary | Anniversary wish card | `.anniversary` | public | active | — |
| `.`attitude | Confident clean attitude line | `.attitude` | public | active | — |
| `.`battle | Playful text battle (.battle A \| B) | `.battle` | public | active | — |
| `.`bio | Cool WhatsApp bio ideas | `.bio` | public | active | — |
| `.`birthday | Happy birthday wish card | `.birthday` | public | active | — |
| `.`brainscore | Daily brain energy meter | `.brainscore` | public | active | — |
| `.`brandname | Generate startup/brand name idea | `.brandname` | public | active | — |
| `.`caption | Social media post caption | `.caption` | public | active | — |
| `.`choose | Pick randomly (.choose Biryani \| Karahi \| Pizza) | `.choose` | public | active | — |
| `.`codingquote | Programmer wisdom | `.codingquote` | public | active | — |
| `.`compliment | Kind genuine compliment | `.compliment` | public | active | — |
| `.`congrats | Congratulations card | `.congrats` | public | active | — |
| `.`dadjoke | Classic dad joke | `.dadjoke` | public | active | — |
| `.`dare | Fun safe dare challenge | `.dare` | public | active | — |
| `.`decide | Coin-style decision maker | `.decide` | public | active | — |
| `.`desijoke | Light Desi/Pakistani humor | `.desijoke` | public | active | — |
| `.`eightball | Magic 8-Ball answer | `.eightball` | public | active | — |
| `.`emojiart | Curated art emoji combo pack | `.emojiart` | public | active | — |
| `.`emojicool | Curated cool emoji combo pack | `.emojicool` | public | active | — |
| `.`emojifire | Curated fire emoji combo pack | `.emojifire` | public | active | — |
| `.`emojifitness | Curated fitness emoji combo pack | `.emojifitness` | public | active | — |
| `.`emojifood | Curated food emoji combo pack | `.emojifood` | public | active | — |
| `.`emojigaming | Curated gaming emoji combo pack | `.emojigaming` | public | active | — |
| `.`emojihappy | Curated happy emoji combo pack | `.emojihappy` | public | active | — |
| `.`emojiislamic | Curated islamic emoji combo pack | `.emojiislamic` | public | active | — |
| `.`emojilove | Curated love emoji combo pack | `.emojilove` | public | active | — |
| `.`emojimoney | Curated money emoji combo pack | `.emojimoney` | public | active | — |
| `.`emojimusic | Curated music emoji combo pack | `.emojimusic` | public | active | — |
| `.`emojinature | Curated nature emoji combo pack | `.emojinature` | public | active | — |
| `.`emojinight | Curated night emoji combo pack | `.emojinight` | public | active | — |
| `.`emojipakistan | Curated pakistan emoji combo pack | `.emojipakistan` | public | active | — |
| `.`emojisad | Curated sad emoji combo pack | `.emojisad` | public | active | — |
| `.`emojistar | Curated star emoji combo pack | `.emojistar` | public | active | — |
| `.`emojistudy | Curated study emoji combo pack | `.emojistudy` | public | active | — |
| `.`emojitech | Curated tech emoji combo pack | `.emojitech` | public | active | — |
| `.`emojitravel | Curated travel emoji combo pack | `.emojitravel` | public | active | — |
| `.`emojiweather | Curated weather emoji combo pack | `.emojiweather` | public | active | — |
| `.`excuse | Playful harmless excuse generator | `.excuse` | public | active | — |
| `.`fact | Interesting general fact | `.fact` | public | active | — |
| `.`flirt | Light respectful compliment | `.flirt` | public | active | — |
| `.`fortune | Fortune cookie message | `.fortune` | public | active | — |
| `.`friendpercent | Fun friendship % meter | `.friendpercent` | public | active | — |
| `.`friendship | Friendship quote | `.friendship` | public | active | — |
| `.`funny | Quick one-liner laugh | `.funny` | public | active | — |
| `.`gamertag | Generate stylish gamer tag | `.gamertag` | public | active | — |
| `.`goodmorning | Premium morning greeting | `.goodmorning` | public | active | — |
| `.`goodnight | Premium night greeting | `.goodnight` | public | active | — |
| `.`hashtag | Generate topic hashtags | `.hashtag` | public | active | — |
| `.`histfact | Quick history fact | `.histfact` | public | active | — |
| `.`horoscope | Fun fictional mini-horoscope | `.horoscope` | public | active | — |
| `.`icebreaker | Fun intro question | `.icebreaker` | public | active | — |
| `.`iqtest | Playful IQ joke meter | `.iqtest` | public | active | — |
| `.`joke | Random clean joke | `.joke` | public | active | — |
| `.`life | Life wisdom line | `.life` | public | active | — |
| `.`love | Warm love quote | `.love` | public | active | — |
| `.`lovepercent | Fun love % calculator | `.lovepercent` | public | active | — |
| `.`loyalty | Playful loyalty score | `.loyalty` | public | active | — |
| `.`luckycolor | Random lucky color today | `.luckycolor` | public | active | — |
| `.`luckynum | Generate your lucky number (1–100) | `.luckynum` | public | active | — |
| `.`mood | Random mood vibe checker | `.mood` | public | active | — |
| `.`motivation | Daily motivation boost | `.motivation` | public | active | — |
| `.`nhie | Never Have I Ever prompt | `.nhie` | public | active | — |
| `.`nickname | Generate fun nickname | `.nickname` | public | active | — |
| `.`pakfact | Proud Pakistan fact | `.pakfact` | public | active | — |
| `.`pickup | Cheesy clean pickup line | `.pickup` | public | active | — |
| `.`pjoke | Punny joke | `.pjoke` | public | active | — |
| `.`quote | Inspiring daily quote | `.quote` | public | active | — |
| `.`randadj | Random positive adjective | `.randadj` | public | active | — |
| `.`randbin | Random 8-bit binary string | `.randbin` | public | active | — |
| `.`randbyte | Random byte (0–255) | `.randbyte` | public | active | — |
| `.`randcard | Draw a playing card | `.randcard` | public | active | — |
| `.`randcitypk | Random Pakistani city | `.randcitypk` | public | active | — |
| `.`randcolor | Random color name | `.randcolor` | public | active | — |
| `.`randcoord | Random lat/lon coordinates | `.randcoord` | public | active | — |
| `.`randcountry | Random country from directory | `.randcountry` | public | active | — |
| `.`randdate | Random date in 2026 | `.randdate` | public | active | — |
| `.`randday | Random day of week | `.randday` | public | active | — |
| `.`randdrink | Random refreshing drink | `.randdrink` | public | active | — |
| `.`randelement | Random chemical element | `.randelement` | public | active | — |
| `.`randemoji | Random emoji trio | `.randemoji` | public | active | — |
| `.`randfoodpk | Random Pakistani dish suggestion | `.randfoodpk` | public | active | — |
| `.`randgoal | Random micro-goal for today | `.randgoal` | public | active | — |
| `.`randhex | Random 16-char hex string | `.randhex` | public | active | — |
| `.`randletter | Random A–Z letter | `.randletter` | public | active | — |
| `.`randmonth | Random month of year | `.randmonth` | public | active | — |
| `.`randmoviegenre | Random movie genre | `.randmoviegenre` | public | active | — |
| `.`randpct | Random percentage (0–100%) | `.randpct` | public | active | — |
| `.`randplanet | Random solar system planet | `.randplanet` | public | active | — |
| `.`randseason | Random season | `.randseason` | public | active | — |
| `.`randtime | Random 24h time | `.randtime` | public | active | — |
| `.`randverb | Random action verb | `.randverb` | public | active | — |
| `.`randvowel | Random vowel | `.randvowel` | public | active | — |
| `.`rank | Playful ranking card | `.rank` | public | active | — |
| `.`rate | Rate anything out of 10 | `.rate` | public | active | — |
| `.`riddle | Brain-teasing riddle | `.riddle` | public | active | — |
| `.`roast | Friendly playful roast | `.roast` | public | active | — |
| `.`sad | Comforting reflective line | `.sad` | public | active | — |
| `.`sciencefact | Fun science fact | `.sciencefact` | public | active | — |
| `.`ship | Fun compatibility meter (.ship Ali \| Sara) | `.ship` | public | active | — |
| `.`shoutout | Premium shoutout message | `.shoutout` | public | active | — |
| `.`sorry | Clean sincere apology note | `.sorry` | public | active | — |
| `.`spacefact | Amazing astronomy fact | `.spacefact` | public | active | — |
| `.`statusline | Short status caption ideas | `.statusline` | public | active | — |
| `.`stoic | Stoic philosophy quote | `.stoic` | public | active | — |
| `.`storystarter | Creative writing prompt | `.storystarter` | public | active | — |
| `.`success | Success mindset quote | `.success` | public | active | — |
| `.`teamname | Generate creative team name | `.teamname` | public | active | — |
| `.`techfact | Cool technology fact | `.techfact` | public | active | — |
| `.`techjoke | Developer humor | `.techjoke` | public | active | — |
| `.`topic | Group conversation starter | `.topic` | public | active | — |
| `.`truth | Truth game prompt | `.truth` | public | active | — |
| `.`urdujoke | Roman Urdu comedy line | `.urdujoke` | public | active | — |
| `.`username | Generate cool username ideas | `.username` | public | active | — |
| `.`vibe | Instant vibe check | `.vibe` | public | active | — |
| `.`wisdom | Timeless wisdom note | `.wisdom` | public | active | — |
| `.`wyr | Would You Rather question | `.wyr` | public | active | — |
| `.`yesno | Quick Yes / No / Maybe oracle | `.yesno` | public | active | — |
| `.`zodiac | Lookup zodiac sign trait | `.zodiac` | public | active | — |

## Games (33)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`answer | Answer active trivia or scramble game | `.answer <text>` | public | active | — |
| `.`blackjack | Start simple Blackjack hand | `.blackjack` | public | active | — |
| `.`coin | Flip a coin (Heads/Tails) | `.coin` | public | active | — |
| `.`cricket | Play 1-ball quick Pakistan cricket | `.cricket` | public | active | — |
| `.`d10 | Roll a 10-sided die | `.d10` | public | active | — |
| `.`d100 | Roll a 100-sided die | `.d100` | public | active | — |
| `.`d12 | Roll a 12-sided die | `.d12` | public | active | — |
| `.`d20 | Roll a 20-sided die | `.d20` | public | active | — |
| `.`d4 | Roll a 4-sided die | `.d4` | public | active | — |
| `.`d6 | Roll a 6-sided die | `.d6` | public | active | — |
| `.`d8 | Roll a 8-sided die | `.d8` | public | active | — |
| `.`dice | Roll standard 6-sided die | `.dice` | public | active | — |
| `.`flipn | Flip coin N times (.flipn 5) | `.flipn <1-20>` | public | active | — |
| `.`gkquiz | General knowledge quiz | `.gkquiz` | public | active | — |
| `.`guess | Submit guess for active number game | `.guess <num>` | public | active | — |
| `.`hangman | Start word hangman game | `.hangman` | public | active | — |
| `.`hguess | Guess a letter in hangman | `.hguess <letter>` | public | active | — |
| `.`highlow | High/Low card guess (.highlow h\|l) | `.highlow` | public | active | — |
| `.`hit | Draw card in Blackjack | `.hit` | public | active | — |
| `.`leaderboard | Show top users by XP | `.leaderboard` | public | active | — |
| `.`mathquiz | Quick random math quiz challenge | `.mathquiz` | public | active | — |
| `.`numguess | Start 1–100 number guessing game | `.numguess` | public | active | — |
| `.`pakquiz | Pakistan general knowledge quiz | `.pakquiz` | public | active | — |
| `.`resetgame | Clear stuck game in current chat | `.resetgame` | public | active | — |
| `.`rps | Rock Paper Scissors (.rps rock) | `.rps <rock\|paper\|scissors>` | public | active | — |
| `.`slots | Spin the emoji slot machine | `.slots` | public | active | — |
| `.`stand | Stand and compare with dealer | `.stand` | public | active | — |
| `.`techquiz | Coding & tech quiz | `.techquiz` | public | active | — |
| `.`trivia | Start trivia question | `.trivia` | public | active | — |
| `.`ttt | Tic-Tac-Toe quick board (.ttt 1-9) | `.ttt` | public | active | — |
| `.`urduquiz | Pakistan/Urdu trivia quiz | `.urduquiz` | public | active | — |
| `.`wordchain | Get next word chain prompt | `.wordchain <word>` | public | active | — |
| `.`wordscramble | Unscramble the hidden word | `.wordscramble` | public | active | — |

## Productivity & Economy (59)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`addreply | Add keyword auto-reply (owner) | `.addreply keyword \| response` | owner | active | — |
| `.`afk | Set yourself AFK with reason | `.afk [reason]` | public | active | — |
| `.`avgcalc | Average of numbers | `.avgcalc <n1> <n2> ...` | public | active | — |
| `.`balance | Check wallet & bank coins | `.balance` | public | active | .wallet |
| `.`bank | View bank balance | `.bank` | public | active | — |
| `.`bookmark | Save a text/URL bookmark | `.bookmark <text>` | public | active | — |
| `.`bookmarks | List saved bookmarks | `.bookmarks` | public | active | — |
| `.`buy | Purchase item from shop | `.buy <id>` | public | active | — |
| `.`cagrcalc | Compound annual growth rate | `.cagrcalc <start> <end> <years>` | public | active | — |
| `.`checkhabit | Check in habit for today | `.checkhabit <num>` | public | active | — |
| `.`cleardata | Delete your personal notes/todos/bookmarks | `.cleardata` | public | active | — |
| `.`clearnotes | Delete all your notes | `.clearnotes` | public | active | — |
| `.`cleartodos | Clear all todos | `.cleartodos` | public | active | — |
| `.`compoundinterest | Compound interest (annual compounding) | `.compoundinterest <principal> <rate%> <years>` | public | active | — |
| `.`daily | Claim daily coin reward (24h) | `.daily` | public | active | — |
| `.`delnote | Delete note by index | `.delnote <num>` | public | active | — |
| `.`delremind | Cancel reminder by ID | `.delremind <id>` | public | active | — |
| `.`delreply | Remove keyword auto-reply (owner) | `.delreply <keyword>` | owner | active | — |
| `.`deltodo | Delete a todo task | `.deltodo <num>` | public | active | — |
| `.`deposit | Deposit coins to bank | `.deposit <amount>` | public | active | — |
| `.`discountcalc | Final price after discount | `.discountcalc <price> <percent>` | public | active | — |
| `.`done | Mark todo complete | `.done <num>` | public | active | — |
| `.`emicalc | Calculate monthly EMI for a loan | `.emicalc <principal> <annualRate%> <months>` | public | active | — |
| `.`feedback | Send feedback to bot owner log | `.feedback <message>` | public | active | — |
| `.`fibcalc | First N Fibonacci numbers (N ≤ 50) | `.fibcalc <n>` | public | active | — |
| `.`gcdcalc | Greatest common divisor of two numbers | `.gcdcalc <a> <b>` | public | active | — |
| `.`habit | Track a new daily habit | `.habit <name>` | public | active | — |
| `.`habits | View your tracked habits | `.habits` | public | active | — |
| `.`inflationcalc | Future cost after inflation | `.inflationcalc <amount> <rate%> <years>` | public | active | — |
| `.`inventory | View owned virtual items | `.inventory` | public | active | — |
| `.`lcmcalc | Least common multiple of two numbers | `.lcmcalc <a> <b>` | public | active | — |
| `.`level | Show your current level & XP | `.level` | public | active | — |
| `.`listreplies | List configured keyword auto-replies | `.listreplies` | public | active | — |
| `.`markupcalc | Selling price with markup on cost | `.markupcalc <cost> <markup%>` | public | active | — |
| `.`mediancalc | Median of numbers | `.mediancalc <n1> <n2> ...` | public | active | — |
| `.`modecalc | Most repeated number(s) | `.modecalc <n1> <n2> ...` | public | active | — |
| `.`mydata | View summary of your stored bot data | `.mydata` | public | active | — |
| `.`note | Save a personal note | `.note <text>` | public | active | — |
| `.`notes | View your saved notes | `.notes` | public | active | — |
| `.`primecheck | Check if a number is prime | `.primecheck <n>` | public | active | — |
| `.`profile | Show your level, XP, balance & stats | `.profile` | public | active | — |
| `.`profitcalc | Profit/loss percent from cost and sell price | `.profitcalc <cost> <sell>` | public | active | — |
| `.`remind | Set reminder (.remind 10 Drink water) | `.remind <minutes> <message>` | public | active | — |
| `.`reminders | List your active reminders | `.reminders` | public | active | — |
| `.`rich | Show richest users leaderboard | `.rich` | public | active | — |
| `.`shop | View virtual item shop | `.shop` | public | active | — |
| `.`simpleinterest | Simple interest = P × R × T / 100 | `.simpleinterest <principal> <rate%> <years>` | public | active | — |
| `.`stddevcalc | Population standard deviation | `.stddevcalc <n1> <n2> ...` | public | active | — |
| `.`taxcalc | Add tax on an amount | `.taxcalc <amount> <tax%>` | public | active | — |
| `.`tipcalc | Split a bill with tip | `.tipcalc <bill> <tip%> [people]` | public | active | — |
| `.`todo | Add a todo task | `.todo <task>` | public | active | — |
| `.`todos | List your todos | `.todos` | public | active | — |
| `.`unafk | Clear your AFK status | `.unafk` | public | active | — |
| `.`variancecalc | Population variance of numbers | `.variancecalc <n1> <n2> ...` | public | active | — |
| `.`weekly | Claim weekly coin bonus (7d) | `.weekly` | public | active | — |
| `.`withdraw | Withdraw coins from bank | `.withdraw <amount>` | public | active | — |
| `.`work | Work a shift to earn coins | `.work` | public | active | — |
| `.`xp | Check XP progress | `.xp` | public | active | — |
| `.`zakatcalc | Calculate Zakat (2.5% of savings) | `.zakatcalc <amount>` | public | active | — |

## Utilities (30)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`genhex | Generate 32 random hex characters | `.genhex` | public | active | — |
| `.`genhsl | Generate a random HSL color | `.genhsl` | public | active | — |
| `.`genotp | Generate a random 6-digit OTP code | `.genotp` | public | active | — |
| `.`genpass | Generate a strong random password (optional length 8-64) | `.genpass` | public | active | — |
| `.`genpin | Generate a random 6-digit PIN | `.genpin` | public | active | — |
| `.`genrgb | Generate a random RGB color | `.genrgb` | public | active | — |
| `.`genuuid | Generate a random UUID v4 | `.genuuid` | public | active | — |
| `.`randbool | Random true / false answer | `.randbool` | public | active | — |
| `.`randnum | Generate a random integer between min and max | `.randnum <min> <max>` | public | active | — |
| `.`randword | Pick a random English word | `.randword` | public | active | — |
| `.`validbase64 | Validate a Base64 string | `.validbase64 <value>` | public | active | — |
| `.`validcnic | Validate Pakistani CNIC (xxxxx-xxxxxxx-x) | `.validcnic <value>` | public | active | — |
| `.`validdate | Validate a date (YYYY-MM-DD) | `.validdate <value>` | public | active | — |
| `.`validdomain | Validate a domain name | `.validdomain <value>` | public | active | — |
| `.`validemail | Validate an email address format | `.validemail <value>` | public | active | — |
| `.`validhex | Validate a hexadecimal string | `.validhex <value>` | public | active | — |
| `.`validhexcolor | Validate a hex color (#RGB or #RRGGBB) | `.validhexcolor <value>` | public | active | — |
| `.`validiban | Validate an IBAN-like number (length 15-34) | `.validiban <value>` | public | active | — |
| `.`validipv4 | Validate an IPv4 address | `.validipv4 <value>` | public | active | — |
| `.`validipv6 | Validate an IPv6 address | `.validipv6 <value>` | public | active | — |
| `.`validjson | Validate JSON text | `.validjson <value>` | public | active | — |
| `.`validluhn | Validate a card/account number with Luhn algorithm | `.validluhn <value>` | public | active | — |
| `.`validmac | Validate a MAC address | `.validmac <value>` | public | active | — |
| `.`validpass | Check password strength with score & tips | `.validpass <value>` | public | active | — |
| `.`validphone | Validate Pakistani mobile number (03xx / +923xx) | `.validphone <value>` | public | active | — |
| `.`validport | Validate a TCP port number (1-65535) | `.validport <value>` | public | active | — |
| `.`validslug | Validate a URL slug | `.validslug <value>` | public | active | — |
| `.`validurl | Validate an http/https URL | `.validurl <value>` | public | active | — |
| `.`validusername | Validate username (3-20 letters, digits, _) | `.validusername <value>` | public | active | — |
| `.`validuuid | Validate a UUID v1-v5 string | `.validuuid <value>` | public | active | — |

## Search Commands (14)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`fbsearchlink | Facebook search link | `.fbsearchlink <query>` | public | active | — |
| `.`githubsearch | GitHub search link | `.githubsearch <query>` | public | active | — |
| `.`googlesearch | Google search link | `.googlesearch <query>` | public | active | — |
| `.`gsearch | Google search link (short) | `.gsearch <query>` | public | active | — |
| `.`igsearchlink | Instagram search link | `.igsearchlink <query>` | public | active | — |
| `.`imagesearch | Google Images search link | `.imagesearch <query>` | public | active | — |
| `.`imdbfind | IMDb search link | `.imdbfind <query>` | public | active | — |
| `.`mapssearch | Google Maps search link | `.mapssearch <query>` | public | active | — |
| `.`newssearch | Google News search link | `.newssearch <query>` | public | active | — |
| `.`npmfind | npm package search link | `.npmfind <query>` | public | active | — |
| `.`stacksearch | Stack Overflow search link | `.stacksearch <query>` | public | active | — |
| `.`tiktoksearch | TikTok search link | `.tiktoksearch <query>` | public | active | — |
| `.`youtubesearch | YouTube search link | `.youtubesearch <query>` | public | active | — |
| `.`ytsearchlink | YouTube search link (alt) | `.ytsearchlink <query>` | public | active | — |

## Download Information (8)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`copyrightnotice | Show copyright and source-permission policy | `.copyrightnotice` | public | active | — |
| `.`medialimits | Show configured media size limits and authorized download setting | `.medialimits` | public | active | — |
| `.`soundcloudlink | Search SoundCloud for a track (official link) | `.soundcloudlink <query>` | public | active | — |
| `.`spotifylink | Search Spotify for a song (official link) | `.spotifylink <query>` | public | active | — |
| `.`toolstatus | Show availability of ffmpeg, yt-dlp, QR and AI provider | `.toolstatus` | public | active | — |
| `.`ytlink | Build an official YouTube search link for a query | `.ytlink <query>` | public | active | — |
| `.`ytmp3link | Official YouTube link + audio download status | `.ytmp3link <query>` | public | active | — |
| `.`ytmp4link | Official YouTube link + video download status | `.ytmp4link <query>` | public | active | — |

## System Commands (6)

| Command | Description | Usage | Permission | Status | Aliases |
|---|---|---|---|---|---|
| `.`archinfo | Show CPU architecture and endianness | `.archinfo` | public | active | — |
| `.`cpuinfo | Show CPU model, cores and speed | `.cpuinfo` | public | active | — |
| `.`loadavg | Show 1/5/15 minute system load average | `.loadavg` | public | active | — |
| `.`meminfo | Show system memory usage | `.meminfo` | public | active | — |
| `.`osrelease | Show OS type and release | `.osrelease` | public | active | — |
| `.`pidinfo | Show bot process id and uptime | `.pidinfo` | public | active | — |

