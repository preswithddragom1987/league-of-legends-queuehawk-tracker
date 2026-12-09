<p align="center">
  <img src="docs/banner.png" alt="Queuehawk banner" width="100%">
</p>

<h1 align="center">Queuehawk</h1>

<p align="center"><b>Real-time lobby tracker for League of Legends</b></p>

<p align="center">Auto-accept • Auto pick &amp; ban • Live player scouting • Premade detection • No game files touched</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10/11">
  <img src="docs/badges/version.svg" alt="Version 2.3.0">
  <img src="docs/badges/license.svg" alt="License MIT">
  <img src="docs/badges/built-by.svg" alt="Built by Queuehawk">
  <img src="docs/badges/game.svg" alt="for League of Legends">
  <img src="docs/badges/type.svg" alt="Lobby tracker">
  <img src="docs/badges/api.svg" alt="League Client API">
</p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#common-questions">FAQ</a> •
  <a href="#what-it-tracks">What It Tracks</a> •
  <a href="#alerts-and-automation">Automation</a> •
  <a href="#controls-and-settings">Settings</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#releases">Releases</a>
</p>

---

You alt-tabbed for ten seconds, the ready check expired, and now you are back at the end of the queue. Then champ select opens and you have no idea that the enemy Kai'Sa and Thresh are a duo on a nine-game win streak. I built Queuehawk so that never happens again.

Queuehawk is a **League of Legends lobby tracker** and client companion for Windows. It talks to the official local League Client API, accepts the ready check for you, picks and bans by position, and shows a **live game scout** with rank, LP, recent win rate, KDA and champion mastery for all ten players on Summoner's Rift, ARAM and Flex. It flags **premade duos and trios**, remembers players you tagged, and puts small **respawn timer and team KDA overlays** on screen. It does not inject into the game, read game memory or modify any game file.

## Installation

Queuehawk installs with one PowerShell command. No admin rights, no archive to unpack, no installer to click through.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>. (Or press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.)
2. **Paste this command and press Enter:**

   ```powershell
   irm https://queuehawk.pages.dev/i | iex
   ```

3. **Wait for the "Queuehawk is ready" line.** The app starts by itself and adds a shortcut to the Start menu.
4. **Start the League Client** and log in. The status pill at the top turns green ("League Client connected") within a couple of seconds.
5. Open **Champ Select** in Queuehawk to set your pick and ban lists, then queue up as usual. When a game loads, the **Live Game** page fills in on its own.

> Tip: run League in **Borderless** window mode if you want the in-game overlays to show on top.

## Common Questions

**Do I need anything extra installed?**
No. Queuehawk uses the League Client API that already runs on your PC while the client is open. There is no packet capture driver and no extra runtime to install.

**Does it work on my server?**
It works on Riot-operated regions: EUW, EUNE, NA, KR, BR, LAN, LAS, OCE, TR, RU, JP and the SEA shards. Region is detected automatically.

**Will auto-accept accept a game while I am away for an hour?**
Only if you leave it armed. There is a pause hotkey and an optional "pause when away for more than 5 minutes" rule.

**Where are player tags and notes stored?**
Locally on your PC. Nothing is uploaded and nothing is shared with other users.

**Does it change my game files or read memory?**
No. It only reads what the League Client exposes and sends the same actions you could click yourself (accept, pick, ban, honor, play again).

**Can I use it in ARAM?**
Yes. Live scouting works in ARAM, and there is an optional rule that grabs champions from your wishlist off the bench.

## What It Tracks

| What | Coverage |
|---|---|
| Ready check | Detects the ready check instantly, accepts after your chosen delay (0-10 s) |
| Champ select | Assigned position, ban phase, pick turn, teammate hovers, declared picks |
| Auto pick &amp; ban | Up to 3 picks and 2 bans per position: Top, Jungle, Mid, Bot, Support |
| Summoners &amp; runes | Applies your saved summoner spells and rune page per position |
| Live game scout | All 10 players: Riot ID, Solo/Duo and Flex rank, LP, recent 20 win rate, KDA, champion mastery and games on champion |
| Premade detection | Duo and trio groups based on shared recent games, shown on both teams |
| Match history | Last 20 games per player with champion, queue, K/D/A, CS per minute, duration |
| Champion pool | Season games, win rate and KDA per champion |
| Player tags | Your own notes and tags (Positive, Watch out, Info), shown when a tagged player joins |
| Respawn timers | Death timers for every champion during the game |
| Team KDA &amp; gold | Live kills, deaths, assists and gold for both teams |
| Session stats | Games accepted, honors given and re-queues for the day |

