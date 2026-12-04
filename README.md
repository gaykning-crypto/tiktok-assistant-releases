# Streamer Assistant — Multi-Platform Live DJ

A free, lightweight Windows live-stream music & DJ assistant built for multistreamers. Listen to **TikTok Live**, **YouTube Live**, **Twitch**, and **Kick** chat simultaneously with **zero login**, **zero API keys**, and **full chat role control**.

---

## Highlights

- **4 Platforms Simultaneously (Zero Login):** Toggle ON any combination of **TikTok**, **YouTube Live**, **Twitch**, and **Kick** — song requests and commands merge into one unified queue with automatic reconnect.
- **Built-in OBS / TikTok Live Studio Overlay:** One-click local Browser Source (`http://127.0.0.1:8765/overlay`) displaying animated **Now Playing**, **Up Next**, and **`@requester`** badges.
- **WASAPI Audio Routing:** Pick your exact Windows output device (`Default Audio`, `VB-Cable`, `VoiceMeeter`, etc.) to split music from VODs/DMCA or balance game vs music audio.
- **Global In-Game Hotkeys:** Control playback mid-game without Alt-Tabbing (`Ctrl+Alt+Right` Skip · `Ctrl+Alt+Space` Pause/Resume · `Ctrl+Alt+Up/Down` Volume ±5%).
- **Isolated Per-Streamer Profiles:** Switching channels automatically creates/loads `app/config/streamers/<handle>/` for Roles, Custom Commands, Blacklist, and Idle Auto-DJ. Pasting `@name`, `name`, or a full live URL maps to the exact same folder.
- **Universal Playback:** Plays YouTube searches, links, playlists, live streams (`!lofi`), timestamps (`!play <song> 1:30`), and `yt-dlp`-supported media links in low-RAM headless audio, minimized 480p video, or Browser Tab mode.
- **Idle Auto-DJ & Queue Controls:** Auto-play fallback music when chat goes quiet (yields immediately on `!play`), plus one-click `↑` (Play Next) and `×` (Remove) on every queued track.
- **Automatic Startup Updates:** Checks GitHub Releases on launch with a live progress stage and always preserves your local `config/` and streamer profiles.

---

## Download

Grab the latest release from the [**Releases**](../../releases/latest) page:

| Package | Best For |
| :--- | :--- |
| **`StreamerAssistantUniversal-vX.Y.Z.zip`** | **Any streamer (Recommended).** 100% standalone — your connected channel automatically becomes Superadmin. Includes `README.txt` and built-in `Guide` tab. |
| **`StreamerAssistant-vX.Y.Z.zip`** | **Community edition** linked to the repository's live `admins.json` admin roster. |

---

## Quick Start (3 Steps)

1. Extract the `.zip` folder anywhere on your PC and run **`StreamerAssistantUniversal.exe`** *(or `StreamerAssistant.exe`)*.
   > **Windows SmartScreen note:** Because the app is open/independent and not code-signed, Windows may show *"Windows protected your PC"* on first run — click **More info → Run anyway**.
2. In **Live Channels**, toggle ON the platforms you are streaming on, paste your `@handle` or live stream URL, and click **Connect Active**.
3. Viewers can immediately request music with `!play <song or link>`. Open the built-in **`Guide`** tab anytime for an on-screen cheat sheet.

---

## Roles & Permissions

**Streamer** and **Superadmin** share the exact same top tier. Your currently connected channel(s) are automatically assigned Superadmin and refresh instantly if you switch accounts.

| Role | Who Has It | Permissions |
| :--- | :--- | :--- |
| **Superadmin (Streamer)** | Connected channel(s) + promoted Superadmins | **Full control** — everything below **plus** adding/removing Admins & Superadmins. |
| **Admin** | Promoted via `!addadmin` or the `Roles` tab | **Everything except role management** — `!skip`, `!pause`, `!volume`, custom commands, blacklist, `!idle`, Chaos Lock, YT-only lock, bypass queue limits. |
| **Viewer** | Everyone in chat | `!play`, `!loop`, `!party`, sound presets, and custom commands (when Chaos Lock is off). |

---

## Chat Commands

### Superadmin / Streamer Only
| Command | Action |
| :--- | :--- |
| `!addadmin @user` / `!removeadmin @user` | Grant or revoke Admin power *(aliases: `!addmod`, `!removemod`, `@user addadmin`, `@user unmod`)* |
| `!addsuperadmin @user` / `!removesuperadmin @user` | Promote or remove a Superadmin *(aliases: `!addsup`, `!removesup`, `@user addsup`, `@user unsup`)* |

### Admin & Superadmin
| Command | Action |
| :--- | :--- |
| `!skip` / `!next` | Skip the current track immediately |
| `!pause` / `!resume` | Pause or resume playback |
| `!volume <0-100>` | Set playback volume (e.g. `!volume 50`) |
| `!add <song/link> !<name>` | Save a per-streamer custom shortcut command (e.g. `!add https://... !hype`) |
| `!del !<name>` / `!cmds` | Delete a custom command or list all saved shortcuts |
| `!blockuser @user` / `!unblockuser @user` | Block or unblock a viewer from queueing songs across all 4 platforms |
| `!blocksong <word>` / `!unblocksong <word>` | Block or unblock a song keyword or URL (`!blacklist` to view active blocks) |
| `!idle <song/lofi>` / `!idle off` | Set or disable Idle Auto-DJ fallback music when the queue empties |
| `!enough` | Toggle Chaos Lock (blocks viewer memes/party/customs; `!play` stays open) |
| `!yt1` / `!yt0` | Toggle YouTube-only mode for viewers (`!yt1` on, `!yt0` allow all `yt-dlp` links) |
| `!admins` | Print active Superadmins & Admins in Diagnostics |

### Everyone (Viewers)
| Command | Action |
| :--- | :--- |
| `!play <song or URL> [time]` | Queue a song, playlist, live stream, or start at timestamp (e.g. `!play lofi 1:30`) |
| `!loop` | Toggle looping the currently playing track |
| `!party` | 5-second volume strobe effect (restores original volume) |
| `!lofi`, `!rickroll`, `!minecraft`, `!johncena`, `!rko`, `!a10`, `!mayo`, `!wesker`, `!invincible`, `!dexter`, `!windows`, `!ps2` | Built-in sound & meme presets |
| `!<custom>` | Trigger any saved custom shortcut command |

---

## OBS / TikTok Live Studio Overlay Setup

1. In the **DJ Deck**, click **`OBS Overlay: Off`** to turn it **On**.
2. Click **`Copy URL`** (`http://127.0.0.1:8765/overlay`).
3. In **OBS Studio** or **TikTok Live Studio**, add a **Browser Source**, paste the URL, and set size to **`420 × 170`**.

---

## Privacy & Local Execution

- **100% local on your PC** — no external servers, no telemetry, no account login, and no cookies or API keys required.
- All settings, per-streamer role profiles, custom commands, and blacklists stay strictly inside your local `app/config/` folder and are preserved automatically across updates.
