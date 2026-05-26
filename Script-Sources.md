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

## Local Script Folders

Add a folder on your machine containing subfolders with `.py` files:

```
My_Scripts\
  Any_Document_Scripts\my_script.py
  Part_Document_Scripts\another.py
```

Local scripts run directly from disk — no downloading or SHA verification.

## Enable / Disable

Each source can be individually enabled or disabled without removing it. Disabling a source and pressing **Refresh** immediately removes its scripts from the UI.

## Removing a Source

Removing an extra GitHub repository also deletes its cached scripts from disk. Local folder sources are removed from the list only — files on disk are not deleted.

## Setup / Dependencies

If a source has a `setup/requirements.txt` file, clicking **↓ Deps** will install and upgrade those packages via `pip install --upgrade`. The `setup/` folder never becomes a script tab.

## Rate Limits

Without a GitHub token, the API allows 60 requests per hour. On office or shared networks this may be reached quickly. Add a token in [Settings](Settings) to raise the limit to 5000 requests per hour.

Each source uses its own token (or falls back to the global token in Settings). If the built-in repository fails to connect, extra repositories and local folders are still synced independently.
