# Deployment, Multi-Version Docs & Technical SEO

Deploy fast (~0.1s), zero-Node KiranaDoc sites to GitHub Pages and Cloudflare Pages with clean trailing-slash URLs, subpath-aware `robots.txt`, and multi-version archival.

KiranaDoc produces a self-contained static directory tree engineered for modern search engines and static edge hosts—requiring zero build plugins or server-side rewrites.

```mermaid
flowchart LR
    Repo["Repo (README.md + docs/ + optional .krn)"] --> Bin["kiranadoc Binary (~0.1s)"]
    Prev["Existing gh-pages Tracks"] --> Bin
    Bin --> Root["site/ (index.html, 404.html, .nojekyll, versions.json)"]
    Bin --> SEO["robots.txt + sitemap.xml"]
    Bin --> Latest["site/latest/ (index, follow)"]
    Bin --> Arch["site/v0.1/, v0.2/ (noindex + canonical -> latest)"]
    Root --> Host["GitHub Pages / Cloudflare Pages"]
    SEO --> Host
    Latest --> Host
    Arch --> Host
```

---

## Deploying to GitHub Pages

KiranaDoc writes `site/.nojekyll` automatically so GitHub Pages serves directories directly without Jekyll interference, and preserves previously published release tracks (`v0.1/`, `v0.2/`) by restoring `origin/gh-pages` before building the active track.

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

      - name: Install KiranaDoc native binary
        run: |
          set -euo pipefail
          curl -fsSL "https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz" -o /tmp/kiranadoc.tar.gz
          tar -xzf /tmp/kiranadoc.tar.gz -C /tmp
          chmod +x /tmp/kiranadoc

      - name: Build Versioned Static Site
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

### Repository Settings

1. Go to **Settings -> Pages** and choose **Deploy from a branch**.
2. Select branch **`gh-pages`** and folder **`/ (root)`**, then save.
3. Set `"baseUrl": "https://<org>.github.io/<repo>"` (without a trailing slash) in `kiranadoc.json`.

---

## Deploying to Cloudflare Pages

Cloudflare Pages serves KiranaDoc's trailing-slash directories and `404.html` natively at the edge.

### Option 1: Direct Git Integration

In **Workers & Pages -> Create -> Pages -> Connect to Git**:

- **Framework preset**: `None`
- **Build command**:
  ```bash
  curl -fsSL https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz | tar -xz -C /tmp && /tmp/kiranadoc --config kiranadoc.json --version latest --out site
  ```
- **Build output directory**: `site`

### Option 2: GitHub Actions + Wrangler

```yaml
- name: Deploy to Cloudflare Pages
  uses: cloudflare/wrangler-action@v3
  with:
    apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
    command: pages deploy site --project-name=my-docs-site
```

---

## Output Tree & Trailing-Slash Clean URLs

Every page is written as `<route>/index.html` so both GitHub Pages and Cloudflare Pages return `200 OK` on the first request with zero `.html` extension redirects:

```text
site/
├── .nojekyll                           # Disables Jekyll processing on GitHub Pages
├── index.html                          # Canonical redirect -> latest/
├── 404.html                            # Branded recovery page linking to latest/
├── versions.json                       # Shared version manifest fetched by all tracks
├── robots.txt                          # Subpath-aware crawler rules + Sitemap URL
├── sitemap.xml                         # Canonical /latest/ URLs only
├── latest/
│   ├── index.html                      # Homepage (from README.md)
│   ├── search_index.json               # Instant Ctrl+K search index
│   ├── assets/                         # Binary-safe asset copies
│   ├── guides/<slug>/index.html        # Clean URL: /latest/guides/<slug>/
│   └── api/<module>/index.html         # Clean URL: /latest/api/<module>/
└── v0.1/                               # Archived track (noindex + canonical -> latest)
    └── ...
```

---

## Multi-Version Archival & `versions.json`

1. **Minor Track Normalization**: With `"versionGranularity": "minor"` (default), `v1.2.0`, `v1.2.1`, and `v1.2.2` all update `v1.2/` in place instead of creating redundant patch folders. Use `--track patch` when exact patch snapshots are required.
2. **Strict Version Directory Detection**: When scanning `outDir` to merge archived versions, KiranaDoc matches directories strictly against `^v[0-9]+\.[0-9]+`, ensuring unrelated folders (such as `videos/` or `vendor/`) are never added to `versions.json`.
3. **Live Version Switcher**: Every page fetches `../versions.json` at runtime and populates `<select class="ver">` safely via DOM APIs (`createElement` / `textContent`), so older frozen snapshots list newly released versions automatically.

| Track | `<meta name="robots">` | `<link rel="canonical">` | In `sitemap.xml`? | Outdated Banner |
| :--- | :--- | :--- | :---: | :---: |
| **`latest/`** | `index, follow` | `<baseUrl>/latest/<route>` | **Yes** | No |
| **`vX.Y/`** | `noindex, follow` | `<baseUrl>/latest/<route>` | **No** | Yes (links to `latest/`) |

---

## Technical SEO Details

### 1. Subpath-Aware `robots.txt`

KiranaDoc extracts the URL path prefix from `baseUrl` automatically:

- Root domain (`https://docs.example.com`):
  ```text
  User-agent: *
  Allow: /latest/
  Disallow: /v*/
  Sitemap: https://docs.example.com/sitemap.xml
  ```
- GitHub Pages subpath (`https://org.github.io/my-repo`):
  ```text
  User-agent: *
  Allow: /my-repo/latest/
  Disallow: /my-repo/v*/
  Sitemap: https://org.github.io/my-repo/sitemap.xml
  ```

### 2. Automatic Per-Page Meta Descriptions

`extract_summary()` reads the first plain-text paragraph (at least 20 characters, skipping headings, badges, code blocks, callouts, and tables) from each Markdown file, trims it cleanly to ~158 characters, and writes it into `<meta name="description">`, `og:description`, `twitter:description`, and JSON-LD `description`.

> [!TIP] Place a clear, 120–155 character summary sentence directly below your `# Title` heading in every guide so search engines display a crisp snippet automatically.

### 3. Validated JSON-LD `TechArticle` Structured Data

Every page embeds a schema.org `TechArticle` JSON-LD block encoded strictly via RFC 8259 JSON serialization (`</` escaped to `<\/`), including `headline`, `description`, `url`, and (when configured) `author` and `publisher`.

### 4. Zero-404 Inline SVG Favicon & Custom `404.html`

An inline SVG data-URI favicon is embedded in every page—including `index.html` and `404.html`—so browsers and Lighthouse audits never record missing `/favicon.ico` 404 responses.

---

## Pre-Launch Checklist

1. Set `"baseUrl"` in `kiranadoc.json` to your final HTTPS URL (no trailing slash).
2. Add a concise summary paragraph right after `# Title` in `README.md` and every `docs/*.md` guide.
3. Run `kiranadoc --config kiranadoc.json --out site` and confirm `site/robots.txt`, `site/sitemap.xml`, `site/versions.json`, and `site/.nojekyll` exist.
4. Submit `<baseUrl>/sitemap.xml` to Google Search Console and Bing Webmaster Tools.
