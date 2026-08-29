# Tarkov Companion

A live, quest-aware map for Escape from Tarkov. It reads the game's own log
files and screenshot filenames, so it never touches the game process, and it
sends nothing anywhere except quest and item lookups to tarkov.dev.

- **Briefing wall**: every quest that touches the map you are about to run,
  with objectives, keys, items and hand-overs. Drag cards onto the mission
  plan and the Armory packs the gear for exactly those quests.
- **Map**: objectives, all possible spawn spots for quest items, extracts, and
  optional loot / key / spawn layers. Your position updates every time you take
  a screenshot in raid.
- **Extracts**: hold `O` in raid, take a screenshot, and the extracts that are
  open this raid turn green.
- **Follows the game**: switches to the map you load into and summarises which
  quests moved when the raid ends.

This repository only hosts the builds. Download `TarkovCompanion.exe` from
[Releases](../../releases/latest).

## Requirements

- Windows 10 (version 2004 / build 19041 or newer) or Windows 11, 64-bit.
- Microsoft Edge WebView2 Runtime. Windows 11 and most Windows 10 PCs already
  have it. If the app opens as a blank window or says "The React frontend could
  not start", install the Evergreen Bootstrapper from
  <https://developer.microsoft.com/microsoft-edge/webview2/> and start again.
- Escape from Tarkov in the default location
  (`C:\Battlestate Games\Escape From Tarkov`). Other locations work, see
  Settings.
- Internet on first start: the map data (about 740 MB) comes from the
  Releases page, and quests, items and missing item icons are fetched from
  tarkov.dev and cached.
- Optional, for reading the in-raid extract list: the English (United States)
  language pack with its OCR feature (Windows Settings > Time & language >
  Language & region > Add a language > English (United States), tick
  "Optical character recognition"). Without it the extract markers are still
  shown; the app just cannot tell which ones are open.

No .NET installation is needed; the runtime is included.

## Install

1. Download `TarkovCompanion.exe` from [Releases](../../releases/latest) and
   put it somewhere permanent, for example `C:\Games\TarkovCompanion`. It is
   a single file, about 80 MB, with the .NET runtime inside.
2. Start it. The first time, Windows SmartScreen may say "Windows protected
   your PC" because the app is not code-signed. Click **More info**, then
   **Run anyway**. That prompt appears once.
3. On the first start the app downloads its map data (tiles, maps, icons,
   about 740 MB) from the Releases page into
   `%LOCALAPPDATA%\TarkovCompanion\data` and shows a progress bar. An
   interrupted download resumes where it stopped. Later starts skip this; a
   new build only downloads again when the map data itself changed.
4. The first start also takes a little longer because it fetches the quest
   database from tarkov.dev and reads your Tarkov profile from the game logs.

**Test builds**: a build handed out for testing carries an end date (shown in
the titlebar as `TEST BUILD · N DAYS LEFT`). It checks that date and its own
release on GitHub every time it starts, so it needs an internet connection to
start; after the date, or if the release was withdrawn, it shows a note and
exits. Ask for a new build then.

**Updating**: download the new `TarkovCompanion.exe` and replace the old one.
Your settings, progress, mission plan, calibration and the map data all live
in `%LOCALAPPDATA%\TarkovCompanion`. Nothing is written into the game folder.

## In raid

- Your position comes from the game's screenshot filenames. Tarkov has no
  screenshot key bound out of the box: bind one in the game's Settings >
  Controls (search for "Screenshot"), something you can reach without taking
  your hand off the mouse. Press it in raid and the arrow jumps to where you
  stood. It does not move on its own; that is deliberate (reading memory or
  pressing keys for you is what anti-cheat looks for). Each screenshot is
  deleted again after reading so your Screenshots folder stays clean; turn that
  off in Settings if you want to keep them.
- Hold `O`, take a screenshot, and the open extracts turn green.
- Quest objectives show the keys they need. Click a key (on the map popup, in
  the tasking list, or in the Keys grid) to say you do not have it: the quests
  it blocks leave the mission and the map, and ADD ALL skips them. Click it
  again when you have the key.
- LAYERS has ALL / NONE / LOOT / CRUCIAL presets. Crucial is spawn points;
  quest markers and extracts are always drawn.

## Settings

Settings (top right) lets you change the game logs folder, the screenshots
folder, whether processed screenshots are deleted, and whether the map opens
automatically at raid start. If Tarkov is installed elsewhere, point the
logs folder at `<your Tarkov folder>\Logs`.

## If something is off

- No position / "NO FIX": bind a screenshot key in the game and press it in
  raid, then check the screenshots folder in Settings matches where the game
  writes them.
- Objectives sit in the wrong place on one map: MAP tab, CALIBRATE MODE, take a
  screenshot at a spot you recognise, click that spot on the map, repeat three
  or four times across the map. The shipped calibration covers the ten main
  maps; Labyrinth and Icebreaker need this once.
- Quests look stale: the list mirrors the game's logs. Play a raid or restart
  the game client and the app catches up.
- Blank window: WebView2 Runtime, see Requirements.
- Anything else: `%LOCALAPPDATA%\TarkovCompanion\app.log` says what the app was
  doing. Open an issue here and paste the relevant lines.

## Uninstall

Delete `TarkovCompanion.exe`, and `%LOCALAPPDATA%\TarkovCompanion` (about
1 GB, mostly map data) if you also want your settings and progress gone.

## Credits

Quest and item data from [tarkov.dev](https://tarkov.dev).
