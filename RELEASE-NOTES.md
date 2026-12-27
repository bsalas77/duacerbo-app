# Release notes

## 0.14.1

A security update for the Docker image. The downloads are the same kinds as 0.14.0: Linux x86_64
(DEB and RPM), Windows x64 (not code-signed yet), an experimental build for macOS on Apple
silicon, and the Docker image (amd64 and arm64).

- **Docker image:** it no longer contains the WebKitGTK browser engine, the libraries it brings
  (such as libsoup and GStreamer) or some unused system packages (such as libxml2). The web app
  never used them. Known issues reported by the Trivy scanner fall from 777 to 461, and all 5
  critical ones are gone. **If you use the Docker image, update.** Your notes, password and
  settings are kept.
- The desktop app works as before; there is no need to hurry to update it.

**Files:** `Duacerbo_0.14.1_amd64.deb`, `Duacerbo-0.14.1-1.x86_64.rpm`,
`Duacerbo-Setup-0.14.1-unsigned.exe`, `Duacerbo_0.14.1_aarch64.dmg`, `duacerbo-0.14.1.cdx.json`
(software bill of materials), `duacerbo-0.14.1-amd64.tar` and `duacerbo-0.14.1-arm64.tar` (Docker
images) with their bills of materials and signatures, `SHA256SUMS` and `SHA256SUMS-docker` with
their signatures, and the public keys. How to check them: [Linux](INSTALL.md),
[Windows](INSTALL-WINDOWS.md), [macOS](INSTALL-MACOS.md), [Docker](INSTALL-DOCKER.md).

## 0.14.0

Speech to text for recordings. The downloads are the same kinds as 0.13.0: Linux x86_64 (DEB and
RPM), Windows x64 (not code-signed yet), an experimental build for macOS on Apple silicon, and
the Docker image (amd64 and arm64).

- **Speech to text.** Choose Transcribe next to a recording in a note (or Ctrl+K, Transcribe
  recordings in this note). The words go under the recording, in paragraphs with the time each
  one starts. It runs on your computer with whisper.cpp; recordings are never uploaded.
  - The first time, add a speech model in Settings & safety, Speech to text: download one there
    (about 150 or 490 MB, from huggingface.co, checked against a fingerprint built into
    Duacerbo), or choose a model file you already have. Nothing is downloaded until you say so.
  - Choose the language of your recordings, or let it be detected. Long recordings take a while;
    Stop keeps what is done so far. Transcripts contain mistakes: check names and numbers.
  - Desktop app only. On Intel and AMD computers it needs a processor with AVX2 (from about 2013
    or later); on an older one the rest of Duacerbo works as before.
- **Editor fix:** an escaped character in ordinary text, such as `\$`, is no longer coloured
  like code.
- **Privacy page:** now covers speech model downloads and where models are kept.

**Files:** `Duacerbo_0.14.0_amd64.deb`, `Duacerbo-0.14.0-1.x86_64.rpm`,
`Duacerbo-Setup-0.14.0-unsigned.exe`, `Duacerbo_0.14.0_aarch64.dmg`, `duacerbo-0.14.0.cdx.json`
(software bill of materials), `duacerbo-0.14.0-amd64.tar` and `duacerbo-0.14.0-arm64.tar` (Docker
images) with their bills of materials and signatures, `SHA256SUMS` and `SHA256SUMS-docker` with
their signatures, and the public keys. How to check them: [Linux](INSTALL.md),
[Windows](INSTALL-WINDOWS.md), [macOS](INSTALL-MACOS.md), [Docker](INSTALL-DOCKER.md).

## 0.13.0

Two additions and a sync fix. The downloads are the same kinds as 0.12.1: Linux x86_64 (DEB and
RPM), Windows x64 (not code-signed yet), an experimental build for macOS on Apple silicon, and
the Docker image (amd64 and arm64).

- **Sync on your home network, with no server or account.** Make one computer the hub for a
  vault (Settings & safety, Sync on your home network), then pair your other computers with it
  once, using an invite the hub makes. Connections are encrypted, only paired computers can
  connect, and nothing leaves your network. The hub syncs while Duacerbo is open on it with that
  vault. A computer removed from the hub is told so, and a sync that fails says why in the panel.
