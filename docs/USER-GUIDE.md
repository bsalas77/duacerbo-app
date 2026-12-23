# Duacerbo for Linux — beta

Duacerbo is a local-first Markdown application. This is a public beta: keep an
independent copy of your notes rather than making Duacerbo their only home. No account, Node,
terminal server, paid AI API, or separately installed plugin is needed to use
the built-in editor, search, tasks, history, and snapshot backups.

## Install and open

On Ubuntu or Debian, open the `.deb` with your desktop's package installer if
available. Otherwise run `sudo apt install ./Duacerbo_0.14.0_amd64.deb`
in the directory containing the downloaded file. APT resolves GTK/WebKit system
dependencies; the first installation can need Internet access and administrator
permission. No private repository or hosted Duacerbo service is required.

Open **Duacerbo** from the application menu. Choose a user-owned folder outside
`/usr`, `/opt`, or the installation resources. Start with a new folder or a copy
of your existing Markdown workspace. Review starter files before copying them.
Your ordinary Markdown files remain the authoritative data.

On Fedora, run `sudo dnf install ./Duacerbo-0.14.0-1.x86_64.rpm`. This release
was tested on Ubuntu 24.04 and 26.04, Debian 13 and Fedora 44 (x86_64).

## Protect your work

- Save notes explicitly and check that the status says saved/protected.
- Review conflict warnings; do not overwrite an external version blindly.
- Choose a separate backup destination. Verify a restore into a new empty folder
  before relying on backups. Local history is not a substitute for backups.
- Do not use a shared/cloud folder as the only copy while cloud-race testing is open.
- **Lock a note with a password.** Open the note, save it, then Ctrl+K, "Lock this note". Choose a
  password (at least 8 characters) and keep it safe: nobody, including Duacerbo, can open the
  note without it. The note becomes one encrypted file, `<name>.dlock`, in the same folder, and
  the plain file is removed (not put in the trash). Tick "Also remove this note's saved history"
  so no earlier version stays readable in note history. Locked notes are listed under Locked
  notes; Open asks for the password and shows the note, formatted as usual, in an editor of its own. It is not searched,
  linked, sent to AI or plugins, and closes itself after 9 minutes without use (saving what you
  typed). "Remove lock" turns it back into a plain note. A `.dlock` file syncs and backs up
  like any other file; backups made before you locked the note still have the plain text, and so can other
  programs that saw the plain file: your computer's file search index, a cloud folder's version
  history or another sync app. Lock a note before you write anything secret in it where you can.
- In a synced folder, let syncing finish before you switch devices. "Review sync conflicts"
  (Ctrl+K) lists copies that sync tools left, by their names, shows what differs, and lets you
  keep the note or use the copy. Copies it doesn't recognise by name aren't listed. Nothing is
  merged for you.
- **Sync comments, boards and plugins, but not this device's own records.** In the `.duacerbo`
  folder, comments (`comments`), Kanban boards (`kanban-boards.json`) and plugins (`plugins`)
  belong to the vault. History, recovery drafts, trash, search data and journals belong to
  this device: two devices writing them at once only leaves conflict copies. With Syncthing, put
  these lines in the folder's `.stignore`, in this order:

  ```
  !/.duacerbo/comments
  !/.duacerbo/kanban-boards.json
  !/.duacerbo/plugins
  /.duacerbo/*
  ```

  Other sync tools have a similar "ignore" or "exclude" setting. A plugin that arrives from
  another device is off until you turn it on here. What a plugin saves for itself
  (`.duacerbo/plugin-data`) stays on each device.
- **Comments made on two devices at once are merged.** When a sync tool leaves a conflict copy
  of a note's comments, Duacerbo adds the copy's comments and replies to the note's and removes
  the copy; nothing is dropped, and a comment resolved on either device stays resolved. "Review
  sync conflicts" lists any copy it couldn't merge, and copies of boards or plugin files, which
  it keeps for you.