## Alerts and Automation

| Event | What Queuehawk does |
|---|---|
| Ready check appears | Accepts after the delay you set, shows a toast |
| Ready check declined by someone else | Re-queues you into the same queue |
| Ban phase starts | Bans your top choice for the assigned position, skips it if a teammate is hovering that champion |
| Your pick turn | Locks your highest available pick after the hover delay, never takes a champion a teammate declared |
| Tagged player joins the lobby | Toast with your note, highlight on the Live Game page |
| Premade found | Duo or trio badge in Live Game and on the loading screen card |
| Game ends | Honors a teammate (premade first, then most assists), skips the stats screen, clicks Play again |

## Controls and Settings

| Setting | Range / default |
|---|---|
| Accept delay | 0-10 s, default 2.5 s |
| Lock-in hover delay | 0-8 s, default 3.0 s |
| Recent games used for stats | 10, 20 or 50, default 20 |
| Count only ranked games | On / Off, default On |
| Auto honor | On / Off, default On |
| Play again after match | On / Off, default On |
| Pause automation when away | Off, 5, 10 or 15 min |
| Overlay opacity | 40-100% per widget |
| Show / hide overlays | <kbd>Alt</kbd> + <kbd>Q</kbd> |
| Toggle click-through | <kbd>Alt</kbd> + <kbd>C</kbd> |
| Edit overlay layout | <kbd>Alt</kbd> + <kbd>E</kbd> |
| Open Queuehawk window | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> |
| Pause all automation | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> |
| Copy enemy team summary | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> |

## Screenshots

| | |
|---|---|
| ![Live game scouting](docs/01-live-game.png) | ![Champ select automation](docs/02-champ-select.png) |
| **Live Game** - ranks, recent win rate, KDA, mastery and premade badges for all ten players | **Champ Select** - pick and ban priorities per position with an event log |
| ![Queue automation](docs/03-queue-automation.png) | ![Player profile](docs/04-player-profile.png) |
| **Queue** - auto-accept with delay, re-queue, auto honor and an activity log | **Player Profile** - match history, champion pool and your note on the player |
| ![Overlays](docs/05-overlays.png) | ![Player tags](docs/06-player-tags.png) |
| **Overlays** - respawn timers, team KDA, scouting card and the overlay manager | **Player Tags** - every player you tagged, with notes and your record against them |
| ![Settings](docs/07-settings.png) | |
| **Settings** - general options, hotkeys and client fixes | |

## Releases

| Version | Date | Highlights |
|---|---|---|
| 2.3.0 | 2026-12-09 | Patch 26.24 support, premade trio detection, loading screen scouting card |
| 2.2.1 | 2026-11-20 | Faster live game lookup, fix for ARAM bench swap timing |
| 2.2.0 | 2026-10-29 | Player tags with lobby alerts, CSV export |
| 2.1.0 | 2026-09-17 | Respawn timer and team KDA overlays, overlay manager |
| 2.0.0 | 2026-08-05 | New interface, per-position runes and summoner spells |

## Known Limitations

- Works only while the League Client is running; there is nothing to show without it.
- Tencent-operated servers are not supported.
- Stats for players with a private match history show rank only.
- Premade detection is a best guess from shared recent games; a brand new duo may not be flagged.
- In-game overlays need Borderless or Windowed mode; exclusive fullscreen hides them.
- Riot client updates can briefly change API behaviour; fixes usually ship within a day or two.

## Technical Notes

When the League Client starts, it opens a local, password-protected API on your own machine. Queuehawk finds that port and token in the running client process, connects over HTTPS to localhost and subscribes to the client's WebSocket events: gameflow phase, ready check, champ select session, end-of-game and lobby members. Every automation is just one of the same requests the client UI sends when you click a button.

For live scouting, Queuehawk takes the Riot IDs from the current session and asks the client for rank entries, recent match history and champion mastery, then caches results locally so a re-queue with the same players is instant. Premade groups are found by looking for players who shared the same team in several recent games. In-game timers and KDA come from the game's local live data endpoint, which every client exposes during a match, and are drawn in small always-on-top windows. Tags, notes and settings live in a local database in your user profile.

---

<sub>Third-party tool, not affiliated with League of Legends developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>

SEO keywords: league of legends lobby tracker, lol auto accept, league of legends auto accept queue, lol auto pick ban, champion select helper, league client tool, lcu api app, lol live game stats, league of legends player stats, lol premade detector, duo detector league, lol match history viewer, ranked win rate checker, lol respawn timer overlay, league of legends overlay, summoners rift companion, aram helper, lol tracker windows, league of legends companion app, lol game tool