- **Locked notes.** Lock a note with a password (Ctrl+K, Lock this note) and it is kept
  encrypted in your vault (AES-256-GCM, with a key made from the password by PBKDF2-SHA256,
  600,000 rounds). It opens only with the password, in an editor of its own, and is never
  searched, saved as a draft or in note history, sent to AI or given to plugins. Locking can
  also remove the note's saved history. It locks itself again after 9 minutes unused, saving
  what you typed. Nobody can recover a lost password. Copies made before you locked it (backups,
  a sync service, your computer's search index) can still hold the old text.
- **Sync fix:** a computer reading back its own upload no longer makes a conflict copy of an
  edit made right after, or brings back a note it had just removed.

**Files:** `Duacerbo_0.13.0_amd64.deb`, `Duacerbo-0.13.0-1.x86_64.rpm`,
`Duacerbo-Setup-0.13.0-unsigned.exe`, `Duacerbo_0.13.0_aarch64.dmg`, `duacerbo-0.13.0.cdx.json`
(software bill of materials), `duacerbo-0.13.0-amd64.tar` and `duacerbo-0.13.0-arm64.tar` (Docker
images) with their bills of materials and signatures, `SHA256SUMS` and `SHA256SUMS-docker` with
their signatures, and the public keys. How to check them: [Linux](INSTALL.md),
[Windows](INSTALL-WINDOWS.md), [macOS](INSTALL-MACOS.md), [Docker](INSTALL-DOCKER.md).

## 0.12.1: first public beta

The first public build of Duacerbo: Linux x86_64 (DEB and RPM) and Windows x64, an experimental
build for macOS on Apple silicon, and a Docker image (amd64 and arm64) to use Duacerbo in a web
browser.

> **Windows:** downloadable now, not code-signed yet. Windows and your antivirus may warn before
> it runs; [INSTALL-WINDOWS.md](INSTALL-WINDOWS.md) says what to do. Signing is coming soon.
> **macOS:** experimental, downloadable now, not signed yet (macOS blocks it until you allow it).

**Highlights**
- A live-preview Markdown editor that looks like a word processor: paragraph styles, bold,
  italic, underline, colours and font sizes, without ever showing the tags behind them. Tabs,
  Read view, a note beside the one you're editing, maths, Mermaid diagrams and a mind map.
- New documents from templates, export to Word (.docx) with pictures, and print or save as PDF.
- A page for each kind of work on the left bar: Documents, Daily note, Tasks, Calendar, Tables,
  Sheets, Diagrams and Mind maps.
- Tables of notes (inventory, orders, stories) with typed columns, formulas, a board view and
  CSV import; sheets with spreadsheet formulas; both copy into Excel.
- Wikilinks, backlinks, block references, a graph view, tags, hover previews and comments.
- Tasks with due dates and reminders, boards and property views with formulas and relations,
  embedded views inside notes, daily, weekly and monthly notes, whiteboards and mind maps.
- Your Outlook or Google calendar, read-only, with reminders and today's agenda in a note.
- Sync between your computers through your own Duacerbo server, end-to-end encrypted, or
  through the sync tool you already use.
- Duacerbo in a web browser, on your own server or Raspberry Pi, with Docker.
- Live editing with people on your network, encrypted end to end, with no server in between.
- Word search, and optional meaning-based search through a local AI model. AI actions on selected
  text, which you review before anything changes, with a local model or a paid provider you
  choose.
- Importers for Notion (HTML or Markdown & CSV), Evernote, Google Keep, Bear, Roam, Logseq,
  Markdown folders and Word files, and a checked copy of an Obsidian vault.
- Verified saves, protected drafts, local history, recoverable trash, and plain or encrypted
  snapshot backups.
- Publish selected notes as a website, update it in place, and commit and push it with your own
  Git sign-in.
- Sandboxed plugins: 15 built in (flashcards, broken links, table format, orphan notes and more),
  signed plugin directories, safe mode, and keyboard shortcuts for any command.

**Since the last private beta (0.12.0)**
- **Formatting like a word processor,** with a right-click format menu, font sizes in points (8
  to 72), and Markdown marks hidden even on the line you're editing. Find and replace (Ctrl+F,
  Ctrl+H), the "/" menu, quick dates (`@today`, `@fri`), folding, and properties shown as a tidy
  list instead of raw front matter.
