# Script Sources

Open via **☰ Menu → File → Sources...**

The app can load scripts from three types of sources simultaneously.

## Built-in Repository

The `KaiUR/Pycatia_Scripts` repository is the primary source. Use the checkbox at the top of the Sources dialog to enable or disable it.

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

If a source has a `setup/requirements.txt` file, clicking **↧ Deps** will install and upgrade those packages via `pip install --upgrade`. The `setup/` folder never becomes a script tab.

## Rate Limits

Without a GitHub token, the API allows 60 requests per hour. On office or shared networks this may be reached quickly. Add a token in [Settings](Settings) to raise the limit to 5000 requests per hour.
