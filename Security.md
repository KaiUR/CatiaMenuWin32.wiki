# Security

## Certificate Validation

Every HTTPS connection made by the app validates the server that actually answers — after following any redirect — before any data is read:

- The host must be `github.com` or a subdomain of `github.com` or `githubusercontent.com`. The match is exact on a dot boundary, so look-alike hosts such as `evilgithub.com` are rejected.
- The certificate chain must pass Windows' SSL policy check for that exact host name (subject alternative names and wildcards handled by Windows).
- The issuing CA's organisation must exactly match one GitHub uses: Sectigo Limited, Let's Encrypt, DigiCert Inc or GlobalSign nv-sa.

Connections that fail any check are dropped immediately.

## SHA Verification

Before every script execution the app computes the SHA1 blob hash of the local cached file and compares it to the SHA reported by the GitHub API:

- If they match, the script runs
- If they don't match, a warning is shown asking if you want to re-download

The SHA is computed using the Git blob format: `SHA1("blob <size>\0<content>")` — identical to how GitHub computes it.

This detects:
- Cached files that have been modified locally
- Incomplete or corrupt downloads
- Files that have changed on GitHub since last sync

## Signed Updates

Automatic updates are installed only if the downloaded exe's Authenticode signature is intact **and** it was signed with the same key as the running exe. Anything else is deleted and the releases page opens instead. See [Auto Update — Signature Check](Auto-Update#signature-check).

## Process Isolation for Stop

Background scripts run inside a Windows job object, so **■ Stop** ends the script and every process it started — nothing it launched keeps running hidden in the background after you stop it.

## Token Storage

GitHub Personal Access Tokens are stored in plain text in `%APPDATA%\CatiaMenuWin32\settings.ini`. This file is in your user profile and is not readable by other Windows users on the same machine.

## No Telemetry

The app makes no connections other than to GitHub: `api.github.com`, `raw.githubusercontent.com`, and — for app updates — `github.com` and the GitHub release-download hosts it redirects to. No usage data, crash reports, or analytics are collected or transmitted.

## Reporting a Vulnerability

Please report security vulnerabilities privately via [GitHub Security Advisories](https://github.com/KaiUR/CatiaMenuWin32/security/advisories) rather than as a public issue. See [SECURITY.md](https://github.com/KaiUR/CatiaMenuWin32/blob/main/SECURITY.md) for full details.
