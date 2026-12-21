# Installing Duacerbo on macOS (experimental)

`Duacerbo_0.13.0_aarch64.dmg` is for Macs with Apple silicon (M1 or later).

> **Experimental, downloadable now, not signed yet.** It isn't signed or notarized by Apple, so
> macOS blocks it until you allow it (step 2).

**This build is experimental.** It was built on a GitHub-hosted Mac, where the full automated
test suite passes, but it has **never been run on a real Mac**. Expect rough edges, and keep a
copy of your notes. Reports in [Issues](https://github.com/bsalas77/duacerbo-app/issues) are
very welcome.

## 1. Check the download

In Terminal, in the folder with the download, `SHA256SUMS`, `SHA256SUMS.asc` and
`duacerbo-release-key.asc`:

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS
```

The line for the disk image must end in `OK`. To check the signature on `SHA256SUMS` as well,
install `gpg` (for example GPG Suite or Homebrew `gnupg`) and follow step 2 of
[INSTALL.md](INSTALL.md).

## 2. Install

Open the disk image and drag **Duacerbo** to **Applications**.

The app is **not signed or notarized by Apple**, so macOS blocks it the first time. After the
check above:
1. Open Duacerbo once; macOS says it can't be verified. Choose **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway** next
   to Duacerbo.
3. Open Duacerbo again and confirm.

## Known gaps on macOS

- Not tested by a person on a real Mac.
- Intel Macs are not supported by this build.
