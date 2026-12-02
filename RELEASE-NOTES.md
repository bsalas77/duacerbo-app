# Release notes

## 0.12.1: first public beta

The first public build of Duacerbo: Linux x86_64 (DEB and RPM) and Windows x64, plus an
experimental build for macOS on Apple silicon.

**Highlights**
- A live-preview Markdown editor with tabs, Read view, a note beside the one you're editing,
  maths, diagrams and a mind map.
- Wikilinks, backlinks, block references, a graph view, tags and hover previews.
- Tasks with due dates and reminders, boards and property views with formulas and relations,
  daily notes and a canvas.
- Word search, and optional meaning-based search through a local AI model.
- AI actions on selected text, which you review before anything changes. Use a local model, or
  a paid provider you choose.
- Importers for Notion (Markdown & CSV), Evernote, Google Keep, Bear, Roam, Logseq, Markdown
  folders and Word files, and a checked copy of an Obsidian vault.
- Verified saves, protected drafts, local history, recoverable trash, and plain or encrypted
  snapshot backups.
- Copies left by sync tools found and resolved in "Review sync conflicts".
- Publish selected notes as a website, update it in place, and commit and push it with your own
  Git sign-in.
- Sandboxed plugins, with a built-in list of plugins made by the project.

**Since the last private beta (0.12.0)**
- A new icon: two overlapping circles, you and your second brain.
- Code blocks inside list items no longer hide the tasks and mind-map branches that follow them.
- The default import folder is named with your local date, not the UTC date.
- In the search box, Enter opens the top result, and Down and Up move through the results.
- Switching to Read view or the mind map moves keyboard focus there, so Page Down scrolls at once.
  "Skip to editor" goes to whichever view is showing.
- New command-palette entries ("Outside change: …") reload, compare or keep a copy when a note
  changes on another device while it's open.
- The user guide explains keeping the app's `.duacerbo` folder out of sync.

**Known limitations**
- The Windows installer and the macOS disk image are not code-signed; Windows and macOS warn
  before they run. `SHA256SUMS` is signed with the Duacerbo release key, and so is the RPM (see
  INSTALL.md).
- The macOS build is experimental: its automated tests pass on a GitHub-hosted Mac, but it has
  never been run on a real Mac.
- Updates are not checked automatically. Watch this page.
- Importers were checked on public sample exports, not on whole real accounts.
- Sync between devices works through your own sync tool. There is no Duacerbo sync service and
  no mobile app yet.

**Files**
- `Duacerbo_0.12.1_amd64.deb`, `Duacerbo-0.12.1-1.x86_64.rpm`: the app for Linux.
- `Duacerbo-Setup-0.12.1-unsigned.exe`: the app for Windows (downloadable now, not code-signed yet).
- `Duacerbo_0.12.1_aarch64.dmg`: the app for macOS (experimental, downloadable now, not signed yet).
- `duacerbo-0.12.1.cdx.json`: software bill of materials (CycloneDX).
- `SHA256SUMS`: checksums of all of the above; `SHA256SUMS.asc`: its signature.
- `duacerbo-release-key.asc`: the public key that signed them.
