# Privacy

This page applies to Duacerbo 0.12.1 and later. Duacerbo is published by its maintainer on GitHub
([bsalas77](https://github.com/bsalas77)). Questions about this page go to
[Issues](https://github.com/bsalas77/duacerbo-app/issues).

**Duacerbo has no account, advertising, telemetry or cloud service of its own. We never receive
your notes.**

## When the app uses the network

The app connects to the network only in these cases, and each one asks you first:

- **Page capture:** after you approve an address, it fetches that site's `robots.txt` and the
  page, following up to three redirects to public addresses. Those sites see your IP address and
  that Duacerbo made the request.
- **Local AI and meaning search:** only to this computer (localhost). What that program does
  next is up to that program.
- **Paid AI, if you choose it:** after you confirm, your question and the text shown to you before sending go to
  that provider under its terms. Duacerbo doesn't save the API key.
- **Publishing with Git, if you use it:** after you confirm, your own `git` pushes the site
  folder to the remote you set up, with your own sign-in. Duacerbo never sees or stores it.
- **Calendars, if you add one:** after you allow the host once, the app downloads the calendar
  address you pasted when it starts and every 30 minutes while it runs (15, 60, or only when
  you choose Refresh now), never while it is closed. That service sees your IP address. The
  address is kept in the app's data folder, never in your vault.
- **Plugin directories, if you add one:** after you allow the server once, the app downloads
  that directory's signed list when you add or refresh it, and a plugin package when you install
  or update one. That server sees your IP address.
- **Live editing, if you share or join:** after you allow it each time, the app connects
  directly to the other people's computers on your network, encrypted with the secret in the
  invite. Nothing goes through a server, ours or anyone else's.
- **Sync with your own Duacerbo server, if you set it up:** the app sends your vault's files to
  the server address you entered, encrypted on your computer with your sync passphrase before
  they leave it, when you press Sync now or every 5 minutes if you choose that. The server is
  yours; we never see it or your notes.
- **Sync on your home network, if you set it up:** the computer you make the hub accepts
  connections on your local network (TCP port 47731) and answers other Duacerbo computers
  looking for it there (UDP port 47732). Only computers you paired with an invite can sync, and
  every connection is encrypted. Your other computers connect only to the hub. Nothing goes to
  the internet or through a server.
- **Speech models, if you download one:** speech to text runs on your computer and never uploads
  a recording. It needs a speech model: when you choose one to download and agree, the app gets
  it from huggingface.co (and that site's own download servers, under hf.co), and keeps it only
  if it matches a fingerprint built into Duacerbo. Those servers see your IP address. You can use
  a model file you already have instead.
- **Links you open:** handed to your browser after you confirm.
- **Update checks:** not used in this version; none are made.

The system web component that draws the window (WebView2 on Windows, WebKitGTK on Linux,
WKWebView on macOS) comes from your operating system and has its own policies.

## The web app (Docker or `duacerbo serve`)

If you run Duacerbo as a web app, the server is yours: it runs where you put it, and your notes
are plain files in the folder you mount, as on the desktop. It stores only a hash of your
password, and sign-in sessions that end after 12 hours without use. It opens no connections of
its own: your browser and your computers connect to it. Capture, AI, calendars, plugin
directories and live editing are not available in the web app.

## What is kept on your computer

- **In your vault:** your notes, and a `.duacerbo` folder with history, trash and protected
  drafts. These can hold text you later deleted from a note.
- **In the app's cache:** search fingerprints (file paths and hashes) and, if you build the
  meaning index, vectors and short snippets of your notes.
- **In the app's settings:** folders you allowed, recent notes, tabs, favourites, saved views and
  preferences.
- **In the app's data folder, if you sync on your home network:** the pairings, and on the hub
  an encrypted copy of the vault's files that the paired computers sync with.
- **In the app's data folder, if you use speech to text:** the speech models you added. A
  transcript is ordinary text in your note.
- **Locked notes** are stored encrypted in your vault. Copies of a note made before you locked
  it (history, backups, a sync service, your computer's search index) can still hold its text.
- **Where you choose:** backups, exports and published folders. Only `.duabackup` backups are
  encrypted.

Removing the app doesn't remove any of these.

## Things you connect yourself

- A vault in a synced folder is sent to that sync service. We recommend leaving most of
  `.duacerbo` out of the sync (the [user guide](docs/USER-GUIDE.md) says which parts).
- A program you connect through the read-only MCP adapter can read the vault, and may send its
  contents elsewhere.
- Plugins run without network access and only with the permissions you approve.
- A published folder goes nowhere until you upload or push it.

## Web clipper

The clipper reads the current page only when you click it, and saves a file in your Downloads
folder. It sends nothing anywhere. The clip contains the page's text and address. If your
Downloads folder syncs, so does the clip.

## Changes

If this page changes, the change is listed in the release notes of the version it applies to.
