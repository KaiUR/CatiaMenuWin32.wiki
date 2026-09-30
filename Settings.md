# Settings

Open via **☰ Menu → File → Settings...** or the **⚙** toolbar button.

![Settings Dialog](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Settings_Dialog_V2.1.0.128.PNG)

The Settings dialog has six tabs: General, Sync, Console, Window, Quick Bar and Command Palette.

---

## General tab

### Python Interpreter

Full path to `python.exe`. Click **Browse...** to locate it. If left blank the app auto-detects Python from your PATH and common installation locations.

To use a **virtual environment**, browse to `python.exe` inside the venv's `Scripts` folder — for example `C:\My_Venv\Scripts\python.exe`. The app calls Python directly by full path, so the venv does not need to be activated in a terminal. After pointing to a new environment, click **↓ Deps** to install the required packages into it.

**Create venv button:** Click **Create venv** to automatically create a virtual environment at `%APPDATA%\CatiaMenuWin32\venv` using the Python executable currently shown in the path field. On success, the path field is updated to point to the new environment's `python.exe`. Click OK to save, then click **↓ Deps** to install packages into it.

See [Installation — Virtual Environment](Installation#using-a-virtual-environment-optional) for full setup steps.

### Script Cache Folder

Where downloaded scripts are stored locally. Defaults to `%APPDATA%\CatiaMenuWin32\scripts`. Click **Browse...** to change it.

### GitHub Token

Optional Personal Access Token. Increases the GitHub API rate limit from 60 to 5,000 requests/hour and is required for private repositories. Each sync uses one API request per GitHub source, so the unauthenticated limit is rarely reached.

Tick **Use token** and paste the token into the field. To generate a token: GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens. Give it read-only access to public repositories.

---

## Sync tab

| Setting | Default | Description |
|---------|---------|-------------|
| Sync on startup | On | Download latest scripts when the app starts |
| Always download latest before running | Off | Always fetch newest script before execution |
| Check for updates on startup | On | Notify when a newer app version is available |
| Auto-install updates | On | Download and install new versions automatically; also applies when using **Help → Check for Updates…** manually. A download is installed only if it is signed with the same key as the installed version — see [Auto Update](Auto-Update#signature-check) |
| Auto-refresh every N hours | 6 | Background sync interval (0 = disabled) |
| Show cached scripts when offline | Off | When on, previously synced scripts are displayed if GitHub cannot be reached; an amber status bar warning is shown. When off (default), no buttons appear if the startup sync fails |

---

## Console tab

| Setting | Default | Description |
|---------|---------|-------------|
| Show Python console | Off | Open a visible console when running scripts |
| Keep console open | On | Keep console open after script finishes (`cmd /k` mode) |
| Keep Deps console open | Off | Keep dependency install window open until manually closed |
| Repeat on double-click (main window) | On | Enable [repeat mode](User-Guide#repeat-script-on-double-click) for scripts in the main window |
| Check a script's dependencies before running it | On | Check the packages in the script's `dependencies` list before each run — see [Dependency Check](User-Guide#dependency-check). Stored as `Options\CheckDependencies` |

---

## Window tab

| Setting | Default | Description |
|---------|---------|-------------|
| Always on Top | On | Keep main window above other applications |
| Minimize to Tray | On | Hide to system tray instead of taskbar when minimised |
| Start with Windows | On | Launch automatically at login via registry autorun (unavailable in [portable mode](Installation#portable-mode), which never touches the registry) |
| Start Minimized | On | Start hidden in the tray |
| Theme | System | Dark, Light, or follow Windows setting |
| Sort Scripts | Default Order | Default, Alphabetical, By Date, or Most Used |
| Tint local and extra-repo script buttons differently | On | Applies a subtle background tint to buttons based on their source: warm rose for local folders, cool green for extra GitHub repositories, no tint for the built-in repository. When offline with cached scripts enabled, this changes to red (built-in) and dark orange-red (extra repos) to indicate stale data; local scripts are never tinted red. |
| Mark new and updated scripts with a dot | On | Green dot on new scripts, blue on updated ones, and a dot on their tabs — see [New & Updated Badges](User-Guide#new--updated-badges). Also toggled via **☰ Menu → View → Show New/Updated Badges** |

> **Note:** Theme, Always on Top, Window behaviour, and Sort Scripts are also accessible via **☰ Menu → View** and **☰ Menu → Window** without opening Settings.

---

## Quick Bar tab

| Setting | Default | Description |
|---------|---------|-------------|
| Enable Quick Launch Bar | On | Show the floating icon toolbar |
| Orientation | Vertical | Vertical (stacked column) or Horizontal (row) |
| Stay on Top with Target App | On | Auto-elevate bar when the target app is in the foreground |
| Target App | `CATIA V5` | Window-title substring to watch; empty = always visible, no topmost |
| Target Exe | `CNEXT.exe` | Process executable name to match alongside Target App; click **Browse…** to pick via file dialog; empty = any process |
| Repeat on double-click (Quick Bar) | On | Enable [repeat mode](User-Guide#repeat-script-on-double-click) for Quick Bar buttons |
| Enable global hotkey | On | Register the system-wide [show/hide hotkey](User-Guide#showhide-hotkey) |
| Hotkey modifiers | Ctrl + Shift | Ctrl, Alt, Shift and/or Win — at least one is required |
| Hotkey key | `Q` | A–Z, 0–9 or F1–F12 |

### Show / Hide Hotkey

The hotkey toggles the bar from any application, so you can dismiss and restore it without leaving CATIA. It flips the same setting as **Enable Quick Launch Bar**, so both menus and this checkbox always agree, and the state persists across restarts. The current combination is shown next to **Enable Quick Bar** in the View menu and the bar's right-click menu.

At least one modifier is required — without one, the key would be captured in *every* application, so the dialog will not accept the combination. If another application already owns the combination, Windows refuses to register it and the status bar tells you.

Avoid Ctrl+Alt combinations on keyboards with an AltGr key: Windows treats Ctrl+Alt as AltGr, so Ctrl+Alt+Q blocks AltGr+Q — the `@` key on German keyboards. The default was therefore changed from Ctrl+Alt+Q to **Ctrl+Shift+Q** in v3.0.0; an unchanged old default is moved automatically once, on the first start after updating.

The bar is sourced from your ⭐ Favourites tab. Right-click the bar for its own context menu, or access all options via **☰ Menu → View → Quick Bar**.

See [User Guide — Quick Launch Bar](User-Guide#quick-launch-bar) for full behaviour details.

---

## Command Palette tab

| Setting | Default | Description |
|---------|---------|-------------|
| Enable system-wide hotkey | On | Register a hotkey that opens the [command palette](User-Guide#command-palette) from any application |
| Hotkey modifiers | Ctrl | Ctrl, Alt, Shift and/or Win — at least one is required |
| Hotkey key | `K` | Space, A–Z, 0–9 or F1–F12 |

While registered, the combination is captured in **every** application — Ctrl+K also inserts a link in Word and Outlook, focuses the search box in browsers, and starts chords in VS Code. Untick the hotkey or choose another combination if you need Ctrl+K elsewhere; **Ctrl+K** inside this app keeps working either way. The combination must differ from the Quick Bar hotkey (the dialog refuses a clash), and Ctrl+Alt combinations should be avoided on keyboards with an AltGr key. If another application already owns the combination, the status bar says so.

The settings are stored as `Palette\HotkeyEnabled`, `Palette\HotkeyMods` and `Palette\HotkeyKey`, and the badge option as `Options\ShowBadges`; all are included in export/import under **Options, theme, window & Quick Bar**.

---

## Reset to Defaults

The **Reset to Defaults** button resets all settings to their factory defaults. Script sources (extra repos and local folders) are not affected.

---

## Export / Import Settings

The **Export...** and **Import...** buttons at the bottom of the dialog let you back up and restore your configuration selectively.

Both buttons open a selection dialog divided into three sections:

**General settings** — three independent checkboxes:

| Checkbox | What it covers | Shareable? |
|---|---|---|
| **Python path** | Path to the Python executable | No — machine-specific |
| **Cache folder** | Path to the script cache directory | No — machine-specific |
| **Options, theme, window & Quick Bar** | All sync, console, and display options; theme; window behaviour; Quick Bar preferences | Yes — portable |

**Extra Repositories** and **Local Folders** — each item listed with its own checkbox so you pick exactly which sources to transfer.

**Tokens** — one checkbox per available token (GitHub account token + one per repo that has a token). Uncheck any you do not want to include.

**Export...** — choose what to include, then pick a destination `.ini` file.

**Import...** — choose a source `.ini` file first, then the dialog shows what is available in that file. Repos and local folders are **appended** to your current sources — nothing is removed or replaced. Duplicate URLs/paths are skipped silently; if a duplicate repo carries a token you are prompted to keep the existing or imported one. Settings take effect immediately and the dialog closes. `prefs.ini` (favourites, notes, run counts) is never affected.

> **Tip:** To share portable preferences with a colleague, uncheck **Python path** and **Cache folder** before exporting. They get your options, theme, and Quick Bar settings without machine-specific paths.
