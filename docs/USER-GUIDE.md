# Duacerbo for Linux — beta

Duacerbo is a local-first Markdown application. This is a public beta: keep an
independent copy of your notes rather than making Duacerbo their only home. No account, Node,
terminal server, paid AI API, or separately installed plugin is needed to use
the built-in editor, search, tasks, history, and snapshot backups.

## Install and open

On Ubuntu or Debian, open the `.deb` with your desktop's package installer if
available. Otherwise run `sudo apt install ./Duacerbo_0.12.1_amd64.deb`
in the directory containing the downloaded file. APT resolves GTK/WebKit system
dependencies; the first installation can need Internet access and administrator
permission. No private repository or hosted Duacerbo service is required.

Open **Duacerbo** from the application menu. Choose a user-owned folder outside
`/usr`, `/opt`, or the installation resources. Start with a new folder or a copy
of your existing Markdown workspace. Review starter files before copying them.
Your ordinary Markdown files remain the authoritative data.

On Fedora, run `sudo dnf install ./Duacerbo-0.12.1-1.x86_64.rpm`. This release
was tested on Ubuntu 24.04 and 26.04, Debian 13 and Fedora 44 (x86_64).

## Protect your work

- Save notes explicitly and check that the status says saved/protected.
- Review conflict warnings; do not overwrite an external version blindly.
- Choose a separate backup destination. Verify a restore into a new empty folder
  before relying on backups. Local history is not a substitute for backups.
- Do not use a shared/cloud folder as the only copy while cloud-race testing is open.
- In a synced folder, let syncing finish before you switch devices. "Review sync conflicts"
  (Ctrl+K) lists copies that sync tools left, by their names, shows what differs, and lets you
  keep the note or use the copy. Copies it doesn't recognise by name aren't listed. Nothing is
  merged for you.
- **Leave the `.duacerbo` folder out of sync.** It holds this device's history, recovery
  drafts, trash and journals; two devices writing it at once can leave conflict copies inside
  it. With Syncthing, add a line `.duacerbo` to the folder's `.stignore`; other sync tools have a
  similar "ignore" or "exclude" setting. Your notes still sync as usual. Plugins live in
  `.duacerbo/plugins`, so add them on each device.
- **When a note changes on another device while it's open,** the note shows "External change
  detected" and nothing is overwritten. Choose Reload disk, Compare, or Save draft as copy, or
  use the Ctrl+K commands that start with "Outside change:".
- **Encrypted backup** (in Snapshot backup) makes one password-protected `.duabackup` file.
  Use a password of at least 12 characters and keep it safe: it can't be recovered. Check
  rehearses a restore without writing anything.
- "Protected draft available" means unsaved work from earlier was kept. Choose
  Recover or Discard draft when you are ready: typing or saving doesn't remove
  it. If you recover after typing, what you typed is kept and offered next.
- Files that mix Windows (CRLF) and Unix (LF) line endings save without being
  converted: lines you didn't change keep their endings, a line you edit keeps
  the ending it had, and a new line takes the ending of the line above it.
  Identical repeated lines can't always be told apart, so one may take its twin's
  ending. To convert a whole file, use Commands → Review/export draft copy.

## Questions Duacerbo asks

A system dialog asks before Duacerbo uses something outside the open vault: a folder or file
whose path was typed, a web address to capture, an external AI key, an unusual local AI address,
or a link to open. **Don't allow** is the default, and closing the dialog means the same. If a
dialog appears for something you didn't start, choose Don't allow.

- Choosing with **Browse** needs no further question.
- Vault, backup and clip folders are asked about once, then remembered.
- Enter full paths: `~` and `..` aren't accepted.
- Deleting older backups is asked every time.
- Pushing a published site with Git is asked every time, naming the remote and branch.

## Create a document

**New document** at the top of the sidebar (or Ctrl+N, or "New document…" in the command
palette, Ctrl+K) opens a short form:

- **Title** becomes the file name and the heading. Characters Windows or links can't use
  (`\ / : * ? " < > | # ^ [ ]`) are refused with the reason.
