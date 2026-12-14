# Installing Duacerbo on Windows

> **Downloadable now, not code-signed yet.** The installer works and was tested, but it doesn't
> carry a Microsoft-trusted signature yet, so Windows and your antivirus may warn about it until
> it is. Signing is coming soon. Step 2 shows how to check the installer first.

Duacerbo 0.12.1 for Windows 10 and 11 (x64). It was tested on Windows 11, as a fresh install on a
clean computer with no internet connection, and as an upgrade from the previous beta.

## 1. Download

From the [releases page](https://github.com/bsalas77/duacerbo-app/releases), download into one
folder:
- `Duacerbo-Setup-0.12.1-unsigned.exe`;
- `SHA256SUMS`, `SHA256SUMS.asc` and `duacerbo-release-key.asc`.

The installer is about 300 MB because it includes Microsoft's WebView2 runtime, so it installs
without an internet connection.

## 2. Check the download

In PowerShell, in that folder:

```powershell
(Get-FileHash .\Duacerbo-Setup-0.12.1-unsigned.exe).Hash
Select-String Duacerbo-Setup SHA256SUMS
```

The two hashes must match (PowerShell prints the first in capitals). If they don't, delete the
installer, don't run it, and download it again.

To check that `SHA256SUMS` itself came from the project, use `gpg` (for example from Gpg4win)
and follow step 2 of [INSTALL.md](INSTALL.md).

## 3. Install

Run `Duacerbo-Setup-0.12.1-unsigned.exe`. Because it isn't code-signed yet:

- **Windows SmartScreen** may say "Windows protected your PC". Only after the check above,
  choose **More info**, then **Run anyway**.
- **Your antivirus** may scan or hold the new installer for a short while, or ask whether to
  allow it. That happens to new, unsigned programs. Keep your antivirus turned on; if it
  blocks the installer, check the hash again before allowing it.

Duacerbo installs for your Windows account only and needs no administrator rights. It adds a
Start menu entry, and its last page offers a desktop shortcut. A newer installer upgrades an
older one in place; your notes and settings are kept.

## 4. Start

Open **Duacerbo** from the Start menu. The first time it opens a folder, Duacerbo asks you to
allow it; "No" is the default.

## Removing

**Settings → Apps → Installed apps → Duacerbo → Uninstall.** Your notes are never removed. The
uninstaller asks whether to delete the app's own settings too; that is off by default.
