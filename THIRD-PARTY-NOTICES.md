# Third-party notices

Duacerbo is licensed under the Apache License 2.0. It includes open-source components under
their own licences, listed below and in the files that ship with every package.

## In each package

The Linux packages install these files in `/usr/share/doc/duacerbo/third-party/`:

- `NOTICES.txt`: the notices and licence texts of every Rust crate built into the app, from the
  locked dependency graph;
- `inventory.json`: the same crates with their declared licences and checksums;
- `bundle-manifest.json`: checksums of these files;
- `notices-review-bundle.zip`: each crate's own licence documents, and the source archives of the
  five crates licensed under the Mozilla Public License 2.0, as that licence asks.

Each release also has a CycloneDX software bill of materials (`duacerbo-<version>.cdx.json`)
listing every bundled component and version. No AI model is bundled.

## Colour themes

The "Community favourites" themes (`app/public/themes.css`) use colour values from these
MIT-licensed palette projects, adapted to Duacerbo's design tokens; a few text and accent
colours are adjusted for WCAG AA contrast. No code, fonts or artwork from the projects is
included. Duacerbo is not affiliated with or endorsed by them.

| Theme | Palette project | Licence and copyright notice (from the project's licence file, 2026-11-12) |
| --- | --- | --- |
| Catppuccin Latte, Catppuccin Mocha | Catppuccin — https://github.com/catppuccin/catppuccin | MIT. Copyright (c) 2021 Catppuccin |
| Rosé Pine Dawn, Rosé Pine Moon | Rosé Pine — https://github.com/rose-pine/rose-pine-theme | MIT. Copyright (c) 2023 Rosé Pine |
| Nord | Nord — https://github.com/nordtheme/nord | MIT. Copyright (c) 2016-present Sven Greb |
| Tokyo Night | Tokyo Night — https://github.com/enkia/tokyo-night-vscode-theme | MIT. Copyright (c) 2018-present Enkia |
| Dracula | Dracula Theme — https://github.com/dracula/dracula-theme | MIT. Copyright (c) 2023 Dracula Theme |
| Gruvbox Dark, Gruvbox Light | Gruvbox by Pavel Pertsev (morhetz) — https://github.com/morhetz/gruvbox | MIT/X11, as stated in the project's README (the repository has no licence file or copyright line) |
| Solarized Light, Solarized Dark | Solarized — https://github.com/altercation/solarized | MIT. Copyright (c) 2011 Ethan Schoonover |

Each of the projects above is distributed under the MIT licence, whose permission notice is:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this
> software and associated documentation files (the "Software"), to deal in the Software
> without restriction, including without limitation the rights to use, copy, modify, merge,
> publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons
> to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or
> substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
> PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE
> FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
> OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
> DEALINGS IN THE SOFTWARE.

## Editor (CodeMirror 6)

The note editor bundles CodeMirror 6 and the Lezer parsers (https://codemirror.net), all under
the MIT licence, copyright Marijn Haverbeke and others. The bundle lives in
`app/public/vendor/` and is built reproducibly from the pinned lock file in
`app/editor-vendor/` (`node build.mjs`). Each package's own licence text is reproduced in
`app/public/vendor/codemirror-licenses.txt`, which ships inside the app. Bundled packages
(37, exact versions): @codemirror/autocomplete 6.20.4, @codemirror/commands 6.11.1, @codemirror/lang-cpp 6.0.3, @codemirror/lang-css 6.3.1, @codemirror/lang-go 6.0.1, @codemirror/lang-html 6.4.12, @codemirror/lang-java 6.0.2, @codemirror/lang-javascript 6.2.5, @codemirror/lang-json 6.0.2, @codemirror/lang-markdown 6.5.2, @codemirror/lang-python 6.2.1, @codemirror/lang-rust 6.0.2, @codemirror/lang-sql 6.10.0, @codemirror/lang-yaml 6.1.3, @codemirror/language 6.13.1, @codemirror/legacy-modes 6.5.5, @codemirror/state 6.7.6, @codemirror/streamparser 6.0.0, @codemirror/view 6.43.15, @lezer/common 1.5.4, @lezer/cpp 1.1.6, @lezer/css 1.3.9, @lezer/go 1.0.1, @lezer/highlight 1.2.5, @lezer/html 1.3.13, @lezer/java 1.1.5, @lezer/javascript 1.5.6, @lezer/json 1.0.3, @lezer/lr 1.4.11, @lezer/markdown 1.8.1, @lezer/python 1.1.19, @lezer/rust 1.0.3, @lezer/yaml 1.0.4, @marijn/find-cluster-break 1.0.4, crelt 1.0.7, style-mod 4.1.4, w3c-keyname 2.2.8.

## Maths (KaTeX)

Maths in notes is typeset by KaTeX 0.19.1 (https://katex.org), MIT licence, copyright
2013-2020 Khan Academy and other contributors. It is built into `app/public/vendor/katex.js`
by the same reproducible build as the editor, and its licence text is in
`codemirror-licenses.txt`. KaTeX's command-line dependency (commander) is not bundled.

KaTeX's fonts (`app/public/vendor/fonts/KaTeX_*.woff2`, 20 files) ship unmodified. They are
copyright 2009-2010 Design Science, Inc. and 2014-2018 Khan Academy, with Reserved Font Names
KaTeX_AMS, KaTeX_Caligraphic, KaTeX_Fraktur, KaTeX_Main, KaTeX_Math, KaTeX_SansSerif,
KaTeX_Script, KaTeX_Size1-4 and KaTeX_Typewriter, and are licensed under the SIL Open Font
License, Version 1.1. The licence text ships next to them as `vendor/fonts/OFL.txt`. The
build checks that every shipped font's own licence field names the OFL 1.1.

## Diagrams (Mermaid)

Mermaid diagrams are drawn by Mermaid 12.4.1 (https://mermaid.js.org), MIT licence, copyright
2014-2022 Knut Sveidqvist. Its published single-file build ships unmodified as
`app/public/vendor/mermaid.min.js`. The build bundles 83 npm packages; each package's own
licence text is reproduced in `app/public/vendor/mermaid-licenses.txt`, which ships inside the
app, and each is listed with its hash in the SBOM. They are under MIT, ISC, BSD-3-Clause,
Apache-2.0 and the Unlicense, except:

- DOMPurify, offered under MPL-2.0 or Apache-2.0: Duacerbo uses it under Apache-2.0.
- elkjs (the ELK layout engine), offered under EPL-2.0 or GPL-3.0-or-later: Duacerbo uses it
  under EPL-2.0. It ships unmodified, in object form inside `mermaid.min.js`; its source code is
  available from https://github.com/kieler/elkjs and as the npm package elkjs 0.12.2.

## Speech to text (whisper.cpp)

Speech to text uses whisper.cpp (https://github.com/ggml-org/whisper.cpp), MIT licence, copyright
2023-2024 The ggml authors, compiled into the app through the whisper-rs and whisper-rs-sys
crates (Unlicense). Its licence text is in `NOTICES.txt` with those crates. No speech model is
bundled: a model you download in Settings comes from the whisper.cpp project's models on
huggingface.co, converted from OpenAI's Whisper models (MIT).

## Rust standard library

The application binary includes the Rust standard library, available under the MIT licence
or the Apache License 2.0 (https://github.com/rust-lang/rust). Both licence texts are in
`NOTICES.txt`.

## Web clipper

The browser extension in `clipper/` contains only Duacerbo code and icons, under Duacerbo's
Apache-2.0 licence (the packaged zip includes `LICENSE`). It has no third-party code.

## Fonts and icons

The interface uses fonts already on the computer. The only bundled fonts are KaTeX's maths
fonts (see "Maths (KaTeX)" above), used only to typeset maths. Interface icons are
Duacerbo's own inline drawings.