- **When a note changes on another device while it's open,** and you have no unsaved edits in
  it, Duacerbo shows the new text and says so. If you do have unsaved edits, the note shows
  "External change detected" and nothing is overwritten. Choose Reload disk, Compare, or Save
  draft as copy, or use the Ctrl+K commands that start with "Outside change:".
- **Encrypted backup** (in Snapshot backup) makes one password-protected `.duabackup` file.
  Use a password of at least 12 characters and keep it safe: it can't be recovered. Check
  rehearses a restore without writing anything.
- **What a backup keeps:** every file in the vault, plus comments, plugins, what plugins save
  for themselves, and Kanban boards from `.duacerbo`. It leaves out search caches, note history,
  the trash and recovery files. Plugins restored into a new folder stay off until you enable them
  there.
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
- Adding a calendar by its address is asked once, naming the calendar's host, and remembered
  until you remove the calendar.
- Sharing a note live, and joining a live session, are asked every time.
- Using a plugin directory is asked once, naming its server, and remembered until you remove it.

## Switch vaults

**Open another vault…** (in the command palette, Ctrl+K, and in Settings & safety → Workspace
settings) picks another folder and opens it in place of this one, without restarting. Save the open
note first; a folder you haven't used before is asked about, as above.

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

**Daily note** (Ctrl+Alt+D) still opens today's note. The command palette also has **This week's note**,
**This month's note** and **This year's note**, kept in Weekly, Monthly and Yearly (change the folders
in Workspace settings). Weeks are ISO weeks, starting on Monday. A note in Templates named Weekly.md,
Monthly.md or Yearly.md is used for new ones, with {{date}} and {{title}} filled in.

