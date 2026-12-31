# Deployment, Multi-Version Docs & Technical SEO Guide

Deploy blazing-fast (~0.1s) zero-Node KiranaDoc static documentation sites for any language or project on GitHub Pages and Cloudflare Pages with clean URLs, `versions.json` preservation, and full Google SEO.

**KiranaDoc** is a **universal static documentation & Markdown site generator** compiled to a standalone native binary—usable by **any project in any language** (Python, Rust, Go, JavaScript/TypeScript, C/C++, Zig, DevOps runbooks, or product documentation), with optional first-class KEP-002 `##` KDoc extraction when `.krn` sources are present.

```mermaid
flowchart LR
    Repo["Any Project Repo (README.md + docs/*.md + assets)"] --> Bin["kiranadoc Native Binary (~0.1s, Zero Node/Python)"]
    Krn["Optional .krn Sources (## KDoc)"] -.-> Bin
    Prev["Existing gh-pages / Archived Tracks"] --> Bin
    Bin --> Root["site/ (index.html, 404.html, .nojekyll, versions.json)"]
    Bin --> SEO["robots.txt + sitemap.xml (Canonical /latest/)"]
    Bin --> Latest["site/latest/ (index, follow)"]
    Bin --> Arch["site/v0.1/, v0.2/ (noindex, follow + Canonical -> latest)"]
    Root --> Host["GitHub Pages / Cloudflare Pages"]
    SEO --> Host
    Latest --> Host
    Arch --> Host
```

---

## Why KiranaDoc for Any Project? (~0.1s vs 10–60s Generators)

Most documentation tools pull in hundreds of megabytes of Node.js (`node_modules`), Python virtual environments, or Ruby gems just to turn Markdown into HTML. KiranaDoc ships as a **single native executable** with zero runtime dependencies.

| Metric | KiranaDoc (Native Binary) | Docusaurus (Node/React) | VitePress (Node/Vite) | MkDocs Material (Python) | Sphinx (Python) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Typical build time** | **~0.1 s** | 20 – 60 s | 8 – 25 s | 4 – 15 s | 10 – 45 s |
| **CI cold install time** | **~1 s** (1 tarball) | 30 – 90 s (`npm ci`) | 20 – 60 s (`npm ci`) | 15 – 40 s (`pip install`) | 15 – 45 s (`pip install`) |
| **Runtime dependencies** | **None (0 Node, 0 Python)** | Node.js + ~1,000 npm pkgs | Node.js + Vite stack | Python + pip/venv | Python + docutils |
| **Works for any language / Markdown repo** | **Yes** (`"sources": []`) | Yes | Yes | Yes | Yes |
| **Built-in multi-version tracks (`versions.json`)** | **Built-in** | Complex plugin/copies | Manual | Requires `mike` | External / RTD |
| **Trailing-slash clean URLs + SEO out of the box** | **Built-in** | Configurable | Configurable | Configurable | Theme-dependent |
| **Client-side instant search (`Ctrl+K`) & Mermaid** | **Built-in** | Plugins required | Partial / plugins | Built-in / extensions | Extensions required |
| **Native `##` KDoc API extraction (`.krn`)** | **Built-in (automatic)** | No | No | No | No |

### Using KiranaDoc on Non-Kirana Repositories (Python, Rust, Go, JS, Docs)

KiranaDoc automatically scans `sources` only for `.krn` files. If your repository is written in Python, Rust, Go, TypeScript, C++, or is a pure documentation portal, simply set `"sources": []` in `kiranadoc.json`:

```json
{
  "name": "Acme Payments SDK",
  "version": "v1.2",
  "versionGranularity": "minor",
  "description": "Fast developer guides and integration manuals for the Acme Payments API.",
  "author": "Acme Engineering",
  "sponsorName": "Acme Corp",
  "sponsorUrl": "https://acme.example.com",
  "repoUrl": "https://github.com/acme/payments-sdk",
  "baseUrl": "https://docs.acme.example.com",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": [],
  "outDir": "site",
  "accent": "#14b8a6"
}
```

When `"sources": []` (or no `.krn` files exist), KiranaDoc skips the API Reference sidebar section cleanly and renders your `README.md`, every `docs/**/*.md` guide, images in `docs/assets/`, Mermaid diagrams, syntax-highlighted code blocks (Python, JS/TS, Rust, Go, Zig, C, SQL, JSON, Bash, Kirana), instant search (`search_index.json`), and full SEO metadata.

