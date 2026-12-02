# Release notes

## 0.12.1: first public beta (Linux)

The first public build of Duacerbo, for Linux x86_64 (DEB and RPM).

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
- A new icon: two overlapping circles, for the two minds in the name.
- Code blocks inside list items no longer hide the tasks and mind-map branches that follow them.
- The default import folder is named with your local date, not the UTC date.
- In the search box, Enter opens the top result, and Down and Up move through the results.
- Switching to Read view or the mind map moves keyboard focus there, so Page Down scrolls at once.
  "Skip to editor" goes to whichever view is showing.
- New command-palette entries ("Outside change: …") reload, compare or keep a copy when a note
  changes on another device while it's open.
- The user guide explains keeping the app's `.duacerbo` folder out of sync.

**Known limitations**
- Linux only. The Windows installer will follow once it is code-signed; macOS is not available.
- The packages are not signed: check them against `SHA256SUMS` (see INSTALL.md).
- Updates are not checked automatically. Watch this page.
- Importers were checked on public sample exports, not on whole real accounts.
- Sync between devices works through your own sync tool. There is no Duacerbo sync service and
  no mobile app yet.

**Files**
- `Duacerbo_0.12.1_amd64.deb`, `Duacerbo-0.12.1-1.x86_64.rpm`: the app.
- `duacerbo-0.12.1.cdx.json`: software bill of materials (CycloneDX).
- `SHA256SUMS`: checksums of all of the above.
