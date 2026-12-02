# tylerselby

Personal GitHub Pages repository for [TylerSel.by](https://tylerselby.github.io/tylerselby/).

## Repository Overview

This repository was originally created as a GitHub Pages personal portfolio/landing page. It contains two historical site iterations that have been moved to a `trash/` directory, with the root currently holding only this README.

## Branch Structure

| Branch | Purpose | Status |
|--------|---------|--------|
| `master` | Main branch | Active — contains README and archived `trash/` directory |
| `gh-pages` | GitHub Pages deployment | Fully synced with `master` (identical commit history) |

Both `master` and `gh-pages` share the same linear commit history and point to the same HEAD (`8bfc4d5 cleaned slate`). There are no divergences or unmerged changes between them.

## Commit History

| Commit | Message | Description |
|--------|---------|-------------|
| `6d2a31c` | Create gh-pages branch via GitHub | Initial GitHub Pages scaffolding |
| `9e69db3` | easel theme | Applied Easel/Bootstrap-based theme with custom index.html |
| `6f299c1` | Create README.md | Added initial README |
| `9e59031` | update | General update |
| `8bfc4d5` | cleaned slate | Moved all site assets into `trash/` directory |

## Directory Structure

```
tylerselby/
├── README.md                          # This file
└── trash/                             # Archived site assets (not served)
    ├── index.html                     # Easel/Bootstrap theme landing page (v2)
    ├── params.json                    # GitHub Pages generator config
    ├── fonts/                         # Font Awesome web fonts
    │   ├── fontawesome-webfont.eot
    │   ├── fontawesome-webfont.svg
    │   ├── fontawesome-webfont.ttf
    │   └── fontawesome-webfont.woff
    ├── stylesheets/                   # Easel theme stylesheets (v2)
    │   ├── bootstrap.css
    │   ├── bootstrap-responsive.css
    │   ├── common.css
    │   ├── demo.css
    │   └── fontawesome.css
    └── initial/                       # Original GitHub Pages theme (v1)
        ├── index.html                 # Minimal portfolio page (orderedlist theme)
        ├── javascripts/
        │   └── scale.fix.js
        └── stylesheets/
            ├── styles.css
            └── pygment_trac.css
```

## Module Breakdown

### 1. Root (`/`)

- **README.md** — Repository documentation (this file).
- No active site is currently being served from this branch.

### 2. Archived Site v1 — `trash/initial/`

The original GitHub Pages site generated via the GitHub automatic page generator.

| Aspect | Detail |
|--------|--------|
| Theme | "orderedlist" minimal theme |
| Framework | Plain HTML/CSS, no JS framework |
| Content | Default GitHub Pages template text (no custom content) |
| Status | Archived — no custom content was added beyond the generated scaffold |

**Files:**
- `index.html` — Static page with header, body content, and footer linking to the GitHub repo.
- `stylesheets/styles.css` — Theme styles.
- `stylesheets/pygment_trac.css` — Syntax highlighting styles.
- `javascripts/scale.fix.js` — Viewport scaling fix for mobile.

### 3. Archived Site v2 — `trash/` (root-level files)

A second iteration using the Easel visual editor with a Bootstrap 2.x foundation.

| Aspect | Detail |
|--------|--------|
| Theme | Easel Bootstrap demo |
| Framework | Bootstrap 2.x, Font Awesome, Google Fonts |
| Content | Demo/template content — hero unit with "TylerSel.by" heading, sample forms, tables, thumbnails |
| Status | Archived — contains Easel demo content, not personalized |

**Files:**
- `index.html` — Full Bootstrap page with navbar, hero unit, alerts, buttons, responsive layouts, tables, forms, thumbnails (placeholder kittens), and export instructions.
- `params.json` — GitHub Pages config (`name: "TylerSel.by"`, `tagline: "Portfolio Test"`).
- `stylesheets/` — Bootstrap 2.x core, responsive, Font Awesome, and custom CSS.
- `fonts/` — Font Awesome web font files (eot, svg, ttf, woff).

### 4. GitHub Pages Config — `params.json`

| Field | Value |
|-------|-------|
| name | TylerSel.by |
| tagline | Portfolio Test |
| google | *(empty — no Google Analytics)* |

## Issues Found and Resolution

### Issue 1: No active site content
The repository has no live content — everything was moved to `trash/` in the "cleaned slate" commit. The GitHub Pages site (if enabled) would show a 404 or blank page.

**Status:** Documented. No action taken — this appears intentional ("cleaned slate").

### Issue 2: Outdated dependencies in archived code
The archived v2 site uses Bootstrap 2.x (circa 2013) and loads external resources (Google Fonts, placekitten.com images) that may no longer be available.

**Status:** Not applicable — files are archived and not served.

### Issue 3: `.DS_Store` files committed
macOS `.DS_Store` metadata files exist in the repo root and `trash/` directory.

**Status:** Cosmetic. These should ideally be added to `.gitignore` if the repo is actively developed.

### Issue 4: Missing `project.css`
`trash/index.html` references `stylesheets/project.css` which does not exist in the repository.

**Status:** Pre-existing issue from the Easel export. No impact since the site is archived.

## Branch Sync Status

All branches are fully synchronized:

```
master          → 8bfc4d5 (cleaned slate)
origin/gh-pages → 8bfc4d5 (cleaned slate)
```

No divergent commits, no unmerged changes, no orphaned branches.
