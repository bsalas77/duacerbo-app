# Security

## Reporting a vulnerability

Please report security problems privately, so they can be fixed before anyone else learns of
them.

- **Don't** open a public issue for a security problem.
- On this repository, open the **Security** tab and choose **Report a vulnerability**. The report
  is private between you and the maintainer.
- Include what the problem is and what it lets someone do, the steps to reproduce it (ideally
  with a made-up vault), and the Duacerbo version and operating system.
- Never include real notes, passwords or API keys.

You can expect an acknowledgement within 5 business days, and updates while a fix is prepared.
Please allow reasonable time for a fix before disclosing publicly.

## Scope

In scope: the Duacerbo app and its packages published here, including:
- the import converters;
- the plugin sandbox and plugin directories;
- the read-only MCP adapter;
- the web clipper;
- the web app (`duacerbo serve` and the Docker image), including its sign-in;
- sync with your own Duacerbo server, and its encryption;
- live editing.

Out of scope: problems in your operating system, its web component (WebView2, WebKitGTK or
WKWebView), the Debian packages in the Docker image (report those to Debian), other sync tools,
AI services you connect, reverse proxies, or websites you capture.

## What Duacerbo does to protect you

- Opening a folder, reading a typed path, fetching a new web address, and sending notes to an
  external AI service each need your consent. A system dialog asks, with "Don't allow" as the
  default.
- Plugins run in a sandbox with no network access and only the permissions you approve.
- Imported and captured content is shown as text. Scripts and raw HTML in notes are never run.
- Saves are verified after writing, and files are opened in a way that a link swapped in by
  another program can't redirect.
- Sync is end-to-end encrypted: your server stores your files but can't read them or their
  names.
- The web app needs a password for every page, limits wrong passwords per address, protects
  every request against cross-site forgery, and reaches no folder but the vault and its data
  folder. [INSTALL-DOCKER.md](INSTALL-DOCKER.md) has the details.
- Each release's checksums are signed with the release key, and the Docker images with the
  project's cosign key.

## Supported versions

Only the latest release gets fixes during the beta.
