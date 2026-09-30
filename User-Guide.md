# User Guide

## The Interface

![Main App Dark Mode](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Main_App_DarkMode_V2.1.0.128.PNG)

```
┌──────────────────────────────────────────────────────────────────┐
│  CATIA Macro Menu                                      -  [ ]  x │
├──────────────────────────────────────────────────────────────────┤
│  [Menu] [Refresh] [Settings] [Deps] [Stop] [Log]    v2.2.0.xxx   │
├──────────────────────────────────────────────────────────────────┤
│  Filter scripts...                                               │
├──────────────────────────────────────────────────────────────────┤
│ <  * Favourites  |  Any Document Scripts  |  Part Doc Scripts  > │
├──────────────────────────────────────────────────────────────────┤
│  >  Rename Hybrid Shapes                                    [i]  │
│     Renames multiple hybrid shapes in one go.                    │
│  >  Batch Isolate Geometric Set                             [i]  │
│     Isolate every element in a geometric set as a datum.         │
│  >  Check Duplicate Names In Geometric Set                  [i]  │
│     Scan a geometric set for elements that share a name.         │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│  Sync complete. +5/-0 folders, +71/-0 scripts, 0 updated.        │
└──────────────────────────────────────────────────────────────────┘
```

### Toolbar

| Button | Action |
|--------|--------|
| ☰ Menu | Access all app functions |
| ↻ Refresh | Re-sync scripts from all sources |
| ⚙ Settings | Open the settings dialog |
| ↓ Deps | Install/update Python dependencies |
| ■ Stop | Stop the currently running background script (disabled when idle) |
| ≡ Log | Open the script output log window to view stdout/stderr from background runs |

The top-right of the toolbar shows the current version and an update notification if a newer version is available.

### Search Bar

![Search Filter](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Search_V2.1.0.128.PNG)

The filter bar below the toolbar filters scripts in the current tab in real time. Type any text to filter by name or purpose. Clear it to show all scripts. Filtering is case-insensitive — searching `iges` matches `IGES Export Curve AXIS`.

### Tab Bar

Each tab corresponds to a script folder from the repository. Click a tab to switch categories. When more tabs exist than fit the window, ◄ ► arrows appear. Use the mouse wheel over the tab bar to scroll.

A small blue dot in a tab's top-right corner means it contains [new or updated scripts](#new--updated-badges).

Tabs with no visible scripts are hidden automatically. If every script in a tab is hidden, the tab disappears from the bar and the app switches to the next available tab. The tab reappears as soon as any script in it is unhidden.

### Script Buttons

