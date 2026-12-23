# Duacerbo

A local-first notes app for people who think in Markdown. Your notes are ordinary `.md` files in a
folder you choose. There is no account and no cloud service of our own, and nothing leaves your
computer unless you ask it to.

*Duacerbo* is Esperanto for "second brain" (*dua cerbo*).

> **Public beta.** Duacerbo 0.14 is the third public build. It is careful with your files, but it
> is new: keep an independent backup of your notes, and report anything odd.

## What it does

- **Writing:** a live-preview Markdown editor with tabs, a read-only note beside the one you're
  editing, Read view, maths, diagrams, and a mind map of the open note.
- **Documents:** start a document from a template (meeting notes, report, memo, project plan and
  more), format it with a word-processor bar (styles, colours, font sizes), and export it to
  Word (.docx).
- **Linking:** `[[wikilinks]]` with autocomplete, backlinks and unlinked mentions, block
  references (`[[Note#^id]]`), a graph view, tags and hover previews.
- **Organising:** tasks with due dates and reminders, boards and property views with formulas and
  relations, daily notes, favourites, and a canvas for drawing and mind maps.
- **Finding:** fast word search, plus optional meaning-based search through a local AI model you
  run yourself (for example Ollama).
- **Private AI, if you want it:** improve, shorten or summarise selected text using a local model,
  or a paid provider you choose. You review every suggestion before anything changes.
- **Speech to text:** turn a recording in a note into written text, on your own computer, with a
  speech model you add once. Recordings are never uploaded.
- **Bringing notes in:** a checked copy of an Obsidian vault, and importers for Notion (Markdown &
  CSV), Evernote, Google Keep, Bear, Roam, Logseq, Markdown folders, and Word files (the route
  from OneNote).
- **Keeping work safe:** every save is verified, unsaved work is kept as a protected draft, and
  there's local history, recoverable trash, plain or encrypted snapshot backups, and a review
  for copies that sync tools leave behind. A note can be locked with a password, encrypted in
  your vault.
- **Pages for each kind of work:** Documents, Daily note, Tasks, Calendar (with reminders from your
  Outlook or Google calendar), Tables and Sheets (with CSV import), Diagrams and Mind maps, from
  the left bar.
- **Working together and across computers:** comments on notes; live editing with people on
  your network, encrypted end to end; and sync between your computers on your home network with
  no server at all, through your own Duacerbo server, encrypted end to end, or through a sync
  tool you already use.
- **In a web browser:** run Duacerbo on your own server or Raspberry Pi with Docker, and use
  it from a browser, with a password and HTTPS.
- **Publishing:** turn selected notes into a static website in a folder, update it in place, and
  commit and push it with your own Git sign-in.
- **Plugins:** small sandboxed scripts with no network access and only the permissions you
  approve, built in or from a signed plugin directory.

## Download

Duacerbo 0.14.0 is on the [releases page](https://github.com/bsalas77/duacerbo-app/releases):

| File | For | Status |
| --- | --- | --- |
| `Duacerbo_0.14.0_amd64.deb` | Ubuntu 24.04 or later, Debian 13 (x86_64) | Tested |
| `Duacerbo-0.14.0-1.x86_64.rpm` | Fedora 44 (x86_64) | Tested; the RPM is signed |
| `Duacerbo-Setup-0.14.0-unsigned.exe` | Windows 10 and 11 (x64) | **Downloadable now, not code-signed yet.** Tested; Windows warns before it runs |
| `Duacerbo_0.14.0_aarch64.dmg` | macOS on Apple silicon | **Experimental, downloadable now, not signed yet.** Built and tested automatically, never run on a real Mac; macOS warns before it runs |
| `duacerbo-0.14.0-amd64.tar`, `duacerbo-0.14.0-arm64.tar` | Docker on Linux, Windows or macOS (amd64 or arm64, such as a Raspberry Pi 4 or 5) | Tested; the web app and sync server. Signed with cosign |

Every app file is listed in `SHA256SUMS`, and every Docker file in `SHA256SUMS-docker`; both
are signed with the Duacerbo release key. To check and install, see [Linux](INSTALL.md),
[Windows](INSTALL-WINDOWS.md), [macOS](INSTALL-MACOS.md) or [Docker](INSTALL-DOCKER.md).

## Plugins

Duacerbo's own plugins are built in, and also listed in a signed directory, so updates can
arrive between app releases. In Duacerbo, open **Settings & safety → Plugins → Plugin
directories**, paste this link and press **Add directory**:

```
https://bsalas77.github.io/duacerbo-app/plugins/index.json#key=52cd6ed9246297aef5ea2476aaea7f25599195af7436e2f84b61799a9286445e
```

The [directory page](https://bsalas77.github.io/duacerbo-app/plugins/) lists the plugins and
what each may do. Every list is signed; Duacerbo checks the signature against the key at the end
of the link, and each plugin stays off until you review and enable it.

## Your data

- Notes stay in your folder as plain Markdown. You can open them with any editor, and stop using
  Duacerbo at any time.
- Duacerbo has no telemetry, no advertising and no account. The [privacy page](PRIVACY.md) lists
  every time it uses the network, and each one asks you first.
- The app keeps its own records (history, drafts, trash) in a `.duacerbo` folder inside your
  vault. If you sync your vault between devices, leave that folder out of the sync (see the
  [user guide](docs/USER-GUIDE.md)).

## Help

- [User guide](docs/USER-GUIDE.md)
- [Support](SUPPORT.md): questions and bug reports go to
  [Issues](https://github.com/bsalas77/duacerbo-app/issues).
- [Security](SECURITY.md): report vulnerabilities privately, not in a public issue.
- [Release notes](RELEASE-NOTES.md)
- [What's next, and how to send feedback](ROADMAP.md)

## Known limitations

- The Windows installer and the macOS disk image are not code-signed: Windows and macOS warn
  before they run. Check them against the signed `SHA256SUMS` first. The macOS build has never
  been run on a real Mac.
- Updates are not checked automatically yet. Watch the releases page.
- Transcripts contain mistakes: check names and numbers. Transcription is in the desktop app only,
  and on Intel and AMD computers needs a processor with AVX2 (from about 2013 or later).
- Importers were checked on public sample exports, not on whole real accounts. Keep your
  original export.
- Sync between computers works through your own Duacerbo server or your own sync tool (tested
  with Syncthing). There is no Duacerbo sync service run by us, and no mobile app yet.

## Licence

Duacerbo is licensed under the [Apache License 2.0](LICENSE). It includes open-source components
under their own licences; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
