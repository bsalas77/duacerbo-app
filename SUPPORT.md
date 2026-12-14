# Support

Duacerbo is beta software. Keep an independent backup of your notes.

## Getting help

Ask questions and report bugs in [Issues](https://github.com/bsalas77/duacerbo-app/issues). For
security problems, see [SECURITY.md](SECURITY.md) instead. Ideas for later releases, and the
questions we'd most like answered, are in [ROADMAP.md](ROADMAP.md).

## Installing on Windows

The installer works, but it isn't code-signed yet, so Windows and your antivirus may warn about
it until it is. Signing is coming soon.

- Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.
- Your antivirus may scan or hold the new installer for a short while, or ask whether to allow
  it. Keep your antivirus turned on.
- Before allowing it, check the installer against the SHA-256 checksum published with it
  ([INSTALL-WINDOWS.md](INSTALL-WINDOWS.md), step 2). If they don't match, delete the installer
  and don't run it.

## If something goes wrong

- **A note won't save:** don't close the app. Copy the text somewhere safe and note the exact
  message. If it says the file changed outside Duacerbo, another program wrote it, so compare
  before choosing.
- **Text seems lost:** look for "Protected draft available", then History, then the trash in
  File safety, then your backup. Don't delete the `.duacerbo` folder.
- **A sync tool made copies:** run "Review sync conflicts" from the command palette (Ctrl+K).
- **A backup password or sync passphrase is lost:** it can't be recovered, by us or anyone else.
- **The app won't start, or freezes:** don't keep relaunching it, and don't turn off antivirus or
  sandboxing. Report it.

## What to include in a bug report

- the Duacerbo version (shown in the top bar) and your operating system and its version;
- how you installed it (DEB, RPM, Windows installer, macOS disk image or Docker);
- the exact message or error code;
- steps that reproduce it, ideally in a made-up vault.

Never post your notes, vault files, passwords, API keys, sync passphrases, device tokens, or
screenshots that show them.