---

## Deploying to GitHub Pages (Multi-Version Preserving Workflow)

KiranaDoc is engineered for zero-friction **GitHub Pages** publishing:

- Automatically writes `site/.nojekyll` so GitHub Pages skips Jekyll processing completely.
- Generates directory-based trailing-slash routes (`/latest/guides/<slug>/index.html`) that match GitHub Pages routing natively.
- Preserves previously published minor version directories (`v0.1/`, `v0.2/`, etc.) by restoring `origin/gh-pages` before running `kiranadoc`.

### Complete `.github/workflows/docs.yml`

```yaml
name: Build & Deploy Versioned Docs (GitHub Pages)

on:
  push:
    branches: [main]
    tags: ['v*']
  workflow_dispatch:
    inputs:
      version:
        description: 'Optional version track override (e.g. v1.2 or latest)'
        required: false
        default: ''

permissions:
  contents: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Preserve existing gh-pages archived versions
        run: |
          mkdir -p site
          if git ls-remote --exit-code --heads origin gh-pages >/dev/null 2>&1; then
            git fetch --depth 1 origin gh-pages
            git archive origin/gh-pages | tar -x -C site
          fi

      - name: Install KiranaDoc native binary (~1 second)
        run: |
          set -euo pipefail
          curl -fsSL "https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz" -o /tmp/kiranadoc.tar.gz
          tar -xzf /tmp/kiranadoc.tar.gz -C /tmp
          chmod +x /tmp/kiranadoc

      - name: Build Versioned Static Site (Clean target track; preserve archived tracks)
        env:
          INPUT_VER: ${{ inputs.version }}
        run: |
          set -euo pipefail
          RAW="${INPUT_VER:-${GITHUB_REF_NAME}}"
          if [ "$RAW" = "main" ] || [ "$RAW" = "master" ] || [ -z "$RAW" ]; then
            TRACK="latest"
          else
            TRACK=$(echo "$RAW" | sed -E 's/^(v[0-9]+\.[0-9]+)\..*$/\1/')
          fi
          rm -rf "site/${TRACK}"
          if [ "$TRACK" != "latest" ]; then
            rm -rf site/latest
          fi
          /tmp/kiranadoc --config kiranadoc.json --version "$TRACK" --out site

      - name: Publish to gh-pages branch
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./site
          publish_branch: gh-pages
          force_orphan: false
```

### One-Time GitHub Repository Setup

1. Open **Settings -> Pages** in your GitHub repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **`gh-pages`** and folder **`/ (root)`**, then click **Save**.
4. Set `"baseUrl": "https://<org>.github.io/<repo>"` (or your custom domain) in `kiranadoc.json` so `sitemap.xml`, `robots.txt`, canonical links, and OpenGraph URLs resolve to exact absolute HTTPS URLs.

---

## Deploying to Cloudflare Pages

**Cloudflare Pages** serves static directory trees with global edge caching, automatic HTTPS, custom domains, and zero cold-start latency—pairing seamlessly with KiranaDoc's ~0.1s build.

### Option 1: Direct Cloudflare Pages Git Build (Zero Node.js Needed)

In the Cloudflare Dashboard (**Workers & Pages -> Create -> Pages -> Connect to Git**):

- **Framework preset**: `None`
- **Build command**:

```bash
curl -fsSL https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz | tar -xz -C /tmp && /tmp/kiranadoc --config kiranadoc.json --version latest --out site
```

- **Build output directory**: `site`

### Option 2: Deploying via Wrangler CLI or GitHub Actions

If you want multi-version preservation on Cloudflare Pages (identical to the `gh-pages` pattern above), run KiranaDoc in GitHub Actions and publish `./site` with `cloudflare/wrangler-action@v3`:

```yaml
- name: Deploy to Cloudflare Pages
  uses: cloudflare/wrangler-action@v3
  with:
    apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
    command: pages deploy site --project-name=my-docs-site
```

> [!TIP]
> Cloudflare Pages automatically serves `site/404.html` for missing routes and serves `index.html` cleanly at every trailing-slash directory URL (`/latest/guides/getting-started/`) without issuing 301 `.html`-stripping redirect hops.

---

## Trailing-Slash Clean URL Architecture

