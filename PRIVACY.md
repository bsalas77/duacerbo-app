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
- **Links you open:** handed to your browser after you confirm.
- **Update checks:** not used in this version; none are made.

The system web component that draws the window (WebKitGTK on Linux) comes from your operating
system and has its own policies.

## What is kept on your computer

- **In your vault:** your notes, and a `.duacerbo` folder with history, trash and protected
  drafts. These can hold text you later deleted from a note.
- **In the app's cache:** search fingerprints (file paths and hashes) and, if you build the
  meaning index, vectors and short snippets of your notes.
- **In the app's settings:** folders you allowed, recent notes, tabs, favourites, saved views and
  preferences.
- **Where you choose:** backups, exports and published folders. Only `.duabackup` backups are
  encrypted.

Removing the app doesn't remove any of these.

## Things you connect yourself

- A vault in a synced folder is sent to that sync service. We recommend leaving `.duacerbo` out
  of the sync.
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
