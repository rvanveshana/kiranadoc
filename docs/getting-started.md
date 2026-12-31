# Getting Started with KiranaDoc

**KiranaDoc** is the official static documentation and API site generator for **KiranaLang** projects. Written in pure KiranaLang and compiled to a standalone native binary, it transforms Markdown user guides, visual assets, Mermaid diagrams, and `##` KDoc source comments (KEP-002) into fast, mobile-first, SEO-optimized HTML sites.

```mermaid
flowchart LR
    Guides["docs/*.md + docs/assets/*"] --> Builder["KiranaDoc Site Builder"]
    Code["lib/*.krn / src/*.krn (## KDoc)"] --> Parser["KEP-002 KDoc Parser"]
    Parser --> Builder
    Config["kiranadoc.json"] --> Builder
    Builder --> Latest["site/latest/ (Google Indexed)"]
    Builder --> Track["site/v0.1/ (NoIndex + Canonical)"]
    Builder --> SEO["sitemap.xml, robots.txt, versions.json, 404.html"]
```

## Installation

### Download Prebuilt Binary
Grab `kiranadoc-linux-x86_64.tar.gz` or `kiranadoc-windows-x86_64.zip` from [GitHub Releases](https://github.com/rvanveshana/kiranadoc/releases).

### Build from Source
```bash
git clone https://github.com/rvanveshana/kiranadoc.git
cd kiranadoc
kirana test
kirana build src/main.krn -o dist/kiranadoc
```

## Project Layout

```text
my-kirana-lib/
├── README.md              # Rendered as the documentation homepage
├── kiranadoc.json         # Site metadata, theme accent, SEO baseUrl, versions
├── docs/
│   ├── getting-started.md # User guides (rendered at /latest/guides/getting-started/)
│   ├── architecture.md
│   └── assets/            # Screenshots, diagrams, and images (copied to /latest/assets/)
└── lib/                   # KiranaLang modules with ## KDoc comments
```

## CLI Usage

```bash
# Build using kiranadoc.json
kiranadoc --config kiranadoc.json

# Build a specific release track (v0.2.3 automatically normalizes to v0.2/)
kiranadoc --config kiranadoc.json --version v0.2.3 --out site

# Build only the archived track without touching latest/
kiranadoc --config kiranadoc.json --version v0.1.0 --no-latest --out site
```
