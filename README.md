<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/blau021/folioforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="blau021/folioforge star, fork and clone history" src="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/blau021/folioforge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="blau021/folioforge sponsor" src="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/blau021/folioforge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">FolioForge</h1>

<p align="center">
  A full-featured, private word processor for <code>.docx</code> and <code>.odt</code> that runs right in your browser.
</p>

<p align="center">
  <a href="https://github.com/blau021/folioforge/stargazers"><img src="https://img.shields.io/github/stars/blau021/folioforge?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/blau021/folioforge/commits"><img src="https://img.shields.io/github/last-commit/blau021/folioforge" alt="Last commit"></a>
  <a href="https://github.com/blau021/folioforge/issues"><img src="https://img.shields.io/github/issues/blau021/folioforge" alt="Open issues"></a>
  <a href="https://github.com/blau021/folioforge"><img src="https://img.shields.io/github/languages/top/blau021/folioforge" alt="Top language: TypeScript"></a>
</p>

---

## Table of contents

- [About this repository](#about-this-repository)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start and installation](#quick-start-and-installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Self-hosting and deployment](#self-hosting-and-deployment)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## About this repository

FolioForge is a mirror of [stffnb/edentext](https://github.com/stffnb/edentext), a web-based word processor
for documents ranging from quick notes to full-length books. It keeps the upstream source, file layout,
and documentation, and is maintained under the `blau021` owner. The upstream project describes itself as
free, open source, and private by design: processing runs locally in the browser, and documents do not
leave your computer unless you turn on an optional feature that sends data, such as the AI assistant or
a shared collaboration session.

> [!NOTE]
> The upstream project is in **beta** and actively developed. Keep backups of documents you care about.
> The browser keeps the last three versions of the open document in case a file fails to load.

## What it does

FolioForge lets you create, open, edit, and save word processing documents entirely in a web browser.
It opens and saves Open Document Text (`.odt`) and Office Open XML (`.docx`) files, and it can export
to PDF (including PDF/A), plain text, Markdown, HTML, RTF, and EPUB. It also opens `.rtf`, `.txt`,
`.md`, and `.html` files.

The editor aims for layout fidelity with Microsoft Word, LibreOffice, and WPS Office. Automated
round-trip and layout tests in the upstream project compare output against LibreOffice.

## Features

- **Page layout:** A4 and Letter pages, margins, headers and footers, footnotes, columns, page and line
  numbering, and watermarks. Books can use mirrored margins and start chapters on right-hand pages.
- **File formats:** Opens and saves `.odt` and `.docx`; templates (`.ott`, `.dotx`); a DIN 5008 letter
  gallery; password-protected files in both formats.
- **Styles and typography:** Paragraph, character, table, and list styles with inheritance, chapter
  numbering, drop caps, and OpenType font features.
- **Tables:** Table styles, sorting, and spreadsheet-style formulas.
- **Pictures:** Crop, rotate, and adjust pictures, and wrap text around them. Sections can have their own
  columns, margins, and page numbering.
- **Academic writing:** Table of contents, captions, cross-references, citations and bibliography,
  alphabetical index, fields, and LaTeX formulas.
- **Forms and printing:** Checkboxes, drop-down lists, and date fields; print preview with page ranges;
  PDF export with bookmarks and links; an accessibility check.
- **Productivity:** AutoText with categories and search, a quick access toolbar, a Favorites tab, and
  custom templates.
- **Review:** Track changes, threaded comments with margin balloons, document comparison and merging,
  printable markup, spell check, synonyms, and English grammar check.
- **Real-time collaboration:** Several people can edit one document through a link, with shared cursors,
  a session chat, and a read-only link. Shared sessions are end-to-end encrypted.
- **Optional AI assistant:** Works with your own provider or a local model. It can be switched off, and
  requests go directly to the provider without an intermediary server.
- **Dictation:** Speech is inserted at the cursor using the browser's speech recognition or a self-hosted
  speech server such as Whisper.
- **Offline and private:** Works offline as an installable app. Documents autosave in the browser, and
  private windows leave nothing behind after closing.

<details>
<summary>Spell check, synonym, and interface languages</summary>

**Interface:** Indonesian, German, English, Spanish, French, Italian, Dutch, Polish, Portuguese, Greek,
Russian, Ukrainian, Arabic, Persian, Japanese, Korean, Chinese (Simplified), and Chinese (Traditional).

**Spell check:** Indonesian, German, English, Spanish, French, Italian, Dutch, Polish, Portuguese, Greek,
Russian, Ukrainian, Arabic, Persian, and Korean.

**Synonyms:** All spell-check languages except Dutch, Greek, Persian, and Korean.

**Grammar check:** English.

</details>

## Quick start and installation

FolioForge is a Vite and Svelte application. The repository ships a `package-lock.json`, so use `npm ci`
for a reproducible install.

### Prerequisites

- [Node.js](https://nodejs.org/) with npm
- [Git](https://git-scm.com/)
- Docker, optional, for container builds

### From source

```bash
git clone https://github.com/blau021/folioforge.git
cd folioforge
npm ci
```

### With Docker

The repository includes a `Dockerfile` at the root.

```bash
docker build -t folioforge .
```

## Usage

To list the available npm scripts defined in `package.json`, run:

```bash
npm run
```

Run a script by name with `npm run <script>`.

To regenerate the showcase documents (`.odt` and `.docx` files in `docs/showcase/`), run the build script
described in the upstream README:

```bash
node scripts/showcase/run.mjs
```

Inside the app, **File → Collaborate…** starts a collaboration session for the open document.

To save changes in Chrome or Edge, Save writes back to the opened file. In other browsers, each save is a
download. To choose a save location, enable "Always ask where to save" in the browser settings.

## Project structure

```text
folioforge/
├── src/                 Svelte application source (App.svelte, lib/, assets/)
│   ├── lib/ai/          AI assistant client and tools
│   ├── lib/collab/      Real-time collaboration (sessions, carets, encryption helpers)
│   └── lib/components/  UI components (dialogs, panes, ribbon elements)
├── public/              Static assets: dictionaries, thesauri, fonts licenses, favicons, service worker
├── relay/               Collaboration relay server (server.mjs, Dockerfile)
├── packages/            Published helpers: app (Vite plugin), embed (element and React wrappers)
├── desktop/             Desktop packaging files (Electron configuration, Flatpak metadata)
├── charts/edentext/     Helm chart for self-hosting
├── docs/                Architecture notes, self-hosting and headless-testing guides, README translations
├── scripts/             Build, license, thesaurus, and showcase generation scripts
├── site/                Static site pages (about, license, commercial)
├── index.html           Application entry point
├── Dockerfile           Container build for the web app
└── package.json         npm manifest and scripts
```

## Development

1. Install dependencies with `npm ci`.
2. Start the development server using the dev script listed by `npm run`.
3. Read the architecture notes in [`docs/architecture/`](docs/architecture/), starting with
   [`features.md`](docs/architecture/features.md) and [`components.md`](docs/architecture/components.md).
4. For automated browser testing, see [`docs/headless-testing.md`](docs/headless-testing.md).
5. Check the [`CHANGELOG.md`](CHANGELOG.md) for release history and known limitations.

Project-specific guidance for automated coding agents lives in [`AGENTS.md`](AGENTS.md) and
[`CLAUDE.md`](CLAUDE.md).

## Self-hosting and deployment

The upstream project documents self-hosting in [`docs/self-hosting.md`](docs/self-hosting.md).
Relevant files in this repository include:

| Item | Location | Purpose |
| --- | --- | --- |
| Container image | [`Dockerfile`](Dockerfile) | Builds the web application |
| Relay image | [`relay/Dockerfile`](relay/Dockerfile) | Builds the collaboration relay |
| Helm chart | [`charts/edentext/`](charts/edentext/) | Kubernetes deployment, including relay templates |
| Chart tests | [`scripts/test-helm-chart.sh`](scripts/test-helm-chart.sh) | Validates the Helm chart |
| Runtime config | [`public/edentext.config.json`](public/edentext.config.json) | Static configuration file shipped with the app |

Collaboration needs a relay. Details are in [`relay/`](relay/) and the architecture notes under
[`docs/architecture/`](docs/architecture/), such as [`collab-relay.md`](docs/architecture/collab-relay.md).

## Contributing

Contributions are welcome. A typical workflow:

```bash
git clone https://github.com/blau021/folioforge.git
cd folioforge
git checkout -b my-change
npm ci
# make your changes, then run the checks listed by `npm run`
git commit -am "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub. For bug reports, open an issue at
<https://github.com/blau021/folioforge/issues>. Documents that display differently from Word, LibreOffice,
or WPS Office are especially useful; attach the file or a stripped-down copy.

To report a security issue, follow the process in [`SECURITY.md`](SECURITY.md).

## License

The upstream project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See
[`LICENSE`](LICENSE) for the full text. Commercial licensing terms are described in
[`LICENSE.commercial.md`](LICENSE.commercial.md). Third-party components and fonts are listed in
[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md), [`NOTICE.md`](NOTICE.md), and
[`public/licenses.txt`](public/licenses.txt).

## Provenance and credits

FolioForge is based on [stffnb/edentext](https://github.com/stffnb/edentext), created by its upstream
authors. The source code, documentation, and assets in this repository come from that project, and
upstream credit belongs to its contributors.

The git history of this repository has been re-authored to the `blau021` owner. Commit history therefore
does not reflect the upstream authorship. For the original development history, refer to the upstream
repository.