- **Folder** is `Documents` at first; the last folder you used is remembered. Pick any folder in
  the vault, or type a new one.
- **Template:** Blank, Meeting notes, Project plan, Report, Memo, How-to guide, Decision record
  or Status update. Notes you keep in the vault's `Templates` folder are offered too.

The form shows where the document will be saved. A taken title gets a number ("Plan 2"), so an
existing file is never replaced. The new document opens ready to type where the writing starts.

**Daily note** (Ctrl+Alt+D) still opens today's note.

To give a document to someone who uses Word, choose **Export .docx** next to Save (or "Export as
Word document (.docx)" in the palette). The `.docx` is saved next to the note, with a number if
that name is taken, and includes changes you haven't saved yet. Headings, paragraph styles,
bold, italic, underline, strikethrough, highlight, text colour and size, lists, task lists,
tables, quotes, callouts, code and web links come across. Pictures aren't embedded yet: their
names appear instead. Links between notes become plain text.

## Format text and change text size

The bar above the editor works like a word processor's. Select text, then pick a format; pick
it again to remove it. It works the same in every note, daily notes included.

| Control | Shortcut | Saved in the note as |
| --- | --- | --- |
| Paragraph style: Normal text, Heading 1-3 | | `#`, `##`, `###` at the start of the line |
| B (bold) | Ctrl+B | `**text**` |
| I (italic) | Ctrl+I | `*text*` |
| U (underline) | Ctrl+U | `<u>text</u>` |
| S (strikethrough) | Ctrl+Shift+X | `~~text~~` |
| ab (highlight) | Ctrl+Shift+H | `==text==` |
| A (text colour): red, orange, green, blue, purple, gray, or No colour | | `<span class="dc-color-red">text</span>` |
| Font size of the selected text, in points as in Word: 8, 9, 10, 11, 12, 14, 16, 18, 20, 22, 24, 26, 28, 36, 48, 72 | Ctrl+Shift+> (bigger), Ctrl+Shift+< (smaller) | `<span class="dc-size-16">text</span>` |

**Right-click** selected text (or press the Menu key, or Shift+F10) for the same choices in a
menu: Cut, Copy, Paste, the formats above, and Font size, Text colour and Paragraph submenus.
Use the arrow keys to move through it, Right to open a submenu, Enter to choose and Escape to
close. Shift+right-click opens the system menu instead, for spelling suggestions. If Paste is
refused by the system, press Ctrl+V.

12 is the size of normal text, so choosing 12 takes a size away. The size box is blank inside a
heading, where the heading sets the size; a size chosen there still applies. Sizes grow and shrink
with the text size for the whole app (below). Words sized Small, Large, Larger or Huge in an
earlier test build still show, and take a number when you change them.

Notes stay plain Markdown, so other apps (Obsidian included) still open them. Bold, italic,
strikethrough, highlight and headings look the same there; underline, colour and size show
in apps that display HTML in Markdown, and as the tags themselves elsewhere. The colours are a
fixed palette that stays readable on light and dark themes, and on published sites. Read view
and published sites show only these exact tags. Any other HTML in a note is shown as text and
never run.

In the editor you never see these tags, not even on the line you are typing in: only the
underlined, coloured or sized text, as in a word processor. The cursor steps over them, text
typed at the end of a formatted word takes its formatting, and deleting next to formatted text
never leaves half a tag behind. Markdown marks such as `#` before a heading and `**` around bold
still show on the line you are editing, so you can change them.

Read view shows the finished note, so the bar is hidden there. Choose Edit (Ctrl+1) to change
text.

**Text size for the whole app** (as opposed to the size of selected text) changes the editor,
Read view and the rest of Duacerbo together: A− and A+ at the
right of the bar, Ctrl+= (larger), Ctrl+- (smaller) and Ctrl+0 (default), or Settings & safety →
Workspace settings → "Text size (whole app)". Sizes run from 80% to 150%; the default is 90%. The
size is kept in Duacerbo's own settings on this computer, not in your notes. "Editor font size"
under the same settings still sets the editor's own type before the text size applies.

## Import and AI capabilities

Import/capture previews require review before writing. PDF import extracts the
text layer. A scanned PDF (no text layer) is recognised with OCR when Tesseract is
installed on this computer (`sudo apt install tesseract-ocr`; add a package such as
`tesseract-ocr-deu` for other languages); otherwise only the original is kept. OCR runs
locally, page by page, and the note says that its text can contain mistakes. Word (.docx) import
keeps headings, paragraphs, lists, bold and italic, web links, quotes and tables.
Footnotes and endnotes become Markdown footnotes (`[^1]`), and comments become
footnotes after the commented text (`[^c1]`, with author and date). Pictures, headers
and footers are left out, and the preview says how many pictures were skipped. Both keep the original file beside the note. Public
URL capture is single-page, bounded, and cannot bypass logins or access controls.
Content is untrusted, never executed as scripts/macros.

AI is optional. A local runtime/model is not bundled and requires deliberate setup;
no paid provider is needed for the intended free local-AI path. Real-model quality,
hardware and thermal qualification remain open. Network-provider use and cost are
explicit opt-ins. AI edits require review; the MCP adapter is read-only.

## Moving in, properties, publishing and more

- **Other notes apps:** Capture & import → "Import from another notes app". Preview first, read
  the warnings, then Import: it writes a new folder, never overwrites a note, and only reads
  your export. The importers were tested with made-up exports, not real ones, so spot-check
  the result.

  | From | Choose |
  | --- | --- |
  | Notion | "Markdown & CSV" export (.zip or folder) |
  | Evernote | .enex file, or a folder of them |
  | Google Keep | Takeout .zip or folder |
  | Bear | .bear2bk, .textpack or .textbundle |
  | Roam | JSON export (file or .zip) |
  | Logseq | file graph (folder or .zip); database graphs aren't read |
  | Apple Notes | the folder from its Markdown export |
  | OneNote | pages or sections exported as .docx |
  | Other | a folder or .zip of Markdown |

- **Obsidian:** open "Bring existing notes" to make a checked, byte-for-byte copy, then run the
  Round-trip check. Dataview and other plugins' content isn't run.
- **Relations and formulas:** a property that holds `[[links]]` is a relation. In Properties
  and views, add formula columns one per line as `name = formula` (see Formula help). They are
  never written to your notes and are saved on this computer, not in the vault.
- **Links to a block:** "Copy link to this block" (Ctrl+K) gives a `[[Note#^id]]` link to a
  paragraph, list item, table, quote or code block.
- **Publish selected notes:** Boards & views → Publish selected notes. Select notes, preview
  every file, then publish into a new or empty local folder, or into a folder published to
  before, which is then updated in place. Nothing is uploaded unless you choose Push (see "Put
  your site online for free"). Properties, comments and links to notes you didn't select are
  left out. Attachments go as they are, so check photos for location data and PDFs for active
  content.
- **Web clipper:** install the Duacerbo Web Clipper browser extension (sent with the
  beta; see its README). It saves the article, your selection or the whole page as
  Markdown in `Downloads/Duacerbo Clips`. In Duacerbo, Capture & import → "Web clips" →
  "Check for clips", then Review and Import; the note goes into `Clippings` and the
  downloaded file is left as it is. Nothing is sent anywhere.
- **Live preview:** the editor shows formatting as you type; Markdown symbols appear again
  on the line the cursor is on, so you always edit the real text. Click a task box to tick
  it; Enter continues a list; Tab indents (press Esc, then Tab, to move focus out of the
  editor). Code blocks are highlighted for JavaScript/TypeScript, Python, JSON, CSS, HTML,
  Rust, SQL, YAML, Go, Java, C/C++, shell and PowerShell. Read view still shows the fully
  rendered note.
- **Maths:** write TeX between dollar signs, `$E = mc^2$` inline or `$$ … $$` on lines of
  their own, and it is typeset once the cursor moves away (in the editor and in Read view).
  Click a formula to edit its source; while you edit a `$$` block, the typeset result shows
  underneath. Amounts like "$5 and $10" stay text, and `\$` is a plain dollar sign. A
  mistake shows the formula in red instead of breaking the note. Typesetting is done by a
  local copy of KaTeX; links and HTML inside formulas are not allowed.
- **Pictures in the editor:** `![[picture.png]]` (or `![[picture.png|300]]` for a
  width in pixels) and `![description](folder/picture.png)` show the picture from your
  vault while you write. On the line you are editing, the text stays visible with the
  picture after it. Pictures from the internet are never loaded; they stay as text.
- **Link previews:** hover over a `[[link]]` in Read view to see the linked note in a
  small card; in the editor, hold Ctrl (Cmd on a Mac) while hovering, so previews never
  pop up while you write. Links to a heading (`[[Note#Heading]]`) show that section.
  Click a link inside the card to open that note; press Esc or move away to close it.
- **Callouts and tables in the editor:** `> [!tip] Title` callouts show as a coloured
  box (note, tip, warning, danger, example, quote and the other Obsidian types), and
  tables show as tables. Click a table, or move into it with the arrow keys, to edit its
  rows as text; it is drawn again when you leave it.
- **Tabs:** every note you open gets a tab, placed after the one you were on; tabs stay in
  the order you leave them, and you can drag them into a new order. Unsaved edits stay in
  their tab when you switch (a dot marks the tab), and are also kept as a protected draft.
  Ctrl+Tab and Ctrl+Shift+Tab (or Ctrl+PageDown and Ctrl+PageUp) move between tabs, Ctrl+Alt+1–9 jump to one, Ctrl+W closes
  the current tab, a middle click closes any tab, and Ctrl+Shift+PageUp/PageDown move the
  current tab. "Reopen closed tab" is in the command palette (Ctrl+K).
- **A second note beside:** "Beside" (or Ctrl+\) shows another note, read only, next to
  the one you are editing. Alt+click a tab or a link to open it beside. Links in it open
  in the editor; "Edit" swaps the two notes. It closes when you choose Split or Mind map.
- **AI on selected text:** select some text and press "AI" in the editor toolbar (or use
  the "AI:" commands in the command palette): improve writing, fix spelling and grammar,
  make shorter, summarise, turn into tasks, or your own instruction. It uses the AI set
  up under AI assistant (a local service by default). Only the selected text is sent; with
  a paid provider you first see exactly what will be sent. The suggestion appears above
  the editor with "Replace selection", "Add below" and "Discard". Accepting it changes only
  the unsaved draft: Ctrl+Z undoes it, and the note is written when you save.
- **Meaning-based search:** install a local embeddings model (with Ollama: `ollama pull
  nomic-embed-text`), then in AI assistant → "Meaning-based search" press "Build or update
  index". Afterwards press "Meaning" next to the search box to find notes by what they are
  about, and see "Related by meaning" in the Links panel. Only a local service is used, so
  your notes never leave the computer; the index is a cache outside your vault (Clear
  index removes it) and is updated after each save. Building can be stopped and resumed.
- **Due dates and reminders:** in Tasks, press "Dates…" next to a task; or put the cursor on
  a task line and use "Task: set due date…" or "Task: set reminder…" in the command palette.
  The task gets "📅 2026-11-20" and "(@2026-11-19 09:00)", which Obsidian's Tasks and
  Reminder plugins also understand. Tasks are listed as Overdue, Today, Next 7 days, Later
  and No due date, and the Tasks button shows how many are overdue or due today. Reminders
  pop up in Duacerbo at their time (Open, Snooze 10 min, Dismiss); they cannot appear while
  Duacerbo is closed.
- **Long notes:** typing stays smooth in notes of tens of thousands of lines. The word
  and character counts update when you pause typing.
- **Diagrams:** Canvas → "New diagram" (or the "New diagram" command). Tools: select,
  rectangle, rounded box, ellipse, diamond, sticky note, text, arrow and pen (keys
  V R U O D N T A P). Without a mouse: pick a shape tool and press Enter to place it;
  select a shape, press A, Tab to another shape and press Enter to connect them.
  Drag across empty space to select several shapes (Shift adds to the selection);
  hold Space and drag, or scroll, to move around. Shapes snap into line with their
  neighbours as you move or resize them, with guide lines; hold Alt to place freely.
  Ctrl+S saves; PNG (Ctrl+E) or SVG (Ctrl+Shift+E) saves an image beside the diagram that you can embed in a
  note with `![[...]]`. Diagrams are standard .canvas files and open in Obsidian; pen strokes
  are kept in an extra field other apps may ignore.
- **More shapes and styles:** the "More shapes" button next to the text tool adds a circle,
  triangle, hexagon, parallelogram, cylinder (database), document and predefined process.
  Select a shape to set a solid, dashed or dotted border; select an arrow to set its line
  (solid, dashed, dotted), route (curved, straight, elbow) and arrowheads. The last colour
  swatch picks any colour. Shift while resizing keeps a shape's proportions.
- **Mind maps:** Canvas → "New mind map", or "Mind map" in the diagram editor with a shape
  selected as the centre. Tab adds a child, Enter a sibling, F2 edits, the arrow keys move
  between topics, Ctrl+. collapses or expands a branch (a collapsed topic shows "+N"),
  Delete removes a branch. Drag a topic onto another to move it there. The map lays itself
  out on both sides or on the right only. F6 moves between the canvas and the toolbar. In a
  note's Mind map view, "Open as editable mind map" makes a mind-map canvas from its
  headings and lists without changing the note. Mind maps are ordinary .canvas files:
  Obsidian shows the same topics and branches.
- **Themes:** Settings & safety → Workspace settings → Visual theme. Midnight and Paper
  are the defaults; community palettes (Catppuccin, Rosé Pine, Nord, Tokyo Night,
  Dracula, Gruvbox, Solarized) are included. The editor font can be sans, serif or
  monospace.

## Put your site online for free

Publishing writes the site into a folder on this computer. To put it online, publish into a
clone of a Git repository and let a free host build the site from that repository. Duacerbo
runs your computer's own `git`; it never sees or stores a password or token.

**Once:**

1. Create an empty repository at your Git host (GitHub, GitLab, Bitbucket). Clone it with
   your usual Git tool, for example `git clone <address>` or GitHub Desktop, and sign in
   there. Duacerbo uses that same sign-in.
2. In Duacerbo, Publish selected notes: pick the notes, Preview files, and enter the clone as
   the **Site folder** (or a `docs` folder inside it), then Publish these files.
3. Choose **Commit the site**. Only the files Duacerbo wrote are committed. Anything else you
   staged stays staged and out of that commit.
4. Choose **Push…**. A question shows the repository, the branch, the remote and its address.
   Allow it only if that is where the site should go. Push sends every commit on the branch,
   not only the site. Git's own settings and hooks apply, as at a terminal.
5. Connect a host to the repository (below). It publishes each push.

**Every update:** edit your notes, then Preview files, Publish these files into the same
folder, Commit the site, and Push.

**What publishing again changes.** `.duacerbo-site.json` in the site folder lists the files
Duacerbo wrote and a fingerprint of each. Publishing again replaces those that changed,
adds pages for newly selected notes, and removes the pages and attachments of notes you
deselected. It never changes files it didn't write, such as `CNAME`, a README or `.git`.
If you edited one of its pages by hand, or a file it didn't write is where a new page would
go, nothing is written and the files are named. Your host may serve that list with the site; it
shows only file names and fingerprints. A folder with other files that is not in a Git
repository is refused: choose a new or empty folder instead.

**If git isn't installed,** Duacerbo says so and the folder still works: commit and push it
with another Git tool, or upload the folder to any web host.

**Free hosts that build from your repository:**

- **GitHub Pages:** free for public repositories; a private repository needs a paid GitHub
  plan. In the repository, Settings → Pages → Deploy from a branch, then choose the branch and
  `/ (root)` or `/docs`. Add an empty file named `.nojekyll` to the site folder, so folders
  whose names start with `_` are published too. The site appears at
  `https://<user>.github.io/<repository>/`.
- **Cloudflare Pages:** free; works with private repositories. Workers & Pages → Create →
  Pages → Connect to Git. Leave the framework preset as None and the build command empty, and
  set the output directory to the site folder (`/` or `docs`).
- **Netlify:** free starter plan; works with private repositories. Add new site → Import an
  existing project → pick your Git host. Leave the build command empty and set the publish
  directory to the site folder.

**Your own domain:** add it in the host's settings, then at your domain registrar point the
name at the host with a DNS `CNAME` record (for example `notes.example.org` →
`<user>.github.io`, `<project>.pages.dev` or `<site>.netlify.app`). GitHub Pages keeps the
domain in a `CNAME` file in the site folder; Duacerbo leaves that file alone.

## Plugins and updates

**Plugins** are small scripts in a vault's `.duacerbo/plugins/<id>/` folder.
- Each runs in a sandbox with no network.
- It can do only what you approve: add commands, read the open note or other notes, suggest an edit to the open note, or show a message.
- It acts only when you run one of its commands, and a suggested edit changes nothing until you apply it.
- Enable or disable plugins under **Settings & safety → Plugins**. A plugin whose files change is stopped until you enable it again.
- Obsidian plugins do not work here.
- **Duacerbo plugins**, in the same section, lists the plugins included with the app (broken
  links, sort list, footnote tidy, word count, table of contents, open tasks, tidy note).
  **Add to this vault** copies one into the vault without using the network; it stays off until
  you enable it.
- The source package has the plugin reference and these plugins in `examples/plugins/`, and the
  author kit in `tools/duacerbo-plugin.mjs`.

**Updates** are installed by hand. Under **Settings & safety → Updates**, Duacerbo can check signed update information, but only when you ask. It never offers an older version, and it can check that a downloaded installer is the signed file. Update checks are not set up in this beta.

## Upgrade and uninstall

Install the newer package through the same package manager. Keep independent
backups first. A package upgrade is not proof of every settings migration.

Debian/Ubuntu: `sudo apt remove duacerbo` (or `sudo apt purge duacerbo`).
RPM: `sudo dnf remove duacerbo`.
Removing the package must not delete user-owned workspaces, backups, models or
settings. No installer cleanup routine is allowed to traverse those folders.
The package creates no autostart/background service or scheduled task.

## Limits and troubleshooting

Only x86_64 packages are currently built. Do not assume ARM, all distributions,
Wayland, screen-reader, IME or physical-desktop qualification from headless tests.
Use the matching release's actual evidence/support matrix, not feature presence.
System fonts must cover the languages you use; CJK/emoji/font coverage is not
provided by the package itself. Do not disable WebKit sandboxing or host security
to hide a launch problem. Report the package version, distribution/desktop and
non-sensitive error details; do not include notes, credentials or vault contents.

The Apache-2.0 licence text is installed beside this guide, and the third-party
notices in `/usr/share/doc/duacerbo/third-party/`. Downloads, release notes, the
privacy page and support are at https://github.com/bsalas77/duacerbo-app.

## Helping test the beta

Before installing, check the package against the `SHA256SUMS` file from the releases page:
`sha256sum --ignore-missing -c SHA256SUMS`. The packages are not signed, so the
checksum is the way to confirm you have the published build.

Most useful to try:

- Open a copy of a real Markdown or Obsidian vault and browse, search and edit.
- Save, close and reopen notes; check that nothing else in the file changed.
- Make a snapshot backup to a separate folder and restore it into a new folder.
- If you use an encrypted backup, use Check, then restore it into a new folder. Keep the password
  somewhere safe: without it the backup can't be opened by anyone. The older snapshots in that
  folder, and backups from Run backup now, are not encrypted.
- Try your desktop (GNOME, KDE, others; X11 or Wayland), and any input method
  or screen reader you normally use.

Report problems in Issues: https://github.com/bsalas77/duacerbo-app/issues. Include the
distribution and version, the desktop and session type, what you did and what you
expected. Note whether the window opened slowly, froze, or used a lot of CPU or
memory. Report security problems privately, as SECURITY.md on that page explains.
Never post note contents, credentials or vault files.
