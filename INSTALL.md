# Installing Duacerbo on Linux

Duacerbo 0.12.1 is built for Linux x86_64. It was tested on Ubuntu 24.04 and 26.04, Debian 13 and
Fedora 44.

## 1. Download

From the [releases page](https://github.com/bsalas77/duacerbo-app/releases), download into one folder:
- the package for your system: `Duacerbo_0.12.1_amd64.deb` (Ubuntu, Debian) or
  `Duacerbo-0.12.1-1.x86_64.rpm` (Fedora);
- `SHA256SUMS` and `SHA256SUMS.asc`;
- `duacerbo-release-key.asc`, the public signing key.

## 2. Check the download

Releases are signed with the Duacerbo release key:

```text
5CBA 3FEC EFA2 6E9A 7E86  5178 863D 8500 57B4 088A
```

In that folder, import the key and check that the fingerprint it prints matches the one above:

```sh
gpg --import duacerbo-release-key.asc
gpg --fingerprint "Duacerbo Release Signing Key"
```

Then check the signature on the checksum list, and the checksum of your package:

```sh
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

`gpg` must say `Good signature from "Duacerbo Release Signing Key"`. It may also warn that the key
"is not certified with a trusted signature"; that only means you haven't signed the key
yourself, and the fingerprint check above covers it. The line for your package must end in `OK`.
If either check fails, delete the files and download them again. Don't install a package that
fails.

**Fedora:** the RPM itself is signed too. To check it with `rpm`:

```sh
sudo rpm --import duacerbo-release-key.asc
rpm --checksig Duacerbo-0.12.1-1.x86_64.rpm
```

It must print `digests signatures OK`.

## 3. Install

**Ubuntu or Debian:**

```sh
sudo apt install ./Duacerbo_0.12.1_amd64.deb
```

**Fedora:**

```sh
sudo dnf install ./Duacerbo-0.12.1-1.x86_64.rpm
```

The package installs `/usr/bin/duacerbo`, a menu entry, an icon, the user guide and the
third-party notices. It has no install scripts and adds no services. If an earlier build named
Nimvara or Cerbeto is installed, the package replaces it.

## 4. Start

Open **Duacerbo** from your applications menu, or run `duacerbo`. Then:
- choose an existing folder of Markdown notes, or create a new one; or
- under **Bring existing notes**, make a checked copy of an Obsidian vault, or import from
  another app.

The first time Duacerbo opens a folder, your system asks you to allow it. "Don't allow" is the
default.

## Updating

Download the new package and install it the same way. Your notes and settings are kept.

## Removing

```sh
sudo apt remove duacerbo      # Ubuntu, Debian
sudo dnf remove duacerbo      # Fedora
```

Removing the app doesn't touch your notes, the `.duacerbo` folder in your vault, or the app's
settings in your home folder.
