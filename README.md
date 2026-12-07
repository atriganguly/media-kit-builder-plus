<!-- readme-standard: 1.0 -->
# Media Kit Builder Plus

Media Kit Builder Plus is a template for a one-page creator media kit website with a PDF copy, hosted on GitHub Pages.

[![Deploy](https://github.com/atriganguly/media-kit-builder-plus/actions/workflows/deploy.yml/badge.svg)](https://github.com/atriganguly/media-kit-builder-plus/actions/workflows/deploy.yml)

Start here: [What it is](#what-it-is) for everyone, [Quick start](#quick-start) to run it, [Usage](#usage) to make it yours, [For agents](#for-agents) for AI agents.

## What it is

A media kit is the page a creator sends to a brand to show who they are, who follows them and what they offer. This template turns one file of content into that page and a matching PDF, for creators and the people who set it up for them. It ships with an invented sample creator, so work through the [launch checklist](LAUNCH_CHECKLIST.md) before sharing it. You can [see the sample site](https://atriganguly.github.io/media-kit-builder-plus/).

## Status

<!-- generated:status start -->
**Stage:** stable. Released and available to copy; it ships with sample content that must be replaced before sharing. Last verified: 2026-12-08.
<!-- generated:status end -->

<!-- generated:ledger start -->
| Works today | Not yet | Will not do |
| --- | --- | --- |
| Build the site and an A4 PDF from one content file |  | Run a server or database |
| Choose between six designs |  | Keep published rates private |
| Edit content and photos from the page itself, when an admin key is set |  |  |
| Update personal copies from the latest release |  |  |
<!-- generated:ledger end -->

## Quick start

Requires Node 22.18 or newer (`.nvmrc` pins the version CI uses).

```bash verify
npm ci
npm run check:data
npm test
```

The content check and the tests pass. Then start the local site and open the address it prints:

```bash
npm run dev
```

## Usage

### Edit the content

The content of the page, including its title and link preview, comes from [src/data/kit.data.json](src/data/kit.data.json). You can edit it on github.com and commit to `main`, which rebuilds the site and the PDF. A mistyped field fails the build (type check and content check in CI), so the broken edit is not published.

Put images in `public/images/` and reference them with a relative path such as `"./images/photo.jpg"`.

### Publish on GitHub Pages

1. Create a copy of this repository and keep it public if you use a free GitHub account. Everything in it, including rates, is then publicly readable.
2. Open **Settings -> Pages -> Build and deployment** and set **Source** to **GitHub Actions**.
3. Push to `main`, or run **Actions -> Build & Deploy Media Kit -> Run workflow**.

The site appears at `https://USERNAME.github.io/REPOSITORY/`.

### Share a PDF

| Need | How |
| --- | --- |
| The standard kit | Send the site link, or the `media-kit.pdf` file under it. Each deploy rebuilds it as an A4 PDF with selectable text |
| A tailored version (one topic, a chosen package, rates hidden) | Set the filters on the page, click **Export Custom View (PDF)**, choose *Save as PDF* with default margins and background graphics on |
| A local PDF | Run `npx playwright install chromium` once, then `npm run build:full`. The file is `dist/media-kit.pdf` |

### Choose a design

Set the design in the editor's **Design** tab, or with `meta.template`: `editorial`, `bold`, `clean`, `maison`, `hearth` or `kindred`. The `maison`, `hearth` and `kindred` designs also offer colour palettes (`meta.palette`).

With demo mode off, changing the design keeps your content. With demo mode on, it swaps in the new design's sample content. Optional extra pages (story, testimonials, a wall of Instagram posts) live in the `expanded` block.

`npm run generate:previews` renders each design's sample kit to `dist/previews/` after a build.

### Edit from the page

The in-page editor changes the content file and `public/images/`, then publishes them as one commit.

1. Set `ADMIN_KEY` to a long random passphrase (see [Configuration](#configuration)).
2. Open the site, click **Admin login** (or add `#admin` to the address) and enter the key.
3. Edit, check the problems panel, then open **Go live**.
<!-- readme-lint-ignore: weak-word -->
4. Paste a fine-grained GitHub token for this repository only (Contents: read and write), click **Unlock publishing**, then **Go live**.

Photos are redrawn in the browser before upload: they are resized to at most 2000 px and lose camera and location details, while GIFs are uploaded unchanged. If the site changed after your draft began, the editor asks whether to load the latest version or replace it with yours.

The admin key only hides the editor, because its salted hash ships with the site. Write access comes from the token, which stays in memory. Drafts stay in the browser's local storage until you publish or discard them.

## Configuration

| Name | Purpose | Required | Default |
| --- | --- | --- | --- |
| `ADMIN_KEY` | Shows the in-page editor. Set it as a repository secret, or in `.env.local` | No | Empty, editor hidden |
| `VITE_SITE_URL` | Public address of the site, for link previews and the QR code. The deploy workflow sets it | No | `meta.liveUrl` |
| `VITE_GH_REPO` | `owner/repo` the editor publishes to. The deploy workflow sets it | No | Empty |
| `VITE_GH_BRANCH` | Branch the editor publishes to. The deploy workflow sets it | No | `main` |
| `SYNC_TOKEN` | Repository secret that turns on updates in a [personal copy](#update-personal-copies) | No | Empty, updates off |

[.env.example](.env.example) lists the local ones. Values prefixed `VITE_` are embedded in the public site, so keep secrets out of them.

### Rates visibility

`pricing.defaultPublicVisible` and the address options `?rates=false` and `?rates=true` control what the page displays, which helps when sending a rate-free link. The rates remain readable in the repository and in the site's files. To keep rates private, remove the numbers from the content file and send them by email.

To change visibility without a redeploy, set `pricing.remoteFlagUrl` to the raw address of a public GitHub Gist containing `{ "publicRatesEnabled": false }`. Rates stay behind a placeholder while the flag loads, with a 1.5 second timeout.

### Domain, account and analytics

- For a custom domain, add it under **Settings -> Pages**, add a `public/CNAME` file containing it, and update `meta.liveUrl`.
- To move the kit to another account, use **Settings -> Danger zone -> Transfer**. The Pages address changes, so update `meta.liveUrl`.
- The site's content security policy blocks third-party scripts. Adding analytics means changing [src/utils/csp.ts](src/utils/csp.ts) as well.

## How it works

The site is a static React and TypeScript page built with Vite and styled with Tailwind CSS. On a push to `main`, GitHub Actions checks the content, runs the tests, builds the site, renders the PDF and the link-preview image in headless Chromium, and publishes `dist/` to GitHub Pages. Pull requests run the build and attach the PDF for download.

## Repo map

```text
src/data/kit.data.json    all content
src/types/mediaKit.ts     content schema
src/components/           page sections
src/templates/            designs and colour palettes
src/admin/                in-page editor
src/styles/print.css      PDF and print rules
scripts/                  PDF generation, content and launch checks, README tools
tests/                    unit tests
docs/                     further documentation
.github/workflows/        deploy, pull request checks, release, template sync, README check
```

## For agents

Canonical rules are in [AGENTS.md](AGENTS.md).

| Task | Command |
| --- | --- |
| Install | `npm ci` |
| Type check | `npm run typecheck` |
| Test | `npm test` |
| Content check | `npm run check:data` |
| Build with PDF | `npm run build:full` |
| README check | `python scripts/readme/readme_lint.py --strict` |

- Keep content in `src/data/kit.data.json`.
- Add no server or database.
- Update this README when documented behaviour changes.

## Develop

Run the commands under [For agents](#for-agents) before pushing. After a layout change, open the PDF and check each page.

### Update personal copies

Personal kits are copies of this repository. The [sync workflow](.github/workflows/sync-template.yml) runs in each copy daily, or from **Actions -> Sync from template -> Run workflow**, and applies the latest release. It replaces the code, keeps `src/data/kit.data.json`, `public/images/` and `public/CNAME`, and publishes if the checks and build pass with that kit's content.

- Each copy needs a `SYNC_TOKEN` secret: a fine-grained token for that copy with Contents and Workflows read and write. Renew it before it expires.
- Make code changes in this repository, because an update overwrites code edits in a copy.
- Make new data fields optional or give them defaults, or older kits fail the checks and stay on their current version.
- GitHub may pause the daily schedule after 60 days without repository activity. Re-enable it in the Actions tab.

Releasing a new version is described in [docs/RELEASING.md](docs/RELEASING.md).

## Docs

| Doc | For |
| --- | --- |
| [LAUNCH_CHECKLIST.md](LAUNCH_CHECKLIST.md) | Anyone about to share a kit |
| [docs/DATA_AND_EDITOR.md](docs/DATA_AND_EDITOR.md) | Content model, editor rules and palettes |
| [docs/TEMPLATE_AUTHORING.md](docs/TEMPLATE_AUTHORING.md) | Adding a design |
| [docs/RELEASING.md](docs/RELEASING.md) | Versions and releases |

## Licence

LicenseRef-Proprietary: all rights reserved. No licence file is included, so that creators' photos, copy and data are not licensed for reuse.
