# KiranaDoc — Blazing-Fast (~0.1s), Zero-Node Universal Static Documentation Generator

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) · **[Documentation & API Reference](https://rvanveshana.github.io/kiranadoc/)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Runtime-Zero%20Node%20%7C%20Zero%20Python-10b981.svg)](docs/deployment-and-seo.md)
[![Build Speed](https://img.shields.io/badge/Build%20Speed-~0.1s%20Native%20Binary-0ea5e9.svg)](docs/deployment-and-seo.md)

**KiranaDoc** is a **universal, ultra-fast (~0.1s), zero-Node, zero-Python static documentation & Markdown site generator** compiled to a standalone native binary—built for **ANY language or project** (Python, Rust, Go, JavaScript/TypeScript, C/C++, Zig, DevOps runbooks, or product documentation), while also providing **first-class KEP-002 `##` KDoc API extraction** automatically whenever `.krn` sources are present.

Drop a single binary into CI or your laptop, point it at `README.md` + `docs/*.md`, and get a responsive, mobile-first, dark/light, multi-version, Google-SEO-ready documentation site in **~0.1 seconds**—with **zero `node_modules`, zero `pip`/venv setup, and zero plugin hell**.

---

## Why Choose KiranaDoc Over Node / Python Doc Generators?

| Feature | KiranaDoc | Docusaurus | VitePress | MkDocs Material | Sphinx |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Build time (typical docs site)** | **~0.1 s** | 20 – 60 s | 8 – 25 s | 4 – 15 s | 10 – 45 s |
| **Runtime & dependency install** | **Single native binary (0 deps)** | Node.js + ~1,000 npm pkgs | Node.js + Vite | Python + pip/venv | Python + docutils |
| **Works for ANY language / Markdown repo** | **Yes** | Yes | Yes | Yes | Yes |
| **Multi-version docs + live `versions.json` switcher** | **Built-in** | Manual / complex | Manual | Requires `mike` | External |
| **GitHub Pages & Cloudflare Pages trailing-slash URLs** | **Built-in** | Configurable | Configurable | Configurable | Theme-dependent |
| **Instant `Ctrl+K` Search, Mermaid v11, Callouts, Dark/Light** | **Built-in** | Plugins | Partial | Built-in / plugins | Extensions |
| **Full Technical SEO (`sitemap.xml`, `robots.txt`, JSON-LD, OG)** | **Built-in** | Partial | Partial | Partial | Manual |
| **First-class KEP-002 `##` KDoc API Reference (`.krn`)** | **Built-in** | No | No | No | No |

---

## Key Features

- **Universal Markdown Documentation for Any Project**: Turns `README.md`, `docs/**/*.md`, and `docs/assets/*` into a clean multi-page site with GFM tables, GitHub callouts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`), Mermaid v11 diagrams, responsive figures, right-hand scroll-spy Table of Contents, and syntax-highlighted code blocks with one-click **Copy** buttons.
- **Blazing-Fast Standalone Native Binary (~0.1s)**: Compiles to a single executable (`kiranadoc` / `kiranadoc.exe`) with zero Node.js, Python, or Ruby runtime required locally or in CI.
- **First-Class KEP-002 `##` KDoc Extraction (Optional)**: When `.krn` sources are present, KiranaDoc automatically parses module summaries, classes, inheritance, methods, functions, `@param`, `@returns`, `@raises`, `@deprecated`, `@since`, and `@example` blocks into Angular/Starlight-style API reference cards—with **0 bytes** of runtime overhead. For non-Kirana repos, set `"sources": []`.
- **Multi-Version Docs & SEO Hygiene Out of the Box**: Emits trailing-slash clean URLs (`/latest/guides/<slug>/`), preserves archived minor tracks (`v0.1/`, `v0.2/`) with `noindex, follow` + canonical pointers to `latest/`, dynamically hydrates the version switcher via `versions.json`, and writes `.nojekyll`, `404.html`, `robots.txt`, `sitemap.xml`, OpenGraph, Twitter Cards, and JSON-LD `TechArticle` structured data.
- **Instant Client-Side Search (`Ctrl+K`)**: Generates `search_index.json` across every guide, module, class, and function for sub-millisecond offline search with zero external search SaaS required.
- **Customizable via `kiranadoc.json`**: Customize accent colors, custom CSS (`customCssPath`), custom `<head>` HTML, author/sponsor branding, repository links, and version granularity (`"minor"` or `"patch"`).

---

## Quick Start (Any Project in 30 Seconds)

### 1. Download the Prebuilt Native Binary (Zero Dependencies)

Download `kiranadoc-linux-x86_64.tar.gz` or `kiranadoc-windows-x86_64.zip` from [GitHub Releases](https://github.com/rvanveshana/kiranadoc/releases), or build from source:

```bash
git clone https://github.com/rvanveshana/kiranadoc.git
cd kiranadoc
kirana build src/main.krn -o dist/kiranadoc
```

### 2. Add `kiranadoc.json` to Any Repository

**For any Python, Rust, Go, JavaScript, C/C++, DevOps, or Product Docs repo** (set `"sources": []`):

```json
{
  "name": "My Awesome Project",
  "version": "v1.0",
  "versionGranularity": "minor",
  "description": "Fast developer guides and reference documentation.",
  "author": "Your Name",
  "repoUrl": "https://github.com/your-org/your-repo",
  "baseUrl": "https://your-org.github.io/your-repo",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": [],
  "outDir": "site",
  "accent": "#14b8a6"
}
```

*(For **KiranaLang** projects, set `"sources": ["src"]` or `["lib"]` to auto-generate API pages from `##` KDoc comments.)*

### 3. Build in ~0.1 Seconds

```bash
# Build latest + versioned track
kiranadoc --config kiranadoc.json --version v1.0.0 --out site

# Build only an archived track without overwriting latest/
kiranadoc --config kiranadoc.json --version v0.9.2 --no-latest --out site
```

---

## Documentation Guides

| Guide | Description |
| :--- | :--- |
| [Getting Started](docs/getting-started.md) | Installation, directory layout, and CLI flags |
| [Deployment, Versioning & SEO](docs/deployment-and-seo.md) | GitHub Pages & Cloudflare Pages workflows, ~0.1s speed comparison, `versions.json`, `sitemap.xml`, `robots.txt`, JSON-LD |
| [Customization & Configuration](docs/customization.md) | Full `kiranadoc.json` schema, custom CSS, accents, and theming |
| [Element Showcase & Style Guide](docs/showcase-and-elements.md) | Live examples of callouts, Mermaid diagrams, syntax highlighting, tables, and figures |
| [KEP-002 KDoc Standard](docs/kdoc-standard.md) | Writing `##` KDoc docstrings for automatic KiranaLang API extraction |

---

## Documentation, Author & Sponsor

- **Documentation & API Reference**: [https://rvanveshana.github.io/kiranadoc/](https://rvanveshana.github.io/kiranadoc/)
- **Author**: Ravikirana Byadarahalli
- **Sponsored by**: **[RV Anveshana](https://rvanveshana.com)** ([https://rvanveshana.com](https://rvanveshana.com))
- **License**: MIT
---

## Sponsors & Support

**KiranaDoc** is free, open-source software maintained independently by **Ravikirana Byadarahalli**. Sponsors receive visible logo, name, and link credit across our documentation sites, repository READMEs, and releases.

| Tier | Sponsors | How to Sponsor |
| :--- | :--- | :--- |
| **Founding & Platinum** | **[RV Anveshana](https://rvanveshana.com)** — *Open-Source Systems & AI Research* | [Contact RV Anveshana](https://rvanveshana.com/contact/) *(corporate sponsorship, invoices & priority support)* |
| **Gold & Community Backers** | *Your name or company logo here!* | [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli) |

## Contributing

Contributions of every kind — bug fixes, new features, tests, benchmarks, documentation improvements, and examples — are warmly welcomed! See **[CONTRIBUTING.md](CONTRIBUTING.md)** to get started, or support the project for free by starring the repository and sharing your feedback.