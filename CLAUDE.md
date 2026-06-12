# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A curated collection of vector SVG logos for OTP (one-time password) issuers, used by the Raivo OTP iOS app. The build pipeline converts SVGs to PNGs and generates JSON manifests and an HTML gallery, deployed to GitHub Pages at `icons.raivo-otp.com`.

## Commands

Install dependencies (Python-based, no npm):
```bash
pip install -r requirements.txt
```

Validate all icons (runs on every PR via CI):
```bash
python scripts/validate.py
```

Full build — validate, generate PNGs, manifests, and HTML gallery into `dist/`:
```bash
python scripts/generate.py
```

## Architecture

**Icon storage**: `vectors/[domain-name]/[icon-name].svg`
- Each domain gets its own subfolder (e.g. `vectors/google.com/google.svg`)
- Apps without a domain use the `.app` TLD convention (e.g. `vectors/myapp.app/myapp.svg`)
- Multiple icons per domain are allowed (e.g. `amazon.svg`, `amazon-prime.svg`)

**Build pipeline** (`scripts/generate.py`):
1. Calls `validate.py` internally first
2. Renders each SVG to a 200×200px PNG via CairoSVG
3. Emits `dist/manifest.json` — icons grouped by domain
4. Emits `dist/search.json` — search index keyed by issuer name tokens
5. Emits `dist/index.html` — browsable gallery

**CI/CD** (`.github/workflows/`):
- `test.yml` — runs `validate.py` on every push/PR to `master`
- `deploy.yml` — runs `generate.py` on merge to `master`, publishes `dist/` to the `gh-pages` branch

## SVG Requirements

These are enforced by `validate.py` and will fail CI if violated:

- Must be pure vector — no embedded raster images (no base64 data URIs)
- File must start with `<svg` and end with `</svg>` (no DOCTYPE, no surrounding whitespace)
- Must use `viewBox` — no static `width`/`height` attributes
- Filenames and domain folder names must be **lowercase**, alphanumeric plus hyphens only
- Domain folder name must be a valid domain (validated with the `validators` library)
- No path traversal (`..`) or special characters in paths
- The validator also asserts the total icon count stays above 900 to catch accidental mass deletions

## Conventions

- One icon per pull request (enforced by convention, not tooling)
- Icons must be original brand logos, not sourced from generic icon packs
- Icons should be roughly square; text-only logos are discouraged
- Color is fine — Raivo applies its own light/dark mode effects at render time
- Version is tracked in `.semver` (currently `3.0.0`)