- **Left-click** the button to run the script
- **Hover** the `i` badge on the right to see the script tooltip (Purpose, Author, Version, Date, Description, latest change)
- **Right-click** for the full context menu
- A green dot marks a new script, a blue dot an updated one — see [New & Updated Badges](#new--updated-badges)

When **Tint local and extra-repo script buttons differently** is enabled in **Settings → Window** (default: On), button backgrounds are tinted based on the script's source:

| Tint | Source |
|------|--------|
| Warm rose | Script is from a local folder source |
| Cool green | Script is from an extra GitHub repository |
| No tint | Script is from the built-in KaiUR/Pycatia_Scripts repository |

The same tinting applies to Quick Launch Bar buttons.

When the app is **offline** and **Show cached scripts when offline** is enabled, tinting switches to indicate stale data:

| Tint | Source |
|------|--------|
| Red | Script is from the built-in KaiUR/Pycatia_Scripts repository |
| Dark orange-red | Script is from an extra GitHub repository |
| Unchanged | Script is from a local folder (always current, never tinted red) |

### Status Bar

Shows sync progress, script launch status, and exit codes at the bottom of the window. When the app is offline and **Show cached scripts when offline** is enabled in Settings → Sync, the status bar displays an amber warning indicating that the scripts shown may be out of date. Script buttons are also tinted red/orange-red to make the offline state visible at a glance.

---

## First Launch

On first launch the app will:

1. Create `%APPDATA%\CatiaMenuWin32\` to store settings and cached scripts
2. Auto-detect your Python installation
3. Sync scripts from the built-in `KaiUR/Pycatia_Scripts` repository
4. Display scripts as clickable buttons organised by tab

If sync fails with no internet, no script buttons appear by default. Enable **Show cached scripts when offline** in Settings → Sync to display previously synced scripts with an amber status bar warning instead. On a corporate network, see [GitHub Token](#github-token).

---

## Running Scripts

Click any script button to run it. The app will:

1. Verify the script SHA hash against GitHub to confirm it has not been tampered with
2. [Check the packages it depends on](#dependency-check)
3. Launch Python with the script path
4. Show the status in the status bar

You can also [drop a `.py` file](#drag-and-drop) on the window to run it once.

### Console Options

Configurable in Settings:

- **Show console** — opens a visible Python console when the script runs
- **Keep console open** — window stays open after the script finishes so you can read output and errors
- Without Show console, scripts run silently in the background

### Running Script Highlight

When a script is running in background mode (no console), the button turns **green** — border, left accent bar, and label text — for the duration of the run. The highlight clears automatically when the script exits or is stopped.

### Stopping a Running Script

Click the **■ Stop** button in the toolbar (or press `Escape`) to terminate a script that is currently running in the background. The button is enabled only while a script is running and returns to the disabled (greyed) state once the script exits or is stopped. Use this if a script hangs or runs longer than expected.

Stop ends the script **and every process it started** — for example a helper tool or a second Python process launched with `subprocess`. Processes a script deliberately leaves running when it finishes normally are not affected.

Only one background script runs at a time: **starting another script stops the one that is running**, so ■ Stop always refers to the script that is actually running. The stopped run's log section ends with `--- Stopped: another script was started. ---`.

There is no time limit — a script can run for as long as it needs, and the button stays green until it finishes or you stop it.

> **Note:** Only background (no-console) runs can be stopped this way. If **Show console** is enabled, close the console window directly or press `Ctrl+C` inside it.

### Script Output Log

When scripts run in background mode (no console), all stdout and stderr output is captured and shown in the **Script Output Log** window.

- Click **≡ Log** in the toolbar to open the log window at any time — even before a script runs or after it finishes.
- Each run is framed by a **header** and a **completion footer**:
  ```
  === ScriptName  (HH:MM:SS) ===
  ... script output ...
  --- Finished successfully. ---
  ```
  The footer reads `--- Stopped by user. ---` if stopped via **■ Stop**, `--- Stopped: another script was started. ---` if starting another script ended it, or `--- Exited with code N. ---` for a non-zero exit.
- **Syntax highlighting** colours output lines automatically:
  - Header lines (`===`) → accent blue
  - `--- Finished successfully. ---` → green
  - `--- Stopped by user. ---` → amber
  - `--- Exited with code N. ---` → red
  - Lines containing `Error`, `Exception`, `Traceback`, `Fatal` → red
  - Lines containing `Warning` → amber
- Output is **buffered internally** — nothing is lost if the window is closed during a run.
- The window follows the current dark/light theme and uses a Consolas monospace font.

**Log window controls:**

- **Right-click** anywhere in the log area for a context menu:
  - **Copy** — copies selected text to the clipboard (grayed when nothing is selected)
  - **Select All** — selects all log text
  - **Clear log** — clears the log
- **Save log...** — saves the full session buffer to a UTF-8 text file via a Save As dialog
- **Clear** — clears the log from both the window and the internal buffer; new output will still be captured afterwards

> **Note:** Output is only captured in background mode. When **Show console** is enabled in Settings, output appears in the console window instead.

---

## Favourites

Favourites give you quick access to the scripts you use most often.

**To add a favourite:**
- Right-click any script button → **Add to Favourites**
- Or open **Script Details...** → tick the **Favourite** checkbox → click OK

A dedicated **⭐ Favourites** tab appears at the far left of the tab bar as soon as you have at least one favourite. It disappears automatically when all favourites are removed.

**To remove a favourite:**
- Right-click the script → **Remove from Favourites**
- Or open **Script Details...** → untick the **Favourite** checkbox → click OK

Favourites are also the source for the [Quick Launch Bar](#quick-launch-bar) — every favourited script automatically appears as a button on the floating bar.

Favourites are stored in `%APPDATA%\CatiaMenuWin32\prefs.ini` and persist across restarts and syncs.

---

## Search / Filter

A filter bar sits below the toolbar. Type any text to instantly filter the scripts in the current tab by name or purpose. Clear the box to show all scripts again. Filtering is case-insensitive.

---

## Script Details

Right-click any script → **Script Details...** to open a full details dialog.

![Script Details](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Script_Details_V2.1.0.128.PNG)

The dialog shows:
- Script name, purpose, author, version, date
- Code environment and CATIA release
- Full description and requirements
- **Changes** — the script's change history from its `Change:` block, oldest first
- Local cache path
- Your personal note
- Favourite and Hidden toggles

Changes to the note, favourite, and hidden state are saved when you click OK. Opening the details also clears the script's [new/updated badge](#new--updated-badges).

---

## Hiding Scripts

Hiding a script removes it from view without deleting it from the cache.

**To hide a script:**
- Right-click any script → **Hide Script**
- Or open **Script Details...** → tick the **Hidden** checkbox → click OK

Hidden scripts remain in the cache and will not reappear after a sync. If every script in a tab is hidden, the tab itself disappears from the tab bar automatically.

**To unhide scripts:**
1. Go to **☰ Menu → File → Manage Hidden Scripts**
2. Select one or more scripts from the list
3. Click **Unhide** to restore selected scripts, or **Unhide All** to restore everything

The tab reappears automatically as soon as any script in it is unhidden.

---

## Script Notes

Right-click any script → **Add Note...** (or **Edit Note...**) to attach a personal note. Notes are visible in the Script Details dialog and stored in `%APPDATA%\CatiaMenuWin32\prefs.ini`.

---

## Run with Arguments

Right-click any script → **Run with Arguments...** to pass custom command line arguments when running the script.

Type the arguments exactly as you would after `python script.py` on a command line — for example `--tolerance 0.01 "My Part"`. Quotes group words into one argument. The script then runs just like a normal click: it is SHA-verified, its dependencies are checked, its output goes to the [Script Output Log](#script-output-log), the button turns green, and **■ Stop** ends it.

**Parameter form.** If the script declares its parameters in an `Args:` header block (see [Writing Scripts](Writing-Scripts#header-rules)), the dialog shows one labelled field per parameter instead of a single text box:

| Parameter type | Field | Passed to the script as |
|----------------|-------|-------------------------|
| `str` (default) | Text box | `--name value` (omitted when empty) |
| `int` / `float` | Text box — checked when you click **Run**; use `.` as the decimal point | `--name 3` / `--name 0.01` |
| `bool` | Checkbox | `--name` when ticked, nothing when not |
| `[a\|b\|c]` | Drop-down list | `--name b` |

Values containing spaces or quotes are quoted automatically. The free-text box stays below the form as **Additional arguments**, appended unchanged. Each field starts with the value you used last time for that script (stored in `prefs.ini`), or the header's default the first time; scripts without an `Args:` block also remember their last arguments.

---

## Dependency Check

Before a script runs, the packages it lists in its header's `dependencies = [...]` block are checked against the Python interpreter that will run it — including version limits such as `pycatia>=0.8` or `pywin32<310`.

If everything is installed the script simply runs. If something is missing or the wrong version, a prompt lists it and lets you choose:

| Button | Result |
|--------|--------|
| **Yes** | Installs the listed packages with `pip install` in a console window, checks again, then runs the script. The console only stays open if pip fails, so you can read the error. If a package is still missing afterwards, the script does not run. |
| **No** | Runs the script anyway |
| **Cancel** | Does not run the script |

- A check that passed is remembered (for that interpreter and list) until you click **↓ Deps** or save the Settings dialog, so it only costs time the first time a script runs.
- If the check itself cannot run (for example Python fails to start), the script is not blocked.
- Scripts without a `dependencies` block are never checked. Turn the check off in **Settings → Console → Check a script's dependencies before running it**.

---

## Drag and Drop

- **Drop a `.py` (or `.pyw`) file** on the main window to run it once — for example to try a script before adding it to a source. It runs like a script button: its dependencies are checked, its output goes to the [Script Output Log](#script-output-log) and **■ Stop** ends it. There is no download or SHA check, because you chose the file yourself. If several files are dropped, only the first one runs.
- **Drop a folder** to add it as a [local script folder](Script-Sources#local-script-folders): the app asks for confirmation, saves it to your sources and re-syncs, so its subfolders appear as tabs.

---

## Command Palette

Press **Ctrl+K** (or **☰ Menu → Run → Command Palette...**) to find and run any script from the keyboard, without switching tabs.

- Type part of a script's name — the letters only need to appear **in order**, so `expcsv` finds *Export Properties To CSV*. Matches at word starts and runs of consecutive letters rank higher; if nothing matches the name, the purpose line is searched too.
- With an empty search box every script is listed, most-used first.
- Each row shows the script name, its tab and its purpose, plus the [new/updated dot](#new--updated-badges). Hidden scripts are not listed; each favourite appears once.

| Key | Action |
|-----|--------|
| `↑` `↓` `Page Up` `Page Down` | Move the selection |
| `Enter` (or double-click) | Run the selected script |
| `Shift+Enter` | [Run with Arguments](#run-with-arguments) |
| `Ctrl+Enter` | Open [Script Details](#script-details) |
| `Esc` (or click elsewhere) | Close the palette |

**Ctrl+K is registered system-wide by default**, so it opens the palette from any application — including CATIA — even when the main window is in the tray. While registered, Ctrl+K is captured in every other program too (Word and Outlook use it to insert a link, browsers to focus search, VS Code to start a chord); untick it or choose another combination in [Settings → Command Palette](Settings#command-palette-tab). Inside this app Ctrl+K always works.

---

## New & Updated Badges

After a sync, scripts that changed since you last looked are marked with a dot at the right end of the button:

| Dot | Meaning |
|-----|---------|
| 🟢 Green | **New** — the script appeared since you last looked |
| 🔵 Blue | **Updated** — the script's content changed since you last looked |

A tab that contains any badged script shows a small blue dot in its top-right corner. The tooltip shows the badge and the script's **latest change** from its `Change:` block; [Script Details](#script-details) lists the full history.

A badge clears when you **run** the script or **open its details**. **☰ Menu → View → Mark All Scripts as Seen** clears every badge, and **☰ Menu → View → Show New/Updated Badges** (or **Settings → Window**) turns them off.

- On the first start — a fresh install, or the first start after updating to v3.0.0 — everything already present counts as seen.
- Badges compare each script's Git SHA with the one recorded when you last saw it (`prefs.ini`), so they cover the built-in and extra GitHub repositories. Local-folder scripts are never badged.

---

## Opening Scripts

The right-click context menu provides three options for opening script files directly:

| Option | Available for | Action |
|--------|--------------|--------|
| **Open Script Location** | All scripts | Opens the folder containing the script in Windows Explorer |
| **Open with Default App** | All scripts | Opens the script file with the Windows default application for its file type |
| **Open in Editor** | Local folder scripts only | Opens the script in the registered editor for the file type (e.g. VS Code, Notepad++, IDLE) |

> **Note:** For GitHub-synced scripts, edits made to the cached file will be overwritten on the next sync. Use **Open in Editor** on local scripts to safely edit your own scripts.

---

## Sorting Scripts

**☰ Menu → View → Sort Scripts** offers four sort modes:

| Mode | Description |
|------|-------------|
| Default Order | Order from GitHub API or disk |
| Alphabetical | A–Z by script name |
| By Date | Most recent scripts first (from script header Date field) |
| Most Used | Scripts you run most often appear first |

The sort mode is saved in Settings and applied to all tabs.

---

## Settings

Open via **☰ Menu → File → Settings...** or the **⚙** toolbar button. See the [Settings](Settings) page for full details.

![Settings Dialog](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Settings_Dialog_V2.1.0.128.PNG)

The Settings dialog has six tabs: **General**, **Sync**, **Console**, **Window**, **Quick Bar**, and **Command Palette**.

---

## Script Sources

Open via **☰ Menu → File → Sources...**. See the [Script Sources](Script-Sources) page for full details.

![Script Sources Dialog](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Script_Sources_Dialog_V2.1.0.128.PNG)

The app can load scripts from three types of sources simultaneously: the built-in `KaiUR/Pycatia_Scripts` repository, additional GitHub repositories, and local folders on your machine.

---

## Update Dependencies

Click **↓ Deps** (or **☰ Menu → Run → Update Dependencies**) to install Python packages required by the scripts.

The app runs `pip install --upgrade pip && pip install --upgrade -r requirements.txt` for each configured source that has a `setup/requirements.txt` file. Each source runs in its own console window sequentially.

Enable **Keep Update Deps console open** in Settings → Console to keep each window visible until you close it manually.

---

## Quick Launch Bar

The Quick Launch Bar is a small floating button bar giving one-click access to your favourite scripts without switching to the main window.

![Quick Launch Bar Dark](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Quick_Launch_Bar_DarkMode_v2.1.0.128.PNG) ![Quick Launch Bar Light](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Quick_Launch_Bar_LightMode_v2.1.0.128.PNG)

### Enabling

Go to **☰ Menu → View → Quick Bar → Enable Quick Bar**, or right-click the bar and tick **Enable Quick Bar**. You can also press the [show/hide hotkey](#showhide-hotkey) — **Ctrl+Shift+Q** by default — from anywhere.

### Show/hide hotkey

A system-wide hotkey toggles the bar without switching away from whatever you are working in. The default is **Ctrl+Shift+Q**, and it works while CATIA (or any other application) has focus.

The hotkey toggles the same setting as the menu item, so the tick in the View menu and the right-click menu always reflects what the hotkey did, and the state is remembered next time you start the app. The current combination is shown next to **Enable Quick Bar** in both menus.

To change it, go to **Settings → Quick Bar → Show / Hide Hotkey**:

- **Enable global hotkey** — untick to release the hotkey entirely
- **Ctrl / Alt / Shift / Win** — at least one modifier is required. A bare key would be captured in *every* application, not just this one, so the dialog will not accept a combination without a modifier
- **Key** — any letter, digit, or F1–F12

If another application has already claimed the combination, Windows refuses to register it and the status bar tells you so. Pick a different combination in that case.

**Avoid Ctrl+Alt combinations on keyboards with an AltGr key** (German, French, Nordic and others). Windows treats Ctrl+Alt as AltGr, so a Ctrl+Alt hotkey blocks the character on that key in every application — Ctrl+Alt+Q is AltGr+Q, the `@` key on German keyboards. This is why the default changed from **Ctrl+Alt+Q** to **Ctrl+Shift+Q** in v3.0.0. If your hotkey was still the old default, the app moves it to Ctrl+Shift+Q once, on the first start after updating, and tells you so; any other combination you chose is left alone.

> **Note:** If you have set a **Target App** and it is not currently on screen, the bar stays hidden until a visible target window appears — the hotkey still records your choice, and the status bar says so.

### Buttons

Each button represents one script from your ⭐ Favourites tab. The face shows the first two uppercase letters of the script name. Hover to see the full name and Purpose in a tooltip. Click to run.

When favourites exceed the visible area, **▲ ▼** (vertical) or **◄ ►** (horizontal) scroll arrows appear. The mouse wheel also scrolls.

### Moving the bar

Drag any empty area of the bar to reposition it. Position is saved to `settings.ini` automatically.

### Orientation

Switch between vertical and horizontal layouts via **☰ Menu → View → Quick Bar** or the right-click menu.

### Target app tracking

The bar tracks the state of a configured target application:

| State | Behaviour |
|-------|-----------|
| Target app has a visible window | Bar shown normally |
| All target windows minimised | Bar hides; reappears on restore |
| Target app not running | Bar hides; reappears when the app opens |
| No target configured | Bar always visible when enabled |

When **On Top with Target App** is enabled, the bar rises to always-on-top while the target app is in the foreground.

### Setting the target app

The default target is **CATIA V5**. To change it:

1. Right-click the bar → **Set Target App…**
2. Enter any substring that appears in the target window title (e.g. `SolidWorks`, `Fusion 360`)
3. Optionally enter the **Target Exe** — the process executable filename (e.g. `CNEXT.exe`) — to prevent the bar from responding to other windows whose titles share the same substring. Click **Browse…** to select the executable with a file picker instead of typing the name manually
4. Click **OK**

Clear both fields and click **OK** to disable target tracking — the bar will remain always visible with no topmost behaviour.

### Right-click menu

| Option | Description |
|--------|-------------|
| Enable Quick Bar | Toggle the bar on or off — the configured [hotkey](#showhide-hotkey) is shown alongside |
| Horizontal / Vertical | Switch orientation |
| On Top with Target App | Toggle topmost-with-target (greyed when no target set) |
| Set Target App… | Set the window-title substring and optional process executable to track |
| Reset Position | Move bar back to default position |
| Repeat on Double-Click | Toggle [repeat mode](#repeat-script-on-double-click) for Quick Bar buttons |

---

## Repeat Script on Double-Click

**Repeat mode** re-runs a script automatically after each completion, so you can run a macro repeatedly without clicking each time.

### Starting repeat mode

**Double-click** any script button in the main window, or **double-click** any button on the Quick Launch Bar.

The button turns **amber** — amber border, amber left accent bar, amber label text, and a loop symbol **↻** — so you always know which script is looping. The status bar shows:

> *Repeat: \<script name\>  •  Esc or click to stop*

### Stopping repeat mode

| Action | Result |
|--------|--------|
| Press **Escape** | Cancels repeat and stops the currently running background script |
| **Single-click the same script** | Cancels repeat; no extra run triggered |
| **Single-click a different script** | Cancels repeat and runs the new script once |
| Click **■ Stop** | Cancels repeat and terminates the current run |

### Toggling the feature

- **Main window:** **☰ Menu → Run → Repeat Script on Double-Click**, or **Settings → Console** tab
- **Quick Bar:** right-click the bar → **Repeat on Double-Click**, or **☰ Menu → View → Quick Bar → Repeat on Double-Click**, or **Settings → Quick Bar** tab

Both toggles default to **On** and are independent.

> **Note:** Repeat is not available when **Show Python console window** is enabled — console-mode scripts run attached to a terminal and completion is not tracked.

---

## System Tray

When **Minimize to Tray** is enabled, closing the window hides the app to the system tray. Double-click the tray icon to restore it. Right-click the tray icon for a menu with Restore, Refresh, and Exit options.

Enable **Start with Windows** to launch the app automatically at login. Combine with **Start Minimized** to have it start silently in the tray.

---

## Themes

Switch between dark, light, and system-default themes via **☰ Menu → View → Theme**:

- **System (default)** — follows your Windows theme setting automatically
- **Dark** — always dark regardless of Windows setting
- **Light** — always light regardless of Windows setting

---

## GitHub Token

Without a token, GitHub allows **60 requests per hour per IP address**. Each sync uses **one request per GitHub source** — the whole repository is listed at once, and an unchanged repository answers "not modified" so the cached listing is reused (without a token that reply still counts as a request). Script files are downloaded from `raw.githubusercontent.com`. A token raises the limit to **5,000 req/hr** and is required for private repositories.

To add a token: open **☰ Menu → File → Settings...** → General tab → tick **Use token** and paste it in. See [Settings](Settings) for full details.

> **Office / shared network users:** All users behind the same public IP share the 60/hr limit. Each user should set their own token.

---

## In-App Help

Press **F1** or go to **☰ Menu → Help → Help Contents** to open the built-in help window. The window has a topic list on the left and formatted content on the right. A coloured header strip above the content shows the current topic name at a glance. It is resizable and stays open while you work.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `F1` | Open Help |
| `F5` | Refresh + Sync |
| `F9` | Run last script |
| `Ctrl+K` | Open the [command palette](#command-palette) — works from any application; configurable |
| `Ctrl+Shift+Q` | Show / hide the [Quick Launch Bar](#showhide-hotkey) — works from any application; configurable |
| `Ctrl+Tab` | Next tab |
| `Ctrl+Shift+Tab` | Previous tab |
| `Escape` | Cancel repeat mode and stop running script (when active) |

---

## Writing Scripts

See the [Writing Scripts](Writing-Scripts) wiki page for the full guide on creating compatible scripts, including the required header format, folder structure, naming conventions, and persistent data pattern.