To give a document to someone who uses Word, choose **Export .docx** next to Save (or "Export as
Word document (.docx)" in the palette). The `.docx` is saved next to the note, with a number if
that name is taken, and includes changes you haven't saved yet. Headings, paragraph styles,
bold, italic, underline, strikethrough, highlight, text colour and size, lists, task lists,
tables, quotes, callouts, code and web links come across. PNG, JPEG and GIF pictures from your
vault go into the document at their own proportions (a width such as `![[chart.png|300]]` is
kept), shrunk to fit the page; other pictures, pictures from the internet and embedded notes
appear as their names. Links between notes become plain text.

To print a note, or to make a PDF of it, choose **Print / PDF** next to Save, press Ctrl+P, or
use "Print or save as PDF" in the palette. The note is laid out as Read view shows it, with
pictures, maths and diagrams, on white pages without the app around it; changes you haven't
saved yet are included. In the print dialog, choose a printer, or **Save as PDF** to make a PDF
(on Linux, Print to File); Save as PDF suggests the note's name for the file. On Windows,
Microsoft Print to PDF works too but asks for a name. Links between notes print as underlined
text.

## The left bar: documents, tables, sheets, diagrams and mind maps

Each kind of work has its own page on the left bar, with a **New** button, a filter box and the
list of what already exists, newest first.

- **Documents:** every note and document. **New document** starts one from a template.
- **Tables:** tables of notes, for an inventory, orders, stories or anything else. Start from
  the Inventory, Orders or Stories template, or a blank table. Each row is an ordinary note in
  `Tables/<table name>/`, and its cells are that note's properties, so rows can link, hold text
  and show up in search.
  - Cells are typed: text, number, date, choice or checkbox. **Add column** asks for the name,
    the type and, for a choice, the choices.
  - Formula columns work things out from other columns (Inventory's value is quantity times
    unit cost). Sort and filter by any column.
  - **Board** shows the rows as cards in lanes, by any choice or checkbox column; moving a card
    changes that cell.
  - **Import CSV** makes a new table from a CSV file (it guesses the column types) or adds the
    rows to an existing table, matching columns by name. **Copy for Excel** copies the table to
    paste into a spreadsheet.
- **Sheets:** a spreadsheet grid of lettered columns and numbered rows, saved as an ordinary
  Markdown note in `Sheets/`.
  - Formulas start with `=`: `=SUM(B1:B5)`, `=AVERAGE(...)`, and also `PRODUCT`, `MIN`, `MAX`,
    `COUNT`, `COUNTA`, `ROUND`, `ABS`, `IF`, `IFERROR`, `AND`, `OR`, `NOT`, `CONCAT`, `LEN`,
    `UPPER` and `LOWER`. A formula that refers to itself, or needs too much work, says so in
    its cell.
  - Up to 1,000 rows and 52 columns. Deleting a row or column moves the formulas that pointed
    past it; a formula that pointed at the deleted cell shows `#REF!`.
  - **Import CSV as a sheet**, and **Copy for Excel**. Changes save by themselves.
- **Diagrams** and **Mind maps:** your `.canvas` diagrams and mind maps. **New mind map** asks
  for the central topic and opens a blank map with it ready to edit.

**Trash** beside an item moves it to the recoverable trash, after asking. Nothing on these pages
deletes for good. Restore it from **Settings & safety → File safety**.

**Empty trash**, in File safety, deletes what is in the trash for good. It says how many items
and how much space first, with Cancel as the default, and then the app asks again. Your note
history is kept. Empty trash is only in the desktop app.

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

**Alt+F10** in a note moves to the formatting toolbar, as in Word. Left and Right move along it,
Enter or Space presses a button, and Escape goes back to where you were typing.

**Alt+Up** and **Alt+Down** move the line you are on. On a list item they move the whole item with
the items under it, past the item above or below at the same level; an item stays inside the item
it belongs to. Shift+Alt+Up or Down copies the line.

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

In the editor you never see the marks behind formatting, not even on the line you are typing
in: no tags, no `#` before a heading, no `**`, `*`, `~~`, `==` or backticks, and no `>` before
a quote. You see headings, bold, italic and the rest, as in a word processor, while the note
stays plain Markdown. Bullets and task boxes are always drawn. It works like this:

- The cursor steps over the hidden marks; every arrow-key press visibly moves it.
- Text typed at the end of a bold (or otherwise formatted) word takes its formatting. To stop,
  press the same button or shortcut again (Ctrl+B for bold), then type.
- Backspace or Delete next to formatted text deletes a letter, never half a mark, and deleting
  part of a formatted word keeps the rest formatted.
- Backspace at the start of a heading, quote or bullet item turns it into normal text; Enter at
  the start of a heading moves the heading down.
- Typing Markdown still works: `# ` at the start of a line makes a heading, and `**word**`
  becomes bold as you type the last `*`.
- Links, `[[wikilinks]]`, pictures and `$maths$` show their source while the cursor is on them,
  so you can change where they point.

Read view shows the finished note, so the bar is hidden there. Choose Edit (Ctrl+1) to change
text.

**Text size for the whole app** (as opposed to the size of selected text) changes the editor,
Read view and the rest of Duacerbo together: A− and A+ at the
right of the bar, Ctrl+= (larger), Ctrl+- (smaller) and Ctrl+0 (default), or Settings & safety →
Workspace settings → "Text size (whole app)". Sizes run from 80% to 150%; the default is 90%. The
size is kept in Duacerbo's own settings on this computer, not in your notes. "Editor font size"
under the same settings still sets the editor's own type before the text size applies.

## Calendar and reminders

**Calendar** in the sidebar shows your events for today and the next 7 days, from calendars you
add. Calendars are read-only: Duacerbo never changes them.

- **Outlook / Microsoft 365:** in Outlook on the web, Settings → Calendar → Shared calendars →
  Publish a calendar → copy the ICS link. Some work and school accounts don't allow publishing.
- **Google Calendar:** Settings → the calendar → Integrate calendar → copy **Secret address in
  iCal format**.
- Open **Calendars and reminders**, give it a name, paste the address and choose **Add
  calendar**. Duacerbo asks once whether to download from that host.
- **Import .ics file…** adds a calendar from a file. It is read once; import it again to update.

The address works like a password: anyone with it can read the calendar. Duacerbo keeps it on
this computer, in its own data folder, never in your vault. If it leaks, reset it in Outlook or
Google and add the new one.

Calendars are fetched when Duacerbo starts, every 30 minutes while it runs (15, 60, or only
when you choose **Refresh now**), and never while it is closed. Outlook and Google update these
feeds slowly, sometimes hours after a change.

**Reminders** pop up in the corner 10 minutes before each event that has a time (choose 5, 15,
30 or off), with **Open calendar**, **Snooze 5 min** and **Dismiss**. They show only while
Duacerbo is open.

**Insert today's agenda** (in the Calendar view or the command palette) writes today's events
into the open note as a list. It goes into the draft like any edit: save when you're ready.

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
  | Notion | "Markdown & CSV" or "HTML" export (.zip or folder) |
  | Evernote | .enex file, or a folder of them |
  | Google Keep | Takeout .zip or folder |
  | Bear | .bear2bk, .textpack or .textbundle |
  | Roam | JSON export (file or .zip) |
  | Logseq | file graph (folder or .zip); database graphs aren't read |
  | Apple Notes | the folder from its Markdown export |
  | OneNote | pages or sections exported as .docx |
  | Other | a folder or .zip of Markdown |

- **Obsidian:** open "Bring existing notes" to make a checked, byte-for-byte copy, then run the
  Round-trip check. Dataview and other plugins' content isn't run. Copying a Duacerbo vault
  this way also brings its comments, plugins, plugin data and boards, as a backup would.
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
- **A note in its own window:** command palette → "Open note in new window" opens the saved
  note in a window of its own, beside the main one, with the same editor and saving. It
  shows notes of the vault that is open in the main window; open or switch vaults there.
  If the same note is changed in two windows, the second save is refused and shows both
  versions, as with any outside change.
- **Sync your computers:** Settings & safety, Sync with your Duacerbo server.
  - Your own server (`duacerbo serve`, see `packaging/docker/README.md`) keeps an encrypted
    copy. Connect with the server's address, a device token and your sync passphrase.
  - Use the same passphrase on every computer; nobody can recover it.
  - Notes changed on two computers keep both versions (Review sync conflicts).
- **Sync on your home network, with no server:** Settings & safety, Sync on your home network.
  - On one computer, open the vault and choose **Make this computer the hub**. On it, choose
    **Invite a computer** and copy the invite. It works once, for ten minutes.
  - On the other computer, open the same vault folder (or an empty one), paste the invite and
    choose **Pair and sync**. It then syncs every 2 minutes, or with **Sync now**.
  - The hub has to have Duacerbo open with that vault. Members that changed notes while it was
    off catch up the next time both are on.
  - Connections are encrypted, and only paired computers can connect. Nothing leaves your
    network. Windows or your firewall may ask whether Duacerbo can accept connections on the
    hub (TCP port 47731, and UDP port 47732 so members can find it when its address changes).
  - Conflicts and removals work as with a server. The hub lists the paired computers and can
    remove any of them; **Unpair** on a member, or **Stop being the hub**, leaves every note
    as it is.
  - A vault syncs one way only: with a server, or on the home network.
- **In a web browser:** `duacerbo serve --vault <notes folder> --data <data folder>` runs the
  same app as a web app at http://localhost:8080, behind a password. Docker image, compose file
  and HTTPS set-up: `packaging/docker/README.md`. Folder choosers, note windows, calendars,
  AI, live sessions and a few other features are desktop-only and say so in the browser.
- **Mermaid diagrams:** a code block marked `mermaid` is drawn as a diagram in Read view,
  hover previews and print / PDF. Every Mermaid diagram type works: flowchart, sequence,
  class, state, entity-relationship, Gantt, pie, mind map, timeline, user journey, Git graph,
  quadrant, XY chart, Sankey, block, packet, architecture and more. Diagrams use the app's
  light or dark colours, and print in light colours. Mermaid is bundled, so nothing is fetched;
  links and click actions inside a diagram are switched off. A diagram that has a mistake
  says why and shows its text. In Word export and published sites, diagrams appear as text.
- **PDF highlights and notes:** double-click a PDF under Attachments, then "Highlights and
  notes" (or use the command palette). The PDF's text is shown page by page: select a passage,
  write a note if you like, and press Highlight. Each highlight is added to a Markdown note
  beside the PDF, `<name>.pdf.annotations.md`, under "Page N" with the passage quoted; saved
  highlights are marked when you open it again. The PDF itself is never changed. Scanned pages
  without text can't be highlighted; run Capture & import → OCR first.
- **Citations:** keep your references in a BibTeX file (`.bib`, as Zotero, JabRef and most
  reference managers export) anywhere in the vault. Type `[@` in a note to choose an entry;
  `[@key]`, `[@key, p. 4]` and `[@one; @two]` work. Read view, print / PDF, Word export and
  published sites show them as (Author Year) with a References list at the end of the note.
  A key with no entry stays as you wrote it, so it is easy to spot.
- **Maths:** write TeX between dollar signs, `$E = mc^2$` inline or `$$ … $$` on lines of
  their own, and it is typeset once the cursor moves away (in the editor and in Read view).
  Click a formula to edit its source; while you edit a `$$` block, the typeset result shows
  underneath. Amounts like "$5 and $10" stay text, and `\$` is a plain dollar sign. A
  mistake shows the formula in red instead of breaking the note. Typesetting is done by a
  local copy of KaTeX; links and HTML inside formulas are not allowed.
- **Pictures in the editor:** `![[picture.png]]` (or `![[picture.png|300]]` for a
  width in pixels) and `![description](folder/picture.png)` show the picture from your
  vault while you write. While the cursor is on a picture's link, the text shows with the
  picture after it. Pictures from the internet are never loaded; they stay as text.
- **Adding a picture:** paste it, drop the file on the note, or choose **Insert picture…**
  (in the command palette, as `/picture` in a note, or under Insert in the toolbar) and pick
  PNG, JPEG, GIF or WebP files. Each is copied into Attachments and linked where the cursor is.
- **Comments:** select some words and press Ctrl+Alt+M (or **Add a comment on the selected
  words** in the command palette, Ctrl+K). The words get a soft yellow highlight; click it, or
  run **Show comments**, to open the comments beside the note. There you can reply, resolve
  (resolved comments are hidden until you press **Show resolved**), delete, or click a comment's
  quote to go to its words. Comments are kept beside the note in `.duacerbo/comments`, never in
  its text, so the note stays plain Markdown for other apps, and comments go with the vault when
  you sync or back it up. They follow a note that you rename with Duacerbo. If the words a comment
  is about are deleted, the comment stays, marked "text no longer found". Comments aren't printed,
  exported or published.
- **Embedded views:** type `/view` to add a list of notes that updates by itself. It is
  written as a block like this, one setting per line:

  ````
  ```view
  filter: type:project status:active
  show: table
  columns: status, due
  sort: due
  ```
  ````

  - `filter` works as in Properties and views. For example, `type:project` means notes whose
    `type` property contains "project".
  - `show` is `table`, `list` or `calendar`. A calendar uses the `date:` property you name, or
    picks one by itself.
  - `sort` takes a property name. Add `desc`, or put `-` in front, for the reverse order.
    Notes without that property come last.
  - `limit` sets how many notes show (50 by default, up to 500). `columns` picks the
    properties to show. Each `formula: name = …` line adds a worked-out column, as in the
    Formulas box.

  Click a note's name to open it. Click anywhere else in the view to change its settings; a
  line it can't use is explained at the top. Views never change any note. In a live session,
  a view shows notes only in the window of the person sharing.
- **Record audio:** choose **Record audio…** in the command palette, or type `/record` in a
  note. Press Record, allow the microphone when asked, then Stop. Listen, then **Save to
  note**: the sound is saved in `Attachments` as `Recording <date and time>.webm` and added
  where your cursor was, as `![[Recording ….webm]]`. In the editor and in Read view it shows a
  Play button. The microphone is used only while you record. A recording stops by itself
  after 40 minutes. On Windows, if the microphone is refused, check Settings > Privacy &
  security > Microphone and let desktop apps use it. Some Linux systems' web views can't
  record; Duacerbo says so.
- **Transcribe a recording:** choose **Transcribe** next to a recording in the editor, or
  **Transcribe recordings in this note** in the command palette. The written transcript goes
  under the recording, in paragraphs with the time each one starts, such as `(1:05)`. It is
  made on this computer by a speech model (whisper.cpp); your recordings are never uploaded.
  The first time, Duacerbo asks you to add a speech model in **Settings & safety → Speech to
  text**: download one there (English or many languages; "base" is about 150 MB, "small" is
  more accurate, about 490 MB and three times slower), or choose a whisper.cpp model file
  (`ggml-….bin`) you already have. Each download comes from huggingface.co and is checked
  against a fingerprint built into Duacerbo. Choose the language of your recordings there
  too, or let it detect the language; English models always transcribe English. Long
  recordings take a while: about a quarter of their length with "base" on a typical
  computer. Press **Stop** (on the button, or **Stop transcribing** in the command palette)
  to keep what is done so far. Transcription is in the desktop app only, and needs a
  processor from about 2013 or later (AVX2) on Intel and AMD computers.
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
- **Whiteboards:** in the diagram editor, the Frame tool (F) draws a named area; drag around
  part of the board, or press Enter for one in the middle, then type its name. Moving a frame
  moves everything inside it. With shapes selected, **Arrange** lines them up (left, centre,
  right, top, middle, bottom), spaces three or more evenly, brings them to the front or sends
  them to the back (Ctrl+] and Ctrl+[), or puts them in a new frame. **Note card** adds a card
  for a note of this vault; double-click it to close the diagram and open the note (you're
  asked first if the diagram has unsaved changes). **Link card** adds a card for a web link;
  double-click asks before opening it, like a link in a note. **Present** shows each frame
  filling the window, in reading order (rows from top to bottom, then left to right): the
  right arrow, Space or a click goes on, the left arrow goes back, Esc ends. Frames, note cards
  and link cards are ordinary .canvas groups, file and link nodes.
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
- **CSS snippets:** put `.css` files in the vault's `.duacerbo/snippets` folder; Workspace
  settings lists them under CSS snippets, each off until you turn it on, for that vault only.
  Reload snippets picks up changes. A snippet that imports a file or loads one by `url()`
  (other than a `data:` URL) is listed with the reason and not applied.
- **Note icons:** add `icon: 📘` (one emoji) to a note's front matter and it shows before the
  note's name in the file list and tabs. Icon names from other apps' icon packs are ignored.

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

## Edit a note together, live

Two or more people on the same network (home, office or a VPN) can type in one note at the same
time.

1. Open the note, then choose **Share this note live…** in the command palette (Ctrl+K). Enter
   the name others will see, and allow the question.
2. The **Sharing live** panel shows an invite such as `duacerbo-live:192.168.1.20:51234/…`. Copy
   it and send it only to the people who should join: anyone who has it can edit while the
   session is open.
3. They choose **Join a live session…**, paste the invite, enter a name and allow the question.
   The note opens in a **Live note** window beside their own vault.

Everyone sees each other's caret and selection, in colour, with a name. Changes made at the same
moment are merged, never lost.

**Undo** (Ctrl+Z) takes back only your own edits, even when someone typed after you; it never
removes another person's text. Ctrl+Y or Ctrl+Shift+Z redoes. If someone has already deleted the
text you typed, there is nothing of yours left to undo there.

- **Only the person sharing saves the note**, with the usual Save. People who joined can use
  **Save a copy** to keep the note in their own vault as `Live copy - <name>.md`.
- **Show the live session** brings the panel back: copy the invite again, see who is there,
  **Remove** someone, or **End session**. Opening another note also ends sharing.
- At most 8 people can join one session, and a note can have up to about a million characters.
- The connection is direct and encrypted with the secret in the invite; nothing goes through a
  server, and the invite works for this session only.
- On Windows, the firewall may ask whether Duacerbo may use the network the first time you share.
  Allow private networks only. The invite uses this computer's address on your network; across
  the internet you need a VPN.
- If the invite says `127.0.0.1`, Duacerbo couldn't find this computer's network address: replace
  it with the address before sending.

## Plugins and updates

**Plugins** are small scripts in a vault's `.duacerbo/plugins/<id>/` folder.
- Each runs in a sandbox with no network.
- It can do only what you approve: add commands, read the open note or other notes, suggest an edit to the open note, suggest changes to up to 20 other notes, show a message, show its results in a read-only panel beside the editor, or keep up to 256 KB of its own settings and data in `.duacerbo/plugin-data/<id>.json`.
- It acts only when you run one of its commands, and a suggested edit changes nothing until you apply it.
- **Changes to several notes** are shown in one dialog, each note's text now and the suggested text side by side. **Apply all and save** saves them all; **Discard all** changes nothing. Before saving, Duacerbo copies the notes to `.duacerbo/plugin-backups/<time>-<plugin>/` and names that folder in a message that stays until you dismiss it. A note that changed after the plugin read it, or that has unsaved typing (open, or in another tab), is left out and listed. A plugin never creates, renames or deletes a note.
- Enable or disable plugins under **Settings & safety → Plugins**. A plugin whose files change is stopped until you enable it again.
- **Safe mode**, in the same section, stops every plugin at once and starts none, in any vault, until you turn it off; it keeps which plugins you enabled. A plugin that gets stuck (its start-up takes over 5 seconds, or it stops answering between commands) is stopped by itself, and the status bar says why.
- Obsidian plugins do not work here.
- **Duacerbo plugins**, in the same section, lists the plugins included with the app (broken
  links, flashcards, sort list, footnote tidy, word count, table of contents, open tasks, tidy note, table
  format, number headings, link converter, orphan notes, folder index, unwrap lines and natural
  dates).
  **Add to this vault** copies one into the vault without using the network; it stays off until
  you enable it.
- **Plugin directories**, in the same section, install plugins that others publish. Paste a
  directory's link (`https://…/index.json#key=…`) and press **Add directory**. Duacerbo asks once,
  naming the server, then lists its plugins with **Install in this vault**, or **Update from …**
  when an older version is in the vault. **Refresh** fetches the list again; **Remove directory**
  forgets it, and plugins you installed stay. Duacerbo's own directory has this link:
  `https://bsalas77.github.io/duacerbo-app/plugins/index.json#key=52cd6ed9246297aef5ea2476aaea7f25599195af7436e2f84b61799a9286445e`
  - Every list is signed, and every package is checked against it before anything is written.
  - An installed or updated plugin stays off until you enable it.
  - A list that has expired can't be installed from until its owner signs it again.
  - Add a directory only if you trust whoever runs it.
- **Flashcards** reviews `Question :: Answer` lines in notes tagged `#flashcards`, one card at a
  time in the side panel: run **Review cards**, then **Show the answer**, then **Again**,
  **Good** or **Easy** from the command palette. The schedule is kept in
  `.duacerbo/plugin-data/flashcards.json`; no note is changed.
- The source package has the plugin reference and these plugins in `examples/plugins/`, and the
  author kit in `tools/duacerbo-plugin.mjs`.
- **Keyboard shortcuts for any command,** plugin commands included: run **Keyboard shortcuts**
  from the command palette (Ctrl+K), press **Set…** beside a command, then the keys. A shortcut
  uses Alt with Ctrl or Shift (for example Ctrl+Alt+J), so it never gets in the way of typing;
  keys typed with AltGr are never taken. The palette shows each shortcut next to its command.
  A plugin's shortcut does nothing while the plugin is off, and works again when it is on.
  Shortcuts are kept on this computer, not in the vault.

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
`sha256sum --ignore-missing -c SHA256SUMS`. `SHA256SUMS` is signed with the Duacerbo release
key, and so is the RPM; [INSTALL.md](../INSTALL.md) shows how to check the signature first.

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
