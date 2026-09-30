# Script Management

## Favourites

Right-click any script → **Add to Favourites** to pin it to a dedicated **⭐ Favourites** tab at the top of the tab bar.

- The tab only appears when you have at least one favourite
- It disappears automatically when all favourites are removed
- Favourites are stored in `%APPDATA%\CatiaMenuWin32\prefs.ini` and persist across restarts and syncs

To remove: right-click the script → **Remove from Favourites**.

## Search / Filter

The filter bar below the toolbar filters scripts in the current tab in real time by name or purpose. Case-insensitive — searching `iges` matches `IGES Export Curve AXIS`.

## Command Palette

Press **Ctrl+K** to search **every** tab at once: type part of a script's name (letters in order — `expcsv` finds *Export Properties To CSV*), then **Enter** to run, **Shift+Enter** for Run with Arguments, **Ctrl+Enter** for Script Details, or **Esc** to close. Most-used scripts are listed first. Ctrl+K is registered system-wide by default, so it also works while CATIA has focus; configure it in [Settings → Command Palette](Settings#command-palette-tab). See [User Guide — Command Palette](User-Guide#command-palette).

## New & Updated Badges

A **green dot** marks a script that is new since you last looked and a **blue dot** one that was updated; tabs containing either get a small dot. Running the script or opening its details clears it; **☰ Menu → View → Mark All Scripts as Seen** clears them all, and **☰ Menu → View → Show New/Updated Badges** turns them off. See [User Guide — New & Updated Badges](User-Guide#new--updated-badges).

## Sorting

**☰ Menu → View → Sort Scripts** offers four modes:

| Mode | Description |
|------|-------------|
| Default Order | Order from GitHub API or disk |
| Alphabetical | A–Z by script name |
| By Date | Most recent first (from script header `Date:` field) |
| Most Used | Scripts you run most often appear first |

The sort mode is saved in Settings and applied on next launch.

## Script Details

Right-click any script → **Script Details...** to see a full details dialog:

![Script Details](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Script_Details_V2.1.0.128.PNG)

- Name, Purpose, Author, Version, Date
- Code environment (e.g. Python 3.10.4, PyCATIA 0.8.3)
- CATIA release compatibility
- Full description and requirements
- Change history (from the script's `Change:` block, oldest first)
- Local cache path
- Your personal note
- Favourite and Hidden toggles

Opening the details clears the script's new/updated badge.

## Script Notes

Right-click any script → **Add Note...** or **Edit Note...** to attach a personal note. Notes are visible in Script Details and stored in `prefs.ini`.

## Run with Arguments

Right-click any script → **Run with Arguments...** to pass custom command line arguments, typed exactly as after `python script.py` (quotes group words into one argument). The run is SHA-verified, dependency-checked, logged to the Script Output Log, and can be ended with **■ Stop**, like a normal click.

If the script declares its parameters in an `Args:` header block, the dialog shows a form — a text box per `str`/`int`/`float` parameter, a checkbox per `bool`, a drop-down per `[a|b|c]` choice — and remembers the values you used last for that script. See [User Guide — Run with Arguments](User-Guide#run-with-arguments) and [Writing Scripts](Writing-Scripts#header-rules).

## Drag and Drop

Drop a `.py` file on the main window to run it once, or drop a folder to add it as a local script folder. See [User Guide — Drag and Drop](User-Guide#drag-and-drop).

## Hiding Scripts

Right-click any script → **Hide Script** removes it from view without deleting it.

- Hidden scripts persist across syncs and restarts
- To restore: **☰ Menu → File → Manage Hidden Scripts**
- Select a script and click **Unhide**, or click **Unhide All**

## Open Executable Folder

**☰ Menu → File → Open Executable Folder** opens the folder containing the `.exe` in Windows Explorer. Useful for scripts that write output files next to the executable.
