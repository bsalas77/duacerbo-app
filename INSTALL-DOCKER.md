# Running Duacerbo in a web browser (Docker)

`duacerbo serve` runs Duacerbo as a web app: the same program and the same screens as the
desktop app, in your browser. Your notes stay ordinary Markdown files in a folder you mount. It
can also be the server that keeps your desktop computers' vaults in step, end-to-end encrypted.

The image is Debian 13 with the Duacerbo 0.13.0 program, for amd64 (most PCs and servers) and
arm64 (a Raspberry Pi 4 or 5 with a 64-bit system, ARM servers, Macs with Apple silicon). It
runs as a non-root user with a read-only root filesystem.

## 1. Download

From the [releases page](https://github.com/bsalas77/duacerbo-app/releases), download into one
folder:
- the image for your computer: `duacerbo-0.13.0-amd64.tar` or `duacerbo-0.13.0-arm64.tar`;
- `SHA256SUMS-docker` and `SHA256SUMS-docker.asc`;
- `duacerbo-release-key.asc`;
- optional: the image's `.tar.sig` and `duacerbo-cosign.pub` (step 2), and its `.cdx.json`,
  the list of every package in the image.

Also download [`docker/compose.yaml`](docker/compose.yaml) from this repository into the same
folder.

## 2. Check the download

Import the release key and check its fingerprint, as in step 2 of [INSTALL.md](INSTALL.md):

```text
5CBA 3FEC EFA2 6E9A 7E86  5178 863D 8500 57B4 088A
```

Then:

```sh
gpg --verify SHA256SUMS-docker.asc SHA256SUMS-docker
sha256sum --check --ignore-missing SHA256SUMS-docker
```

`gpg` must say `Good signature from "Duacerbo Release Signing Key"`, and the line for your image
must end in `OK`. Don't load an image that fails.

If you use [cosign](https://github.com/sigstore/cosign), each image file is also signed with the
project's cosign key (no transparency-log entry is made):

```sh
cosign verify-blob --key duacerbo-cosign.pub --insecure-ignore-tlog \
  --signature duacerbo-0.13.0-amd64.tar.sig duacerbo-0.13.0-amd64.tar
```

It must print `Verified OK`.

## 3. Load and start

```sh
docker load -i duacerbo-0.13.0-amd64.tar
mkdir -p notes
docker compose up -d
docker compose logs duacerbo
```

On arm64, load the `-arm64` file and start it with
`DUACERBO_IMAGE=duacerbo:0.13.0-arm64 docker compose up -d`.

On the first start, the log shows a password, once:

```
Duacerbo: first start. Sign in with this password, shown only now: abcde-fghjk-mnpqr-stuvw
```

Open <http://localhost:8080> on the same computer and sign in.

- `notes/` next to the compose file is the vault. Put existing notes there, or change the
  `./notes` line in `compose.yaml` to your notes folder. The folder must be writable by the
  container's user: user 10001, or your own user if you start it with
  `DUACERBO_USER="$(id -u):$(id -g)" docker compose up -d`.
- Backups, exports and imports go in the `duacerbo-data` volume, mounted at `/data`. The
  server's own files (the password hash, settings, caches) are kept in `/data/serve`.

## Your own password

You have two ways to set it:

- **A Docker secret.** Write the password in `password.txt`, at least 12 characters. Then, in
  `compose.yaml`, turn on the commented `DUACERBO_PASSWORD_FILE`, `secrets:` and `secrets`
  lines. On every start the server uses that password.
- **A password typed in at the terminal.** Run
  `docker compose exec -T duacerbo duacerbo serve --data /data --set-password` and type the
  password, then press Enter. Restart the container to apply it; restarting signs every browser
  out.

## Other computers: HTTPS only

The compose file publishes the app on this computer only (`127.0.0.1:8080`). Plain HTTP
sign-in is accepted only on a loopback address. From any other computer you need HTTPS, through
a reverse proxy such as Caddy, nginx or Traefik. When you set that up:

1. Start Duacerbo with `--trust-proxy` (or `DUACERBO_TRUST_PROXY=1`), so it believes the
   proxy's `X-Forwarded-Proto` and `X-Forwarded-Host` headers.
2. Name the host it answers to with `--host notes.example.org` (or
   `DUACERBO_HOSTS=notes.example.org`). Requests for any other host name are refused.
3. Let only the proxy reach port 8080.

A Caddy example:

```
notes.example.org {
    reverse_proxy duacerbo:8080
}
```

## Sync your computers through this server

The same server keeps your desktop computers' vaults in step, end-to-end encrypted. Each
computer encrypts its files with your **sync passphrase** before sending them. The server
stores them but can't read them, nor the files' names.

1. For each computer, make a device token on the server:

   ```sh
   docker compose exec duacerbo duacerbo serve --data /data --add-device "My laptop"
   ```

   The token is shown once. `--list-devices` lists the devices. `--remove-device "My laptop"`
   locks one out, for example a lost laptop.
2. In Duacerbo on that computer, open the vault, then go to **Settings & safety → Sync with
   your Duacerbo server**. Enter the server's address, the device token and the sync
   passphrase.
   - The first computer to connect sets the passphrase. Use the same one everywhere.
   - Nobody can recover a forgotten passphrase.
3. Press **Sync now**, or tick **Sync every 5 minutes**.

When a note was changed on two computers before they synced, each keeps its own text. The
other computer's version arrives next to it as a conflict copy, named like
`Note (Duacerbo conflict 2026-12-11T10-00-00Z).md`. **Review sync conflicts** lists those
copies to compare. A file deleted on another computer is moved to
`.duacerbo/sync-removed/` here instead of being deleted. An edit always wins over a deletion.

Synced: every file in the vault except `.duacerbo` and other names starting with a dot. Files
over 32 MB are left out, and the sync result says so.

**The web app's vault can be one more device.** Give the server the same passphrase in a file
(a Docker secret), and it syncs `/vault` with your computers every 30 seconds:

```yaml
    environment:
      DUACERBO_SYNC_PASSPHRASE_FILE: /run/secrets/duacerbo_sync
    secrets: [duacerbo_password, duacerbo_sync]
```

The web app has to read your notes to show them, so with this setting the server holds the key
and the notes in plain files. Without it, the server keeps only encrypted copies. For an
encrypted store and nothing else (no web app, no vault), start it with `--sync-only` (or
`DUACERBO_SYNC_ONLY=1`).

Sync also follows the HTTPS rule. Computers on other machines need the server behind HTTPS; plain
`http://` works only for a server on the same computer.

## Security

- **Sign-in.**
  - Every page and request needs it.
  - The password is stored only as a PBKDF2-HMAC-SHA256 hash, with 600,000 rounds.
  - After 10 wrong passwords in a minute from one address, that address waits a minute. Other
    addresses can still sign in, until 100 wrong passwords in a minute from everyone together.
    Behind a reverse proxy started with `--trust-proxy`, the address is the one the proxy adds last
    to `X-Forwarded-For`.
  - Sessions already signed in keep working.
  - For sync, a known device's token always works; only wrong tokens are limited.
- **Sessions.**
  - The session cookie is `HttpOnly` and `SameSite=Strict`, and is `Secure` over HTTPS.
  - A session ends after 12 hours without use, and always after 7 days.
  - Every request also carries a per-session token (CSRF protection).
- **The page.** It runs under the desktop app's content security policy, which only lets it
  talk to this server.
- **Folders.** The web app can use only the vault and the data folder. Choosing any other
  folder is refused, as are fetching web pages, AI, live sessions, pushing a published site and
  pruning snapshots.
- **The container.**
  - It runs as a non-root user, with a read-only root filesystem.
  - All Linux capabilities are dropped, and `no-new-privileges` is set.
- **Notes in the web app's vault are not encrypted.** The server shows them in the browser, so
  it holds them as plain files, like the desktop app does. Encrypted backups work as on the
  desktop.
- **Sync is end-to-end encrypted.**
  - Records are sealed with AES-256-GCM under a random vault key. File names are hidden
    behind keyed hashes.
  - The server keeps the vault key only wrapped under your passphrase (PBKDF2-HMAC-SHA256,
    600,000 rounds).
  - Each device has its own token; the server stores only token hashes.
  - The server orders versions and refuses a write based on an older one, so a device can't
    overwrite another's change without seeing it.

## What is only in the desktop app

Some features need the desktop app; in the browser they say "only in the desktop app":
- opening other vaults, and the folder choosers;
- notes in their own windows;
- showing a file in the file manager;
- the starter notes;
- calendars;
- plugin directories;
- updates;
- AI;
- live sessions;
- clipping or importing from the web;
- exporting a copy to a folder you choose;
- pushing a published site.

Printing uses the browser's own print dialog, and text size uses the browser's zoom.

Use one browser tab at a time. Opening the vault in a second tab takes over, and the first tab's
next save is refused (nothing is lost; it says so).

On Docker Desktop for Windows or macOS, changes made to the notes folder from outside the
container may not be noticed at once. They show when you reopen a note. On Linux they show at
once.

## Updating

Load the new image, change the image name in `compose.yaml` (or `DUACERBO_IMAGE`), and run
`docker compose up -d`. Your notes and the `duacerbo-data` volume are kept.
