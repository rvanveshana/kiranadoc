# Deploying Versioned Docs to GitHub Pages

Automate multi-version KiranaDoc builds on GitHub Actions while preserving archived `vX.Y/` release snapshots on the `gh-pages` branch.

KiranaDoc generates `.nojekyll`, `index.html`, `404.html`, `versions.json`, subpath-aware `robots.txt`, and `sitemap.xml` out of the box. Because the native binary builds a typical site in ~0.1 seconds with zero Node.js or Python installation steps, your docs workflow finishes in a few seconds.

## Prerequisites

1. Set `"baseUrl"` in `kiranadoc.json` to your final GitHub Pages URL with **no trailing slash**:
   - Project site: `"https://<org>.github.io/<repo>"`
   - User/organization site or custom domain: `"https://docs.example.com"`
2. Confirm `kiranadoc --config kiranadoc.json --out site` runs cleanly locally.

## Step 1: Add `.github/workflows/docs.yml`

This workflow restores existing archived tracks from `origin/gh-pages` before building the current branch or tag, so older versions (`v0.1/`, `v0.2/`) remain live and listed in `versions.json`:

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

### Why the Workflow Cleans Only `site/${TRACK}` (and `site/latest`)

Removing `site/${TRACK}` before running `kiranadoc` guarantees deleted guides or renamed modules do not leave stale HTML files behind inside the active track, while leaving archived directories like `site/v0.1/` intact. KiranaDoc then scans `site/` for `^v[0-9]+\.[0-9]+` directories and merges them into `site/versions.json`.

## Step 2: Enable GitHub Pages in Repository Settings

1. Open your repository on GitHub and go to **Settings -> Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **`gh-pages`** and folder **`/ (root)`**, then click **Save**.
4. Push to `main` (or trigger the workflow via **Actions -> Build & Deploy Versioned Docs -> Run workflow**).

## Patching an Older Release Track Without Updating `latest/`

If you backport a documentation fix to an older release branch (for example `v0.9.4` when `latest/` is already on `v1.2`), pass `--no-latest` so `site/latest/` stays untouched:

```bash
rm -rf site/v0.9
/tmp/kiranadoc --config kiranadoc.json --version v0.9.4 --no-latest --out site
```

## Verifying the Published Site

After the workflow finishes, check these five URLs on your live site:

- `<baseUrl>/` — redirects to `<baseUrl>/latest/` with a canonical link tag.
- `<baseUrl>/latest/` — returns `200 OK` with `<meta name="robots" content="index, follow">`.
- `<baseUrl>/versions.json` — lists `"latest"` and every published `vX.Y` track.
- `<baseUrl>/robots.txt` — emits subpath-aware rules (for example `Allow: /my-repo/latest/` and `Disallow: /my-repo/v*/`).
- `<baseUrl>/sitemap.xml` — contains only `/latest/` URLs.

## Troubleshooting

- **Assets return 404 on a project subpath**: Confirm `baseUrl` has no trailing slash and that local images live under `assetsDir` (`docs/assets`) rather than an uncopied folder outside `docs/`.
- **Old versions vanished from the dropdown**: Verify the `Preserve existing gh-pages archived versions` step ran before `kiranadoc` and that `force_orphan: false` is set on `peaceiris/actions-gh-pages`.
- **Stale guide still appears after deletion**: Ensure your workflow deletes `site/${TRACK}` before rebuilding that track.

## Related Guides

- Learn how `versions.json`, canonical URLs, and subpath `robots.txt` work in [Versioning Lifecycle & Technical SEO](../topics/versioning-and-seo.md).
- Prefer Cloudflare's edge network? See [Deploying to Cloudflare Pages](../how-to/deploy-cloudflare-pages.md).