KiranaDoc emits every page as its own directory containing `index.html` (implemented in `builder.krn`):

```text
site/
├── .nojekyll                           # Disables GitHub Pages Jekyll interference
├── index.html                          # 0s meta-refresh + canonical redirect -> latest/
├── 404.html                            # Branded 404 page linking back to latest/
├── versions.json                       # Shared live version manifest
├── robots.txt                          # Allow /latest/, Disallow /v*/, Sitemap URL
├── sitemap.xml                         # Canonical /latest/ URLs only
├── latest/
│   ├── index.html                      # Homepage (from README.md)
│   ├── search_index.json               # Instant Ctrl+K client search index
│   ├── assets/                         # Copied from docs/assets/
│   ├── guides/
│   │   ├── getting-started/index.html  # Clean URL: /latest/guides/getting-started/
│   │   └── deployment-and-seo/index.html
│   └── api/                            # Present only when .krn sources exist
│       └── my-module/index.html        # Clean URL: /latest/api/my-module/
└── v0.1/                               # Archived minor track (noindex + canonical -> latest)
    ├── index.html
    ├── search_index.json
    └── guides/...
```

### Why Directory Trailing-Slash Routes Matter for SEO

- **Zero `.html` URL clutter**: Readers and search engines see `/latest/guides/deployment-and-seo/` instead of `/latest/guides/deployment-and-seo.html`.
- **Zero 301 redirect chains**: Both GitHub Pages and Cloudflare Pages redirect `/dir` -> `/dir/` natively. Because every sidebar link, pager link, internal `.md` cross-link, canonical link, and `sitemap.xml` entry already ends with `/`, crawlers hit `200 OK` on the very first request.
- **Relative asset and search stability**: Depth prefixes (`""` for homepage, `"../../"` for `guides/<slug>/` and `api/<mod>/`) keep local `file://` previews, subpath GitHub Pages URLs (`/repo/latest/`), and root custom domains working identically.

---

## Multi-Version Preservation (`versions.json`) & Track Normalization

KiranaDoc's version manager (`normalize_version_track` in `config.krn` and `_merge_versions` in `builder.krn`) solves two painful real-world documentation problems: **patch-version directory bloat** and **stale archived version dropdowns**.

### 1. Minor vs. Patch Granularity (`versionGranularity`)

- **`"minor"` (default)**: Semantic tags like `v0.6.0`, `v0.6.1`, and `v0.6.2` normalize to the single track **`v0.6/`**. Patch fixes refresh `v0.6/` in place instead of spawning dozens of duplicate folders.
- **`"patch"`**: Preserves the exact version string (e.g., `v0.6.2/`) when strict per-patch archival is required. Override via CLI `--track patch`.
- **`main` / `master` / `latest` / `""`**: Always normalize to `latest`.

### 2. Rebuilding an Old Track Without Touching `latest/`

Pass `--no-latest` to patch an older release branch while leaving `site/latest/` untouched:

```bash
kiranadoc --config kiranadoc.json --version v0.1.4 --no-latest --out site
```

### 3. Automatic `versions.json` Merging & Live Version Switcher

On every build, `_merge_versions()` combines:
1. The active track (`latest` and/or `vX.Y`).
2. Existing entries already recorded in `site/versions.json`.
3. Any existing `v*` directories present on disk under `outDir`.

It writes the unified manifest to `site/versions.json`:

```json
{
  "latest": "latest",
  "current": "v0.2",
  "versions": ["latest", "v0.2", "v0.1"]
}
```

At runtime, every generated HTML page executes `fetch(DP + '../versions.json')` to hydrate the `<select class="ver">` dropdown dynamically. Even a frozen `v0.1/` page built months ago automatically displays `v0.2` and `v0.3` in its version switcher without ever needing to be rebuilt!

### 4. Version Indexing Policy (`latest/` vs. `vX.Y/`)

| Track | `<meta name="robots">` | `<link rel="canonical">` | Listed in `sitemap.xml`? | Archived Banner |
| :--- | :--- | :--- | :---: | :---: |
| **`latest/`** | `index, follow` | Self (`<baseUrl>/latest/<route>`) | **Yes** | None |
| **`vX.Y/`** (archived) | `noindex, follow` | `<baseUrl>/latest/<route>` | **No** | Amber banner linking to `latest/<route>` |

