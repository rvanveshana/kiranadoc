# Build Your First Static Docs Site

Walk through installing the KiranaDoc binary, writing Markdown guides, configuring `kiranadoc.json`, and previewing your finished static site locally.

KiranaDoc compiles a repository's `README.md`, `docs/` directory, and static assets into a versioned HTML site with client-side `Ctrl+K` search and SEO metadata. It ships as a single native executable with no Node.js or Python dependencies, so it works identically for Go, Rust, Python, TypeScript, C, Zig, or standalone documentation repositories.

In this tutorial, you will build a working multi-page site for a fictional CLI tool called **Acme Metrics**, verify the generated output tree, and preview it in a browser.

## Prerequisites

- A terminal on Linux (`x86_64`) or Windows (`x86_64`).
- Either a prebuilt `kiranadoc` release binary or the KiranaLang toolchain (`kirana`) to compile from source.
- Any lightweight local HTTP server for previewing static files (for example `python3 -m http.server`).

## Step 1: Install the `kiranadoc` Binary

Download the release archive for your platform from [GitHub Releases](https://github.com/rvanveshana/kiranadoc/releases):

- **Linux (`x86_64`)**: `kiranadoc-linux-x86_64.tar.gz`
- **Windows (`x86_64`)**: `kiranadoc-windows-x86_64.zip`

Extract the executable onto your `PATH` and verify it responds to `--help`:

```bash
kiranadoc --help
```

Expected output:

```text
Usage: kiranadoc [--config kiranadoc.json] [--out site] [--version v0.1] [--track minor|patch] [--no-latest] [--help]
```

If you prefer building from source with KiranaLang:

```bash
git clone https://github.com/rvanveshana/kiranadoc.git
cd kiranadoc
kirana test
kirana build
```

The compiled executable is written to `dist/kiranadoc` (or `dist/kiranadoc.exe` on Windows).

## Step 2: Create a Sample Documentation Project

Create a fresh directory with a `README.md`, two Markdown guides inside Diataxis folders, and an assets directory:

```bash
mkdir -p acme-docs/docs/tutorials acme-docs/docs/reference acme-docs/docs/assets
cd acme-docs
```

Create `README.md` at the repository root. KiranaDoc renders this file as the landing page (`/latest/`):

```markdown
# Acme Metrics

Collect and inspect local service latency histograms with zero external agents.

## Where to Start

- Follow the [Quickstart Tutorial](docs/tutorials/01-quickstart.md) to record your first metric.
- Check every flag in the [CLI Reference](docs/reference/cli.md).
```

Create `docs/tutorials/01-quickstart.md`:

```markdown
# Quickstart Tutorial

Install Acme Metrics, record latency samples from a local HTTP endpoint, and inspect percentiles.

## Install

Download the binary and check the version:

```bash
acme-metrics --version
```

## Record Your First Sample

Run the collector against a local service:

```bash
acme-metrics probe http://localhost:8080/health --count 20
```

> [!TIP]
> Pass `--json` to export raw histogram buckets for downstream scripts. See the [CLI Reference](../reference/cli.md#flags).
```

Create `docs/reference/cli.md`:

```markdown
# CLI Reference

Complete list of commands, flags, and exit codes supported by Acme Metrics.

## Flags

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--count <n>` | `10` | Number of HTTP probes to send |
| `--json` | `false` | Emit machine-readable JSON output |
| `--version` | — | Print version and exit |
```

> [!NOTE]
> Start every Markdown page directly with `# Page Title` followed by a concise 120–155 character summary paragraph. Do not add YAML frontmatter (`---`) blocks. KiranaDoc extracts the `# H1` for the page `<title>` and sidebar label, and extracts the opening paragraph for `<meta name="description">`.

## Step 3: Add `kiranadoc.json`

Create `kiranadoc.json` at the root of `acme-docs/`. Setting `"sources": []` tells KiranaDoc that this repository has no KiranaLang `.krn` modules to scan for API docs:

```json
{
  "name": "Acme Metrics",
  "version": "v1.0",
  "versionGranularity": "minor",
  "description": "User guides and CLI reference for Acme Metrics.",
  "author": "Acme Engineering",
  "repoUrl": "https://github.com/acme/metrics",
  "baseUrl": "https://acme.github.io/metrics",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": [],
  "outDir": "site",
  "accent": "#0ea5e9",
  "accentDark": "#0284c7"
}
```

## Step 4: Build the Site

Run `kiranadoc` from inside `acme-docs/`:

```bash
kiranadoc --config kiranadoc.json --version v1.0.2 --out site
```

Expected output:

```text
KiranaDoc OK | guides=2 | api_modules=0 | search_items=3 | out=site/v1.0
```

Notice two things in that output:

1. Passing `--version v1.0.2` with `"versionGranularity": "minor"` normalized the versioned track to `site/v1.0/`.
2. Because `--no-latest` was not passed and `updateLatest` defaults to `true`, KiranaDoc also populated `site/latest/`.

Inspect the generated directory tree:

```text
site/
├── .nojekyll
├── 404.html
├── index.html
├── robots.txt
├── sitemap.xml
├── versions.json
├── latest/
│   ├── index.html
│   ├── search_index.json
│   ├── assets/
│   └── guides/
│       ├── reference-cli/index.html
│       └── tutorials-01-quickstart/index.html
└── v1.0/
    ├── index.html
    ├── search_index.json
    ├── assets/
    └── guides/
        ├── reference-cli/index.html
        └── tutorials-01-quickstart/index.html
```

## Step 5: Preview Locally

Because KiranaDoc generates clean trailing-slash routes and fetches `search_index.json` and `../versions.json` at runtime, serve `site/` over HTTP rather than opening HTML files with `file://`:

```bash
python3 -m http.server 8080 --directory site
```

Open `http://localhost:8080/latest/` in your browser and verify:

1. **Sectioned sidebar**: `Overview`, `Tutorials`, and `Reference` appear in Diataxis order.
2. **Breadcrumbs & cross-links**: Click **Quickstart Tutorial** and then click the **CLI Reference** link inside the tip callout; it lands directly on `#flags` at `/latest/guides/reference-cli/#flags`.
3. **Instant search**: Press `Ctrl+K` (or `Cmd+K` on macOS), type `CLI`, and select the matching result.
4. **Version switcher**: Switch the header dropdown from `latest` to `v1.0` and confirm the amber archived-version banner appears at the top of the page.
5. **Theme toggle**: Click the sun/moon button in the top-right corner to switch between dark and light themes.

## Next Steps

- Document a KiranaLang library with `##` KDoc comments in [Documenting a KiranaLang Library](../tutorials/02-documenting-kiranalang.md).
- Structure larger documentation suites in [Organizing Documentation with Diataxis](../how-to/organize-diataxis-docs.md).
- Automate deployments in [Deploying to GitHub Pages](../how-to/deploy-github-pages.md) or [Deploying to Cloudflare Pages](../how-to/deploy-cloudflare-pages.md).
