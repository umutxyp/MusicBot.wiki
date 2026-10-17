![Beatra, the self-hosted Discord music bot](images/banner.png)

# Beatra Music Bot Wiki

**Beatra** is a fast, open-source Discord music bot. It plays music from **YouTube, Spotify, SoundCloud, direct audio links** and every other site that yt-dlp supports, and controls everything from one clean button panel in your server.

This repository (`umutxyp/MusicBot`, version 17) is the public, self-hostable version of Beatra. It is built on **discord.js v14** and **DisTube v5**, and it is released under the **MIT License**.

> **Note:** Just want to listen? The public Beatra bot and its web dashboard live at **[beatra.app](https://beatra.app)**, and you can [invite the public bot](https://discord.com/oauth2/authorize?client_id=774043716797071371&permissions=277028620608&scope=applications.commands%20bot) without hosting anything. This wiki is for people who want to run **their own copy**.

---

## Why Beatra?

| | |
| --- | --- |
| **Two things to bring** | You only need **Node.js** and a **bot token**. yt-dlp and ffmpeg are downloaded for your computer automatically, and Python is not needed. |
| **A startup check that helps** | Every start runs a checklist. It fixes what it can (npm packages, `.env`, yt-dlp, ffmpeg) and stops with clear, numbered instructions for everything else. |
| **Fast start** | Songs are streamed, never saved to disk. One yt-dlp call finds a song and its audio, the bot joins the voice channel at the same time, and the next song is prepared while the current one plays. |
| **Reliable audio** | yt-dlp downloads the audio and hands it to ffmpeg through a local relay, so YouTube's "403 Forbidden" on direct links does not happen. If YouTube still refuses a song, it is played from SoundCloud and the listener is told. |
| **One player panel** | Cover art, a live progress bar, a queue preview, text buttons and an audio filter menu, built with Discord Components V2. |
| **22 slash commands** | Play, search, queue editing, seek, loop, autoplay, 8 audio filters, lyrics, language and help. |
| **Sharding always on** | One shard for small bots, as many as Discord recommends for big ones. A crashed shard restarts by itself. |
| **Resumes after a restart** | Queues, position, volume, loop mode and filters are saved and restored. |
| **23 languages** | Replies follow the server language, or each user's Discord language. |
| **Light on requirements** | No privileged gateway intents, no database: settings are small JSON files in `data/`. |

---

## Quick start

![Run your own Beatra in four steps](images/setup-steps.png)

1. **Install Node.js 22.12 or newer** (the LTS version from [nodejs.org](https://nodejs.org)).
2. **Download the bot:**
   ```bash
   git clone https://github.com/umutxyp/musicbot.git
   cd musicbot
   ```
   No git? Press **Code > Download ZIP** on GitHub and extract it.
3. **Create a Discord application** at the [Developer Portal](https://discord.com/developers/applications), copy the bot token and invite the bot with the `bot` and `applications.commands` scopes. See [Installation](Installation#3-create-the-discord-bot) for the exact permissions.
4. **Put the token into `.env`** (copy `.env.example` to `.env`, or let the first start create it):
   ```env
   DISCORD_TOKEN=paste_your_token_here
   ```
5. **Start it:**
   ```bash
   npm start
   ```
   On Windows you can double-click `start.bat` instead. When the console says `1 shard(s) running`, type `/play` in your server.

> **Tip:** The first start takes a little longer, because it installs the npm packages and downloads yt-dlp and ffmpeg once.

---

## Wiki pages

| Page | What you will find |
| --- | --- |
| [Installation](Installation) | Requirements, every way to start the bot, per-OS notes, the startup check, updating |
| [Configuration](Configuration) | Every `.env` setting with its default, in tables, plus ready-made examples |
| [Commands](Commands) | All 22 slash commands, their options, who may use them, and the player panel buttons |
| [Features](Features) | How playback works: sources, audio pipeline, fallback, autoplay, lyrics, sessions, languages |
| [YouTube Access](YouTube-Access) | Fixing "Sign in to confirm you're not a bot": cookies, PO token, proxies |
| [Deployment](Deployment) | Running it around the clock: VPS, hosting panels, sharding, logs, backups |
| [Troubleshooting](Troubleshooting) | Real error messages and how to fix them, plus an FAQ |
| [Contributing](Contributing) | Tests, code style, adding commands and languages, reporting bugs and security issues |
| [Türkçe Rehber](Turkce-Rehber) | Kurulum, ayarlar ve kullanım için Türkçe rehber |

---

## Links

- **Repository:** [github.com/umutxyp/MusicBot](https://github.com/umutxyp/MusicBot)
- **Public bot and web dashboard:** [beatra.app](https://beatra.app)
- **Codeshare:** [codeshare.me](https://codeshare.me)
- **Legal:** [Privacy Policy](https://github.com/umutxyp/MusicBot/blob/main/PRIVACY_POLICY.md) · [Terms of Service](https://github.com/umutxyp/MusicBot/blob/main/TERMS_OF_SERVICE.md)

## Credits

Beatra is created and maintained by **Umut Bayraktar** ([@umutxyp](https://github.com/umutxyp)) and published by **[Codeshare](https://codeshare.me)**.

It stands on the shoulders of great open-source projects: [discord.js](https://discord.js.org), [DisTube](https://www.npmjs.com/package/distube), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [ffmpeg](https://ffmpeg.org) and [LRCLIB](https://lrclib.net) for lyrics.

Released under the [MIT License](https://github.com/umutxyp/MusicBot/blob/main/LICENSE).