- **New document** (Ctrl+N) with eight templates or your own, and a default template.
- **The left bar** has a page for Documents, Tables, Sheets, Diagrams and Mind maps.
  **Empty trash** deletes the trash for good, after two warnings.
- **Export to Word** with pictures, **print or save as PDF**, **Insert picture…** and **Record
  audio…**.
- **Sync through your own Duacerbo server,** end-to-end encrypted, and **Duacerbo in a web
  browser** (Docker, amd64 and arm64). Sign-in is limited per address, so a stranger guessing
  passwords can't lock you out.
- **Live editing on your network**, **comments on notes**, **calendars with reminders**, and
  **embedded views**.
- **Mermaid diagrams** of every type, **PDF highlights and notes**, **citations** from BibTeX,
  **notes in their own window**, note icons, CSS snippets, and weekly, monthly and yearly notes.
- **Notion's HTML export** can be imported as well as "Markdown & CSV".
- **Plugins:** per-vault enabling, plugin directories with a kill switch, plugins that keep
  data, show results in a side panel or suggest changes to several notes, a watchdog that stops
  a stuck plugin, safe mode, and seven more built-in plugins plus Flashcards.
- **Whiteboards:** frames, note and link cards, Arrange and Present; more shapes and line
  styles; mind maps you edit with the keyboard.
- **Text size for the whole app**, 80% to 150%.
- A new icon: two overlapping circles, you and your second brain.
- Fixes found while testing on Windows, Linux and macOS: saving a read-only note on Windows,
  notes that start with a byte-order mark, the Windows icon cache after an upgrade, and temporary
  folders on macOS.

**Known limitations**
- The Windows installer and the macOS disk image are not code-signed; Windows and macOS warn
  before they run. `SHA256SUMS` is signed with the Duacerbo release key, and so is the RPM (see
  [INSTALL.md](INSTALL.md)).
- The macOS build is experimental: its automated tests pass on a GitHub-hosted Mac, but it has
  never been run on a real Mac.
- Updates are not checked automatically. Watch this page.
- Importers were checked on public sample exports, not on whole real accounts.
- There is no sync service run by us and no mobile app yet. Live editing reaches only people on
  your network (or a VPN).
- The Docker image's Debian 13 packages have known issues with no fix released yet, mostly in
  web libraries the web app links but never runs. Rebuilt images will pick up Debian's fixes.

**Files**
- `Duacerbo_0.12.1_amd64.deb`, `Duacerbo-0.12.1-1.x86_64.rpm`: the app for Linux.
- `Duacerbo-Setup-0.12.1-unsigned.exe`: the app for Windows (downloadable now, not code-signed yet).
- `Duacerbo_0.12.1_aarch64.dmg`: the app for macOS (experimental, downloadable now, not signed yet).
- `duacerbo-0.12.1.cdx.json`: software bill of materials (CycloneDX).
- `SHA256SUMS`: checksums of all of the above; `SHA256SUMS.asc`: its signature.
- `duacerbo-0.12.1-amd64.tar`, `duacerbo-0.12.1-arm64.tar`: the Docker images
  ([INSTALL-DOCKER.md](INSTALL-DOCKER.md)), each with a cosign signature (`.tar.sig`) and a
  bill of materials (`.cdx.json`); `duacerbo-cosign.pub` checks the signatures.
- `SHA256SUMS-docker`: checksums of the Docker files; `SHA256SUMS-docker.asc`: its signature.
- `duacerbo-release-key.asc`: the public key that signed both checksum lists.

Check and install: [Linux](INSTALL.md), [Windows](INSTALL-WINDOWS.md), [macOS](INSTALL-MACOS.md),
[Docker](INSTALL-DOCKER.md).
Release key fingerprint: `5CBA 3FEC EFA2 6E9A 7E86  5178 863D 8500 57B4 088A`
