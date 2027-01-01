# Deploying to Cloudflare Pages

Deploy KiranaDoc static sites to Cloudflare Pages via direct Git integration or GitHub Actions with Wrangler, using clean trailing-slash URLs and `404.html`.

Cloudflare Pages serves KiranaDoc's directory-based routes (`/latest/guides/<slug>/index.html`) and custom `404.html` directly from the edge with no framework adapter or build plugins required.

## Option 1: Direct Git Integration

If your site only needs the `latest/` track rebuilt on every commit (and automatic preview deployments on pull requests), connect your repository directly in the Cloudflare dashboard:

1. Open **Workers & Pages -> Create -> Pages -> Connect to Git** and select your repository.
2. Configure the build settings:
   - **Framework preset**: `None`
   - **Build command**:
     ```bash
     curl -fsSL https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz | tar -xz -C /tmp && /tmp/kiranadoc --config kiranadoc.json --version latest --out site
     ```
   - **Build output directory**: `site`
3. Set `"baseUrl"` in `kiranadoc.json` to your custom domain (for example `"https://docs.example.com"`) with no trailing slash.

When Cloudflare Pages builds a pull request, every preview URL gets a full working copy of `/latest/`, client-side `Ctrl+K` search, and asset paths because KiranaDoc resolves internal links and `search_index.json` via relative `depth_prefix` paths.

## Option 2: GitHub Actions with Wrangler

Use GitHub Actions with `cloudflare/wrangler-action@v3` when you want tighter control over release tags, version tracks, or pre-deployment checks (such as `kiranalint --kdoc --strict`):

```yaml
name: Deploy Docs to Cloudflare Pages

on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install KiranaDoc native binary
        run: |
          set -euo pipefail
          curl -fsSL "https://github.com/rvanveshana/kiranadoc/releases/latest/download/kiranadoc-linux-x86_64.tar.gz" -o /tmp/kiranadoc.tar.gz
          tar -xzf /tmp/kiranadoc.tar.gz -C /tmp
          chmod +x /tmp/kiranadoc

      - name: Build static site
        run: |
          set -euo pipefail
          /tmp/kiranadoc --config kiranadoc.json --version "${GITHUB_REF_NAME}" --out site

      - name: Deploy to Cloudflare Pages
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: pages deploy site --project-name=my-docs-site
```

Create two repository secrets under **Settings -> Secrets and variables -> Actions**:

- `CLOUDFLARE_API_TOKEN`: API token with **Account -> Cloudflare Pages -> Edit** permission.
- `CLOUDFLARE_ACCOUNT_ID`: Your Cloudflare Account ID from the dashboard sidebar.

## Root Domain vs Subpath `robots.txt`

On a root custom domain such as `https://docs.example.com`, KiranaDoc's `extract_url_path_prefix()` returns `""`, producing:

```text
User-agent: *
Allow: /latest/
Disallow: /v*/
Sitemap: https://docs.example.com/sitemap.xml
```

If you proxy Cloudflare Pages behind a subpath (for example `https://example.com/docs`), set `"baseUrl": "https://example.com/docs"` in `kiranadoc.json` so `robots.txt` emits `Allow: /docs/latest/` and `Disallow: /docs/v*/`.

## Verifying Edge Behavior

After deployment completes, verify:

1. Visiting `https://docs.example.com/` redirects cleanly to `/latest/`.
2. Visiting a missing path such as `https://docs.example.com/does-not-exist/` serves KiranaDoc's `404.html` with a link back to `/latest/`.
3. Visiting `https://docs.example.com/sitemap.xml` lists canonical `/latest/` URLs matching your custom domain.

## Related Guides

- See [Deploying Versioned Docs to GitHub Pages](../how-to/deploy-github-pages.md) if you host on GitHub Pages with archived `gh-pages` tracks.
- Understand canonical URLs and `sitemap.xml` rules in [Versioning Lifecycle & Technical SEO](../topics/versioning-and-seo.md).
