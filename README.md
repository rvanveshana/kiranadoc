# KiranaDoc — Zero-Dependency Native Static Documentation Generator

Generate versioned, SEO-ready developer documentation and KEP-002 KDoc API references from Markdown and `.krn` sources in ~0.1 seconds with a single native binary.

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Zero Runtime Deps](https://img.shields.io/badge/Runtime-Single%20Native%20Binary-10b981.svg)](docs/deployment-and-seo.md)

**KiranaDoc** compiles your `README.md`, `docs/**/*.md` guides, binary/SVG assets, and optional KiranaLang `##` KDoc source comments into a complete static documentation site—no Node.js, no Python virtualenvs, and no plugin matrices to maintain.

It works out of the box for **any repository** (Python, Rust, Go, TypeScript, C/C++, Zig, or standalone product docs) by setting `"sources": []`, and automatically extracts structured API reference pages whenever KiranaLang (`.krn`) sources are configured.

---

## Why KiranaDoc?

Most static documentation toolchains pull in hundreds of megabytes of dependencies just to convert Markdown into HTML. KiranaDoc ships as one self-contained executable built in KiranaLang.

| Capability | KiranaDoc | Docusaurus | VitePress | MkDocs Material |
| :--- | :---: | :---: | :---: | :---: |
| **Typical build time** | **~0.1 s** | 20 – 60 s | 8 – 25 s | 4 – 15 s |
| **CI runtime setup** | **1 native binary (0 deps)** | Node.js + npm packages | Node.js + Vite | Python + pip/venv |
| **Language-agnostic Markdown sites** | **Built-in** (`"sources": []`) | Yes | Yes | Yes |
| **Versioned tracks + live `versions.json`** | **Built-in** | Manual / complex | Manual | Requires `mike` |
| **Clean trailing-slash URLs & technical SEO** | **Built-in** | Configurable | Configurable | Configurable |
| **Instant `Ctrl+K` search & strict Mermaid v11** | **Built-in** | Plugins | Partial | Built-in / plugins |
| **KEP-002 `##` KDoc API extraction (`.krn`)** | **Built-in (EN, KN, KNU)** | No | No | No |

---

## Core Capabilities

- **GFM Markdown Engine**: Renders tables with strict separator-row parsing, GitHub callouts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) including inline text, fenced code blocks with copy buttons, responsive `<figure>` captions, Mermaid v11 diagrams (`securityLevel: 'strict'`), Unicode/Kannada heading anchors with automatic duplicate-ID deduplication, and `#fragment`-preserving `.md` cross-link rewriting.
- **Hardened Output by Default**: Escapes all dynamic DOM values safely (`textContent` / `createElement` in search and version dropdowns), blocks `javascript:`, `vbscript:`, and `data:` hyperlink schemes, validates hex accent colors before CSS emission, and serializes JSON-LD structured data cleanly via RFC 8259 encoding.
- **First-Class KEP-002 `##` KDoc Extraction**: Parses module summaries, classes, inheritance, methods, functions, multi-line signatures, nested generic types, `@decorator` lines, `@param`, `@returns`, `@raises`, `@since`, `@deprecated`, and `@example` blocks—across English (`def`/`class`), Kannada romanized (`kriya`/`roopa`), and Kannada Unicode (`ಕ್ರಿಯೆ`/`ರೂಪ`) keywords.
- **Deterministic Multi-Version Builds & Technical SEO**: Produces clean trailing-slash directories (`/latest/guides/<slug>/`), copies binary assets (`.png`, `.jpg`, `.webp`, `.woff2`, `.ico`, `.svg`) losslessly, merges archived minor tracks (`v0.1/`, `v0.2/`) into `versions.json`, marks old tracks `noindex, follow` with canonical pointers to `/latest/`, and emits subpath-aware `robots.txt`, `sitemap.xml`, `404.html`, `.nojekyll`, OpenGraph, Twitter Cards, and JSON-LD `TechArticle` metadata.

---

## Quick Start

### 1. Install or Build the Binary

Download `kiranadoc-linux-x86_64.tar.gz` or `kiranadoc-windows-x86_64.zip` from [GitHub Releases](https://github.com/rvanveshana/kiranadoc/releases), or build locally from source:

```bash
git clone https://github.com/rvanveshana/kiranadoc.git
cd kiranadoc
kirana test
kirana build
```

### 2. Add `kiranadoc.json`

Every project starts with a clean, neutral configuration (no hardcoded third-party branding). For a non-Kirana repository, set `"sources": []`:

```json
{
  "name": "Acme SDK",
  "version": "v1.0",
  "versionGranularity": "minor",
  "description": "Developer guides, integration tutorials, and reference docs for Acme SDK.",
  "author": "Acme Engineering",
  "repoUrl": "https://github.com/acme/sdk",
  "baseUrl": "https://acme.github.io/sdk",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": [],
  "outDir": "site",
  "accent": "#14b8a6"
}
```

For KiranaLang packages, set `"sources": ["src"]` or `["lib"]` to auto-generate API reference pages from `##` KDoc comments.

### 3. Build Your Site

```bash
# Show all supported CLI flags
kiranadoc --help

# Build both the normalized minor track (v1.0/) and latest/
kiranadoc --config kiranadoc.json --version v1.0.2 --out site

# Patch an archived release track without modifying latest/
kiranadoc --config kiranadoc.json --version v0.9.4 --no-latest --out site
```

---

## Documentation Guides

| Guide | What You Will Learn |
| :--- | :--- |
| [Getting Started](docs/getting-started.md) | Installation, directory layout, CLI reference, and local preview workflow |
| [Customization & Configuration](docs/customization.md) | Full `kiranadoc.json` schema, custom CSS/head/footer HTML, dark/light logos, and opt-in sponsors |
| [Deployment, Versioning & SEO](docs/deployment-and-seo.md) | GitHub Pages & Cloudflare Pages pipelines, `versions.json`, subpath `robots.txt`, `sitemap.xml`, and JSON-LD |
| [KEP-002 KDoc Standard](docs/kdoc-standard.md) | Documenting KiranaLang modules in EN, KN, and KNU with `@param`, `@returns`, `@raises`, `@since`, and `@example` |
| [Element Showcase & Style Guide](docs/showcase-and-elements.md) | Live visual reference for callouts, Mermaid diagrams, tables, code highlighting, and Unicode headings |

---

## Author, Sponsor & Contributing

- **Documentation & API Reference**: [https://rvanveshana.github.io/kiranadoc/](https://rvanveshana.github.io/kiranadoc/)
- **Author**: Ravikirana Byadarahalli
- **Founding Sponsor**: **[RV Anveshana](https://rvanveshana.com)** — Open-Source Systems, Tooling & AI Research ([Corporate Sponsorship](https://rvanveshana.com/contact/))
- **Community Support**: [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli)
- **License**: MIT · Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
