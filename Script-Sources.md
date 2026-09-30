# Script Sources

Open via **☰ Menu → File → Sources...**

![Script Sources Dialog](https://raw.githubusercontent.com/KaiUR/CatiaMenuWin32/main/docs/images/Script_Sources_Dialog_V2.1.0.128.PNG)

The app can load scripts from three types of sources simultaneously.

## Built-in Repository

The `KaiUR/Pycatia_Scripts` repository is the default primary source. If you want to use the app with your own scripts only — or as a general Python script launcher unrelated to CATIA — you can disable it:

1. Open **☰ Menu → File → Sources...**
2. Uncheck **Enable built-in repository (KaiUR/Pycatia_Scripts)** at the top of the dialog
3. Click **OK**
4. Click **↺ Refresh** — the built-in scripts are removed from all tabs immediately

The cache is kept on disk. Re-check the box and refresh to restore the built-in scripts at any time.

## Additional GitHub Repositories

Add any public or private GitHub repository that uses the same folder structure:

1. Click **Add...** under Additional GitHub Repositories
2. Enter the full URL: `https://github.com/owner/repo`
3. Enter the branch name (defaults to `main`)
4. Optionally add a Personal Access Token for private repos or higher rate limits
5. Click OK

Scripts from multiple repositories with the same folder name are merged into one tab.

The repository is synced from the **branch you enter** — both the file list and the downloads come from it. A script whose cached copy is missing or differs from the listed SHA is downloaded; a script removed from the repository is also deleted from the cache on the next successful sync.

## Local Script Folders

Add a folder on your machine containing subfolders with `.py` files:

```
My_Scripts\
  Any_Document_Scripts\my_script.py
  Part_Document_Scripts\another.py
```

Local scripts run directly from disk — no downloading or SHA verification. You can also add a local folder by **dragging it onto the main window**. They are never marked with the [new/updated badges](User-Guide#new--updated-badges), because they have no SHA to compare.

## Enable / Disable

Each source can be individually enabled or disabled without removing it. Disabling a source and pressing **Refresh** immediately removes its scripts from the UI.

## Removing a Source

Removing an extra GitHub repository also deletes its cached scripts from disk. Local folder sources are removed from the list only — files on disk are not deleted.

## Setup / Dependencies

If a source has a `setup/requirements.txt` file, clicking **↓ Deps** will install and upgrade those packages via `pip install --upgrade`. The `setup/` folder never becomes a script tab. For GitHub sources the cached `requirements.txt` is refreshed on every sync where it changed.

## How Sync Works

Each GitHub source is listed with **one request** to the Git Trees API (`/repos/{owner}/{repo}/git/trees/{branch}?recursive=1`), which returns every file and its SHA at once. Only `.py` files directly inside a top-level folder become scripts; `setup/` and folders starting with `.` are skipped.

The listing's ETag is saved in `%APPDATA%\CatiaMenuWin32	rees\` and sent back on the next sync: if the repository has not changed, GitHub answers *304 Not Modified* and the saved listing is reused. Script files are then downloaded from `raw.githubusercontent.com` only when they changed.

If GitHub reports the listing as truncated (a repository with around 100,000 files or more), that source is skipped with a status-bar message rather than synced from an incomplete list.

## Rate Limits

Without a GitHub token, the API allows 60 requests per hour. Each sync costs one request per GitHub source (a *304 Not Modified* reply still counts when no token is set). On office or shared networks, where everyone shares the limit, it can still be reached. Add a token in [Settings](Settings) to raise the limit to 5000 requests per hour.

Each source uses its own token (or falls back to the global token in Settings). If the built-in repository fails to connect, extra repositories and local folders are still synced independently.
