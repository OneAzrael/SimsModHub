---
name: simsmodhub
description: Install, update, check and organize The Sims 4 mods, CC and mod packs with SimsModHub. Use when the user asks to install Sims 4 mods or custom content (files, zips, download links or a shared mod list), fix broken or red mods, find which mod breaks their game, update mods after a patch, or clean up their Mods folder.
---

# Sims 4 mods with SimsModHub

SimsModHub checks every install against the user's game, puts files in the right
folders, and keeps everything undoable. Use its tools instead of copying files
into `Documents\Electronic Arts\The Sims 4\Mods` yourself.

## Connecting

- If the `simsmodhub` MCP tools are available, use them.
- Otherwise run `SimsModHub.exe --agent <tool> "<json args>"`. The exe is wherever
  the user keeps it; ask them if you can't find it. Results are JSON.
- To connect, run `"<path>\SimsModHub.exe" --connect` (or the user clicks Toolbox → AI agents → Connect all), then restart the AI app.

## Workflow

1. `status`. If `app_window_open` is true, ask the user to close the SimsModHub window first.
2. Installing:
   - files, zips or folders: `install_files`;
   - links: `install_url`;
   - a friend's `.smhlist.json`: `import_mod_list`.

   Always run with `dry_run: true` first and summarize the check: verdict and
   warnings for each pack. Then install for real.
3. Packs whose verdict is `wont_work` are skipped. Explain why, and pass
   `force: true` only if the user insists.
4. Afterwards run `problems` and report any red mods.
   For sites without direct support (TSR, LoversLab, creator websites), use the built-in browser:
   `browser_open` → `browser_click` the Download link (`browser_wait` for countdowns) → `browser_install`.
   If a page needs a sign-in or CAPTCHA, the user does it in that window. You can't type passwords.
5. Mod spreadsheet: `mod_sheet` create makes an Excel file (green = installed, grey = disabled, blue = want, red = delete/error).
   When the user says they edited it, run `mod_sheet` read, show the plan, then `mod_sheet` apply.

## Be careful

- Ask before `delete_mods`, `cleanup` with `apply`, or `health_check` fixes that edit game settings.
- Never launch or close The Sims 4 and never open windows. The user may be playing.
  In `problem_finder` the user plays each round and answers.
- Only use download links the user provided or official creator pages. No pirated or paid-reupload content.
- Every change returns an `undo_id`. `undo` reverses it.

See `AGENTS.md` next to SimsModHub.exe for the full task table.
