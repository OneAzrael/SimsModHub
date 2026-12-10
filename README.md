# SimsModHub â€“ Sims 4 Mod Manager

**[Download SimsModHub 1.1.0](https://github.com/OneAzrael/SimsModHub/raw/main/download/SimsModHub-1.1.0.zip)** - unzip it and run SimsModHub.exe (see START HERE.txt). It updates itself after that.

A single Windows exe (`SimsModHub.exe`, written in Rust) for managing Sims 4 mods and CC. No installer needed: just double-click it.

## Features

| Goal | How it works |
|---|---|
| **Sort mods yourself** | Every mod gets a **Type** detected automatically by reading inside the package (Create A Sim, Build/Buy, Pose/Animation, Sliders/Presets, Gameplay tuning, Scripts). You can also create your own **Categories**: right-click a mod (or select several with Ctrl/Shift) and choose *Move to category*. Filter using the tiles on the right. |
| **Add many mods at once** | Drag & drop files, folders or archives anywhere on the window, or use **Add mods**. Supports `.package`, `.ts4script`, `.zip`, and `.rar`/`.7z` (needs 7-Zip installed). |
| **Mod packs (gameplay + CC)** | Each archive becomes its own pack folder. The **Folders** page shows every pack with its CC and script counts, and lets you turn a whole pack on or off. |
| **Pictures** | Thumbnails are pulled straight out of the `.package` files, from preview images included in zips, and from CurseForge. You can also set your own picture on any mod or pack. |
| **Version check before installing** | Every install opens an **Install check**. Script mods are checked against the Python version your game uses (read from the game files), build dates are compared with your last game patch, broken files are caught, conflicts with already-installed mods are listed, and CurseForge's "game version" tags are compared with yours. |
| **Conflict checks â†’ red** | Two mods overriding the same game data, two versions of the same script mod, scripts nested too deep, broken/empty files, Sims 3 files, unextracted zips, Tray files in Mods, duplicate CC, missing Resource.cfg, and CC/scripts turned off in the game options. Translations, `!`-prefixed add-ons and split CC sets are recognised and **not** shown as red. |
| **After playing** | Press **Play**. The app watches the game and, when it closes, reads `lastException` / `lastUIException` / `lastCrash`. Any mod named in those logs turns **red**, with a one-click *Disable*. |
| **Updates** | **CurseForge:** browse, preview, install and auto-update through the official API (needs a free key from console.curseforge.com, entered in Settings). **Direct download links** (SimFileShare, GitHub releases, any .zip/.package URL): checked and replaced automatically. |

### Built-in site connectors (SimsModHub's own "API")
Paste a mod's page link under **Source & updates** (or select several files and link them together). SimsModHub reads that site for you:

| Site | Detects new versions | Downloads & installs by itself |
|---|---|---|
| **Patreon** | âœ” reads the creator's posts and finds the newest one containing this mod's files (match text is editable) | âœ” public posts. Patron-only posts work if you add your own Patreon `session_id` in Settings (stored only on your PC, sent only to patreon.com) |
| **Mod The Sims** | âœ” the file list / "Updated" date on the download page | âœ” |
| **Tumblr & other pages** | âœ” direct links on the page (SimFileShare, .zip, .packageâ€¦) | âœ” |
| **The Sims Resource** | âœ” the item's "Updated" timestamp + picture | âœ” one click: **Update** opens the page in SimsModHub's built-in browser (signed in), you press TSR's Download button, close the window, and it installs |
| **LoversLab** | âœ” the file's version number + update date + picture | âœ” one click: same as TSR, in the built-in browser where you're signed in (LoversLab bans fully automated downloaders, so you press its Download button yourself) |

### Built-in browser with sign-in
**Updates & sources > Sign in & download inside SimsModHub** opens TSR, LoversLab, Patreon, Mod The Sims or CurseForge in the app's own browser window (Microsoft WebView2, built into Windows 10/11). Sign in once and it remembers you. Anything you download there is caught, checked against your game version and installed when you close the window. Patron-only Patreon posts work this way too.

Every update, whether downloaded automatically or from a file, goes through the same **Install check** against your game version and replaces the old files.

### Quick enable / disable and installing from links
* **Click a mod's picture** to turn it on or off: hovering shows a bordered "Click to disable" / "Click to enable" label.
  Clicking elsewhere on the card selects it (Ctrl/Shift-click for several).
* **Install from link** (top bar): paste a link to a mod or a whole mod pack - .zip/.rar/.7z/.package links, Dropbox,
  Google Drive, MediaFire, SimFileShare, GitHub releases, CurseForge, Patreon, Mod The Sims. It is downloaded, checked against
  your game, installed into its own folder and tracked for updates. The Sims Resource / LoversLab (and any link that turns out
  to be a web page) open in the built-in browser instead.
* **Shared folders are mod packs**: a MediaFire or Google Drive *folder* link (or a Dropbox folder) installs every mod in it as
  one pack, keeping its sub-folders, and the folder's file list is watched for updates.
* Hosts that don't report file sizes/dates (e.g. Dropbox folders) are checked by comparing the downloaded contents
  (at most every 12 hours).
* **Automatic updates**: when linked mods are checked (at start-up or with "Check all"), updates are downloaded and installed
  by themselves, one after another, if the install check finds no problems (old files go to the Recycle Bin). Turn off in Settings.
* Enabling/disabling a mod moves its settings files too (e.g. MCCC's `mc_settings.cfg`).

### Languages & translation (ðŸ”¤ in the left bar)
* **App language** â€“ English, Ð ÑƒÑÑÐºÐ¸Ð¹, FranÃ§ais, Deutsch, EspaÃ±ol, PortuguÃªs, Polski, Italiano and Nederlands are built in
  (Russian is hand-checked, the others are machine translations). Pick another language (Ð£ÐºÑ€Ð°Ñ—Ð½ÑÑŒÐºÐ°, TÃ¼rkÃ§e, æ—¥æœ¬èªž, â€¦) and press
  **Translate the app** to machine-translate every menu and message. Language files are plain JSON in
  `%APPDATA%\SimsModHub\lang\` (English text â†’ translation) and can be edited freely.
* **Translate mods** â€“ most mods only ship English text, so a game set to another language shows blank or English names,
  descriptions and interactions. SimsModHub reads every enabled mod's string tables, finds the ones missing in your language
  (including mods that just copy English into every language slot) and writes one small translation package per mod into
  `Mods\zzz Translations\<LANG>`. Your mods are never modified; delete a file to undo.
  * Translators: Google Translate (free, no account) or DeepL (free API key, better quality).
  * Game tokens such as `{0.SimFirstName}`, `{M0.he}{F0.she}`, `<i>`, line breaks and web links are protected; a line whose
    tokens don't survive translation stays in English so nothing breaks.
  * Translated lines are cached in `%APPDATA%\SimsModHub\translation-cache`, so re-running only translates new text.
  * The game language is read from Steam (or the EA registry key); you can choose any of the game's 17 other languages.

## Toolbox (v1.1)

The ðŸ”§ Toolbox page holds the bigger tools:

- **Profiles:** saved sets of enabled mods (story save, CC only, testing), switched in one click.
- **50/50 finder:** finds the mod that breaks your game when nothing is marked red. Each round turns off half the suspects; you play and say whether the problem is still there. All mods are restored at the end.
- **Clean up:** identical files, older versions next to newer ones, readmes, shortcuts, Thumbs.db, macOS leftovers and empty folders.
- **Undo:** installs, updates, deletes, clean-ups and bulk switches can be undone. The 20 most recent changes are kept; older ones go to the Recycle Bin.
- **Patch day:** after a game update, switch script mods off and back on as they're rebuilt. The app notices game updates by itself.
- **Health check:** game mod/script settings (can switch them on), Resource.cfg, folder depth, Tray files in Mods, broken files, OneDrive, and clearing the game cache.
- **Mod sheet:** an Excel spreadsheet of all your mods. Green = installed, grey = disabled, blue = want, red = delete/error. Add rows with download links, mark mods Delete or Disabled, or change categories in Excel, Google Sheets or LibreOffice, then apply it (Toolbox â†’ Mod sheet â†’ Check my edits) or ask your AI to.
- **Share list:** save your mods' download links to a `.smhlist.json` file; a friend opens it and installs the same mods.
- **App update:** SimsModHub updates itself from an update feed. The download must match the published SHA-256, and must be signed by the same publisher if your copy is signed. Publish a feed with `SimsModHub.exe --make-feed <exe> <download url> <feed.json> <version>`.
- **Game session report:** after you press Play and close the game, a summary names any mods that caused new errors.
- **CC pictures:** CC without a thumbnail shows its texture. Pictures are cached, so big libraries open fast.

## AI agents (Claude, ChatGPT, Cursor, ...)

Anyone can ask an AI assistant to install their mods and mod packs. SimsModHub runs headless (no window) as an **MCP server** or a **JSON command line**, using the same install checks and Undo as the app:

```
claude mcp add simsmodhub -- "C:\path\SimsModHub.exe" --mcp     # Claude Code
SimsModHub.exe --agent tools                                         # any agent with a terminal
```

**One-click setup:** Toolbox â†’ AI agents â†’ **Connect all** (or `SimsModHub.exe --connect`) adds SimsModHub to Claude Desktop, Claude Code, Cursor, Windsurf and VS Code. Config files are backed up, and broken ones are left alone. Restart the AI app and just ask it things like "install the mods in my Downloads folder".

The 28 tools include:
- status
- list_mods
- problems
- install_files
- install_url
- import_mod_list
- export_mod_list
- check_updates
- apply_updates
- set_enabled
- delete_mods
- history
- undo
- profiles
- health_check
- cleanup
- patch_day
- mod_sheet
- problem_finder

Agents can also use SimsModHub's **built-in browser** to download from sites without direct support (The Sims Resource, LoversLab, creator websites): they open the page, read it, click Download, wait for countdowns and install the file. The window opens without taking focus. Sign-ins and CAPTCHAs stay with you, and agents can't type into password, e-mail or payment fields.

See `AGENTS.md` for the rules agents follow and the full task table. A ready-made Claude skill is in `agent-skill/simsmodhub/`. Settings shows the setup lines with your exe path and Copy buttons. Close the SimsModHub window while an agent works.

## Disabling mods
Disabled mods are **moved** to `The Sims 4\Mods (off)` (keeping their folders), so the game doesn't load them. Your existing `Mods (off)` folder already shows up as disabled mods. Deleting sends files to the Recycle Bin.

## Data
Your categories, links and pictures are saved in `%APPDATA%\SimsModHub\library.json`.

## Building from source
```
cargo build --release
```
