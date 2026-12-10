# SimsModHub for AI agents

SimsModHub is a mod manager for The Sims 4 on Windows. If someone asks you
(Claude, ChatGPT, Cursor, Codex or any other agent) to install their Sims 4 mods,
CC or mod packs, set things up, or fix broken mods, use SimsModHub instead of
copying files by hand. Every change then goes through the same checks as the
app window:

- **Checked against the game:** each pack is checked against the installed game
  version and Python version, and against the mods already installed.
- **Correct placement:** files go to the right folders, scripts at most 1 folder
  deep and Tray files in `Tray`.
- **Undo:** replaced and deleted files are kept so the change can be undone.
- **Updates:** download links are remembered, so mods can update later.

It never opens a window in agent mode, except the built-in browser when you need
it to download from a site without direct support (see below).

## 1. Connect

**Easiest way:** in SimsModHub, go to **Toolbox → AI agents → Connect all**,
or run `SimsModHub.exe --connect`. This adds SimsModHub to Claude Desktop,
Claude Code, Cursor, Windsurf and VS Code if they're installed. Then restart the
AI app and just ask. If an agent with a terminal is told to "connect to
SimsModHub", it can run `"<path>\SimsModHub.exe" --connect` itself.
`--connect-status` shows what's connected, and `--disconnect` removes it again.

Or connect by hand, in one of these ways:

**MCP server.** This is the best option, for Claude Code, Claude Desktop, Cursor
and other MCP apps. Replace `C:\path\SimsModHub.exe` with the real path.
SimsModHub's Settings page shows these lines with the right path and a Copy
button.

```
claude mcp add simsmodhub -- "C:\path\SimsModHub.exe" --mcp
```

Or add it to your MCP config file (for example `claude_desktop_config.json`):

```json
{ "mcpServers": { "simsmodhub": { "command": "C:\\path\\SimsModHub.exe", "args": ["--mcp"] } } }
```

**Command line.** For any agent with a terminal:

```
"C:\path\SimsModHub.exe" --agent tools                 # list tools and their arguments
"C:\path\SimsModHub.exe" --agent status
"C:\path\SimsModHub.exe" --agent install_files "{\"paths\":[\"C:\\Users\\me\\Downloads\\MyPack.zip\"],\"dry_run\":true}"
"C:\path\SimsModHub.exe" --agent problems --out result.json   # write the JSON to a file instead
```

Every result is JSON: `{"ok": true, "result": …}` or `{"ok": false, "error": "…"}`.

## 2. Rules

1. Call `status` first. If `app_window_open` is true, ask the user to close the
   SimsModHub window, because it would overwrite your changes.
2. Install with `dry_run: true` first and show the user the check. Packs with
   verdict `wont_work` are skipped unless you pass `force: true`, and only do
   that if the user agrees.
3. Ask before deleting mods (`delete_mods`, `cleanup` with `apply`), forcing
   installs, or changing game settings (`health_check` fixes).
4. Never start or close the game yourself. In `problem_finder`, the **user**
   plays a round and tells you whether the problem is still there.
5. Don't take over the user's screen; they may be playing. Only open the
   built-in browser (`browser_open`) when the user asked you to get a mod from a
   site without direct support. It opens without taking keyboard focus.
   Close it with `browser_close` when you're done.
6. Only download from links the user gave you or from the creator's official
   page. Never use pirated or reuploaded paid content.
7. Every change returns an `undo_id`. Mention that `undo` can reverse it.
8. In the built-in browser you can never type into password, e-mail, phone
   or payment fields; the tools refuse. If a page shows `login_form` or
   `captcha`, ask the user to sign in or solve it in the browser window
   themselves, then continue with `browser_page`. Sign-ins are remembered for
   next time. Don't buy anything or click ads, and only download what the
   user asked for.

## 3. Common tasks

| The user says | Do |
|---|---|
| "Install these mods / this mod pack" (files in Downloads) | `install_files` with the paths (archives, files or folders), first with `dry_run`, then for real |
| "Install this" + a link | `install_url` (Dropbox, Google Drive, MediaFire, SimFileShare, CurseForge, Patreon, direct links). If it returns `needs_browser`, or the site isn't supported, use the built-in browser (next row) |
| "Get this mod from TSR / LoversLab / a creator's site" | `browser_open` the page → read `items` → `browser_click` the Download link (use `browser_wait` for countdown timers) → `browser_downloads` → `browser_install` with `dry_run`, then for real, with `source_url` = the mod page |
| "Set me up like my friend" (a `.smhlist.json`) | `import_mod_list` |
| "Share my mods" | `export_mod_list` |
| "My game is broken / mods are red" | `problems`, then `set_enabled` (off) or `apply_updates` for the red ones |
| "Something is broken but nothing is red" | `problem_finder` start → user plays → answer `still` true/false → repeat until `done` |
| "Update my mods" | `check_updates` then `apply_updates` |
| "The game just patched" | `patch_day` start → `check_updates`/`apply_updates` → `patch_day` enable_rebuilt |
| "Clean up my Mods folder" | `cleanup` (report) → ask → `cleanup` with `apply: true` |
| "Mods don't load at all" | `health_check`, then the fix it names (e.g. `resource_cfg`, `enable_cc`) |
| "CC-only / story setup" | `profiles` save / apply |
| "Undo that" | `history`, `undo` |
| "Make me a spreadsheet of my mods" | `mod_sheet` create: an .xlsx where green = installed, grey = disabled, blue = want, red = delete/error |
| "Apply my mod sheet" (user edited it) | `mod_sheet` read → show the plan → `mod_sheet` apply |
| "Add this mod to my list for later" | `mod_sheet` add (name + url) |

## Tools

`status`, `list_mods`, `problems`, `install_files`, `install_url`,
`import_mod_list`, `export_mod_list`, `check_updates`, `apply_updates`,
`set_enabled`, `delete_mods`, `history`, `undo`, `profiles`, `health_check`,
`cleanup`, `patch_day`, `mod_sheet`, `problem_finder`, and for the built-in
browser `browser_open`, `browser_page`, `browser_click`, `browser_type`,
`browser_go`, `browser_wait`, `browser_downloads`, `browser_install`,
`browser_close`. Run `--agent tools` for the full
argument lists.
