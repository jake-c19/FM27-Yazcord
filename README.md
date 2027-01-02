# Yazcord for Football Manager 27

A full skin for FM27 with rebuilt pages, 22 colour themes, a theme maker and its own set of plugins. One download works for both 1440p and 1080p screens.

### [⬇ Download the latest version](https://github.com/jake-c19/FM27-Yazcord/releases/latest)

Download `Yazcord.zip`. The installer picks the version for your screen, 1440p or 1080p, and you can change it there. Ignore `Yazcord-update.zip` and the small `.json` files: the installer uses those by itself.

**Pictures and comments:** see the [Yazcord page on sortitoutsi](https://sortitoutsi.net/content/82505/yazcord-fm27-skin).

**Follow or get in touch:** [@J4K3AFC on X](https://x.com/J4K3AFC).

☕ **Support Yazcord:** it's free and always will be. If you enjoy it, you can [buy me a coffee on Ko-fi](https://ko-fi.com/j4k3afc).

## What you need

- Football Manager 27 on Windows, through Steam
- [BepInEx 6](https://builds.bepinex.dev/projects/bepinex_be) (the Unity IL2CPP version for Windows x64), already in your FM folder. The plugins need it, and it isn't included here.

Each release is made for one FM build, which is listed in its release notes. If FM has updated since, the installer stops before replacing any skin files, so wait for the next Yazcord release.

## Install

1. Close FM.
2. Download `Yazcord.zip` and unzip the whole folder. Don't run the installer from inside the zip.
3. Start `Yazcord Installer.exe`. It finds your FM folders, and you can change them at the top.
4. Pick a theme to start with, untick anything you don't want, and click **Install update**.
5. Start FM.

**"Windows protected your PC"?** The installer isn't signed, so Windows may show this the first time. Click **More info**, then **Run anyway**.

## Update

FM's main menu tells you when a new version is out.

1. Close FM and open `Yazcord Installer.exe`.
2. Click **Download update**.
3. In the new installer that opens, click **Install update**.

## Undo

The installer backs up your old files before it changes anything. To go back, open it and click **Undo last install**.

## What's in it

**Data Hub**
- **Overview:** pick the tiles you want to see
- **Matches, League and Seasons:** your team's numbers per match, against the rest of the league, and season by season
- **Squad Lab:** every player's skills against players of the same position in your league, with attribute changes and a comparison of two players
- FM's own hub pages are still there, in the same bar

**Rebuilt pages**
- **Portal:** three columns of tiles in the middle that you can move and resize
- **Staff:** a Staff Overview, and new pages for scouts (with a map of the nations they know), coaches and medical staff
- **Contract talks:** the offer, your budgets and a wage line of your squad on one page
- **Squad Planner:** this season and the next two, by position and by contract
- **Player career:** every season with its numbers by competition, and charts
- **Club overview:** facts, kits, facilities, people, honours and records on one page, with a timeline of past seasons. Hover over a season to see how far the club got in each cup.
- **Recruitment:** scout reports, shortlists, agent offers, budgets and contracts on one page
- **Scouting Knowledge:** a full-page world map of what your club knows, with your scouts beside it
- **Training:** calendar, training ratings, mentoring and individual training together
- **Match page between highlights:** a side for each team, plus your shot map, momentum and xG
- **Fixtures page:** every competition's matches in tall rows with the stadium, scorers, xG and attendance, on FM's own artwork or ribbons in the competition's colours
- **News stories:** an easier to read pop-up with more stories beside it
- **Match graphics:** competitions without licensed graphics in FM get their own scoreboard, line-ups with player faces, league table, pop-ups and a strip for penalty shoot-outs, in the competition's colours
- **Also rebuilt:** loading screens, finances, club profile, manager profile, transfer offers and club coefficients

**Players and scouting**
- Scatter graphs, similar players, development and league percentiles
- A value score that compares what a player offers with their price
- Injury history, and both of a player's roles marked on their attributes
- Extra scouting search and shortlist tools
- Roles for positions a player can't play yet, with the attributes they need

**Tools**
- **Theme maker:** create your own theme in the game, and share it with a code
- **Five backgrounds** for every theme, from dark to bright
- **Loan Manager:** send lots of players out on loan at once, with a suggested club for each. It needs FM's in-game editor. Loans go through straight away, so save first.
- **Music player:** the song from Spotify, Apple Music or another music app on your PC, on the top bar while it plays. It needs no login, and you can turn it off in Preferences > Yazcord.
- **Your own top bar:** right-click it to move the music player, next match and holiday buttons, or take them off
- **Quicker main pages:** the Portal, Squad, Tactics, Recruitment and Training pages stay ready after you leave them. It uses a little more memory.
- **Focus Throttle:** FM uses less of your PC when it's idle, processing or in the background. Matches always run at full speed.
- **Theme and font switchers:** change the look without leaving the game, with the shortcuts below or in FM's Preferences > Yazcord
- **Scoreboard position and size:** move or resize Yazcord's scoreboard and the shouts bar during a match
- **Short club names:** type your own for Yazcord's scoreboards in `Yazcord Short Names.txt`, in `BepInEx\plugins\Yazcord.Skin`

`CHANGELOG.txt` in the download has the full list. `HOW TO INSTALL.txt` has the install steps and how to turn features off.

## Shortcuts

| Keys | What it does |
| --- | --- |
| `Ctrl+Shift+T` | Choose a theme |
| `Ctrl+Shift+Left` / `Right` | Previous / next theme |
| `Ctrl+Shift+F` | Choose a font |
| `Ctrl+Shift+L` | Open the Loan Manager |
| `Ctrl+.` / `Ctrl+,` | Bigger / smaller match scoreboard |
| `Ctrl+/` | Scoreboard size and position |

The scoreboard shortcuts work during a match, on Yazcord's own scoreboards.

## Themes

Amethyst, Black and White, Champagne, Claret and Sky, Crimson Derby, Ember, Floodlight, Forest Green, Glacier Mint, Gunmetal, Harbour, Indigo Dusk, Midnight Navy, Mulberry, Original, Oxblood Steel, Pine and Gold, Rose Gold, Showtime, South Beach, Terrace Lime, Warm Copper

Or make your own: press `Ctrl+Shift+T`, then **Create a Theme**.

## Good to know

- Badges, trophies and stadium pictures come from your own graphics packs, if you have them.
- When FM starts, Yazcord reads one small file from this page to see if there's a new version. It sends nothing about you or your PC. To turn it off, set `Notice = false` under `[Updates]` in `BepInEx\config\yazcord.extras.cfg`.

## Something wrong?

[Open an issue](https://github.com/jake-c19/FM27-Yazcord/issues) with:
- your version and screen size (Preferences > Yazcord > Copy Details)
- what you were doing when it happened
- a screenshot
- `BepInEx\LogOutput.log` from your FM folder, if FM crashed. Copy it before you start FM again, as it gets replaced. It can include folder paths with your Windows user name, so check it first.

## Using Yazcord's work

Yazcord's own layouts, plugins and artwork are © 2026 Yazcord. Enjoy them in your own game and change them for yourself as you like. Please don't put them in another skin or download, or upload them anywhere else, without asking first: send a message to [@J4K3AFC on X](https://x.com/J4K3AFC).

This doesn't cover other people's work: FM's own files, the fonts, the map outlines and BepInEx.

## Credits

Yazcord's pages and plugins are our own work, but these people inspired parts of it. Thank you to:

- **WorkTheSpace:** the ideas behind the scatter graph, percentile grid, position pizza charts, snapshots and data panel, the finances, manager, cup and tactic pages, and smooth loading
- **Jonukas:** the idea behind faster player profiles
- **RocknRolla:** whose skin was an early starting point for Yazcord. None of it is in the current version.
- **MustermannFM:** the publicly available benchmark figures ("What Good Looks Like")
- **MrTini:** the matchday positions, adapted from their script
- **FM Scoreboards:** the idea of a file with your own short club names

Also used:

- Plugins run on [BepInEx](https://github.com/BepInEx/BepInEx).
- Fonts are under the SIL Open Font License. Each one's licence is in the download.
- Map outlines are from [Natural Earth](https://www.naturalearthdata.com/).
- The optional nation flags are from [country-flags](https://github.com/hampusborgos/country-flags) and Wikimedia Commons. `CREDITS.txt` beside the flags names the makers.

Yazcord is a fan-made project. It isn't made or endorsed by Sports Interactive or SEGA.
