# Getting Started with KiranaDoc

Install the standalone KiranaDoc binary, organize your Markdown guides and assets, and build a versioned static documentation site in under a second.

**KiranaDoc** turns a standard repository layout (`README.md`, `docs/**/*.md`, `docs/assets/*`, and optional `.krn` source files) into a clean, multi-version static HTML site with instant `Ctrl+K` search and production SEO metadata.

```mermaid
flowchart LR
    Guides["README.md + docs/**/*.md"] --> Builder["KiranaDoc Builder"]
    Assets["docs/assets/* (Binary + SVG)"] --> Builder
    Code["Optional .krn Sources (## KDoc)"] --> Parser["KEP-002 Parser"]
    Parser --> Builder
    Config["kiranadoc.json"] --> Builder
    Builder --> Latest["site/latest/ (index, follow)"]
    Builder --> Track["site/v0.1/ (noindex + canonical)"]
    Builder --> SEO["robots.txt, sitemap.xml, versions.json, 404.html"]
```

---

## Installation

### Option 1: Prebuilt Native Binary (Recommended)

Download the archive for your platform from [GitHub Releases](https://github.com/rvanveshana/kiranadoc/releases):

- **Linux (`x86_64`)**: `kiranadoc-linux-x86_64.tar.gz`
- **Windows (`x86_64`)**: `kiranadoc-windows-x86_64.zip`

Extract the binary anywhere on your `PATH` and verify it runs:

```bash
kiranadoc --help
```

### Option 2: Build from Source

Requires the KiranaLang toolchain (`kirana`):

```bash
git clone https://github.com/rvanveshana/kiranadoc.git
cd kiranadoc
kirana test
kirana build
```

The compiled executable is written to `dist/kiranadoc` (or `dist/kiranadoc.exe` on Windows).

---

## Recommended Repository Layout

```text
my-project/
├── README.md                    # Rendered as the landing page (/latest/)
├── kiranadoc.json               # Site title, baseUrl, theme accent, sources & options
├── docs/
│   ├── getting-started.md       # Rendered at /latest/guides/getting-started/
│   ├── architecture.md          # Rendered at /latest/guides/architecture/
│   └── assets/                  # Copied losslessly (binary-safe) to /latest/assets/
│       └── architecture.png
└── src/                         # Optional KiranaLang modules with ## KDoc comments
    └── core.krn                 # Rendered at /latest/api/core/
```

> [!NOTE] Relative paths in `kiranadoc.json` (`docsDir`, `assetsDir`, `sources`, `customCssPath`) and the homepage `README.md` are resolved relative to the directory containing your `kiranadoc.json` file, so invoking `kiranadoc --config path/to/kiranadoc.json` from another working directory works reliably.

---

## CLI Reference

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--config <path>` | `kiranadoc.json` | Path to the JSON configuration file |
| `--out <dir>` | `outDir` in config (`site`) | Output directory for the generated site |
| `--version <tag>` | `version` in config (`v0.1`) | Release version or branch name (`v1.2.3`, `main`, `latest`) |
| `--track <mode>` | `minor` | Version normalization mode: `minor` (`v1.2.3` -> `v1.2`) or `patch` (`v1.2.3`) |
| `--no-latest` | `false` | Build only the specified version track without overwriting `latest/` |
| `--help`, `-h` | — | Print usage summary and exit cleanly |

Unknown flags, missing option values, or invalid `--track` arguments are rejected immediately with a clear diagnostic and a non-zero exit code.

### Common Commands

```bash
# Build using kiranadoc.json in the current directory
kiranadoc

# Build a release tag (v0.4.2 normalizes to v0.4/ and updates latest/)
kiranadoc --config kiranadoc.json --version v0.4.2 --out site

# Archive an exact patch tag without touching latest/
kiranadoc --config kiranadoc.json --version v0.3.9 --track patch --no-latest --out site
```

---

## Local Preview

Because KiranaDoc generates trailing-slash clean URLs and loads `search_index.json` and `versions.json` via `fetch()`, preview your built site over any lightweight static HTTP server:

```bash
# Build into a local preview directory
kiranadoc --config kiranadoc.json --out site_preview

# Serve locally (pick any tool you already have installed)
python3 -m http.server 8080 --directory site_preview
```

Then open `http://localhost:8080/latest/` in your browser, press `Ctrl+K` to test instant search, and toggle light/dark mode from the header.

---

## Next Steps

- Configure accents, custom CSS, footer HTML, and optional sponsors in [Customization & Configuration](docs/customization.md).
- Set up automated GitHub Pages or Cloudflare Pages deployments in [Deployment, Versioning & SEO](docs/deployment-and-seo.md).
- Learn how to document KiranaLang modules in [KEP-002 KDoc Standard](docs/kdoc-standard.md).