> [!IMPORTANT]
> Marking archived versions `noindex, follow` with `<link rel="canonical">` pointing to `/latest/` prevents duplicate-content penalties in Google Search and ensures developers landing from search engines always reach the current API—while still keeping old docs browseable via the version switcher.

---

## Complete Technical SEO Reference

Every HTML page rendered by `html_theme.krn` and root SEO file written by `builder.krn` ships with production SEO tags automatically—no external SEO plugins required.

### 1. `robots.txt`

Generated automatically at `site/robots.txt`:

```text
User-agent: *
Allow: /latest/
Disallow: /v*/
Sitemap: https://rvanveshana.github.io/kiranadoc/sitemap.xml
```

*(The `Sitemap:` line is emitted automatically whenever `baseUrl` is configured in `kiranadoc.json`.)*

### 2. `sitemap.xml`

Generated at `site/sitemap.xml` containing **only canonical `/latest/` URLs**:
- Homepage (`/latest/`): `<priority>1.0</priority>`
- Every Markdown guide (`/latest/guides/<slug>/`) and API module (`/latest/api/<mod>/`): `<priority>0.8</priority>`

### 3. Automatic Per-Page Meta Descriptions (`extract_summary`)

KiranaDoc parses the first substantive plain-text paragraph (minimum 20 characters, skipping headings, code fences, badges, callouts, and tables) of each Markdown document, strips formatting, truncates cleanly to ~158 characters, and injects it into:
- `<meta name="description" content="...">`
- `<meta property="og:description" content="...">`
- `<meta name="twitter:description" content="...">`
- JSON-LD `description`

> [!TIP]
> For maximum search click-through rates, place a concise 1–2 sentence summary right under your `# Page Title` heading—before any badges, diagrams, or callouts—so `extract_summary()` captures it verbatim as the Google snippet.

### 4. OpenGraph & Twitter Cards

Every page emits full social preview metadata automatically:

```html
<meta property="og:type" content="website">
<meta property="og:site_name" content="KiranaDoc">
<meta property="og:title" content="Deployment And SEO — KiranaDoc">
<meta property="og:description" content="Deploy blazing-fast (~0.1s) zero-Node KiranaDoc static documentation sites...">
<meta property="og:url" content="https://rvanveshana.github.io/kiranadoc/latest/guides/deployment-and-seo/">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Deployment And SEO — KiranaDoc">
<meta name="twitter:description" content="Deploy blazing-fast (~0.1s) zero-Node KiranaDoc static documentation sites...">
```

### 5. Structured Data (JSON-LD `TechArticle`)

Every page embeds a valid `schema.org/TechArticle` JSON-LD script block linking headline, description, canonical URL, `author` (`Person`), and `publisher` (`Organization` from `sponsorName` / `sponsorUrl`):

```json
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Deployment And SEO - KiranaDoc",
  "description": "Deploy blazing-fast (~0.1s) zero-Node KiranaDoc static documentation sites...",
  "url": "https://rvanveshana.github.io/kiranadoc/latest/guides/deployment-and-seo/",
  "author": { "@type": "Person", "name": "Ravikirana Byadarahalli" },
  "publisher": { "@type": "Organization", "name": "RV Anveshana", "url": "https://rvanveshana.com" }
}
```

### 6. Zero-404 Inline SVG Favicon & Custom `404.html`

- `favicon_link_tag()` embeds an inline SVG data-URI favicon directly in `<head>` (including on `index.html` and `404.html`), eliminating `/favicon.ico` 404 warnings in browser consoles and Lighthouse audits.
- `404.html` provides a styled dark-theme recovery page with a direct link back to `<baseUrl>/latest/`.

---

## Pre-Launch SEO Checklist

1. Set `"baseUrl"` in `kiranadoc.json` to your final HTTPS deployment URL (without a trailing slash, e.g., `"https://docs.example.com"` or `"https://org.github.io/repo"`).
2. Write a crisp 120–155 character opening paragraph under `# Title` in `README.md` and every `docs/*.md` guide.
3. Verify `site/robots.txt`, `site/sitemap.xml`, `site/versions.json`, and `site/.nojekyll` exist after running `kiranadoc`.
4. Submit `<baseUrl>/sitemap.xml` in **Google Search Console** and **Bing Webmaster Tools** after your first production deployment.
