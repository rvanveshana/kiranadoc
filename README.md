# KiranaDoc

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com) · **[Documentation & API Reference](https://rvanveshana.github.io/kiranadoc/)**

Configurable, extendable, and customizable HTML documentation generator for **KiranaLang** (inspired by Sphinx, Rustdoc, and MkDocs). Compiles to a standalone native binary (`kiranadoc.exe`).

## Features
- **One Standard (`##` KDoc — KEP-002)**: Parses module overviews, classes, inheritance, methods, functions, `@param`, `@returns`, `@raises`, `@deprecated`, `@since`, and `@example` blocks with **0 bytes** of runtime overhead.
- **Markdown Guides (`docs/*.md`)**: Renders headings, GFM tables, lists, blockquotes, inline code, links, and fenced code blocks with one-click **Copy** buttons.
- **Versioned Docs & GitHub Pages Ready**: Outputs `site/<version>/`, `site/latest/`, version switcher dropdown, `versions.json`, `search_index.json`, `sitemap.xml`, and `robots.txt`.
- **Fully Customizable**: Override accent colors, inject custom CSS (`customCssPath`), custom `<head>` / `<footer>` HTML, navigation links, and Dark/Light themes via `kiranadoc.json`.

## Quick Start
```bash
# Build standalone native binary
kirana build -o dist/kiranadoc.exe

# Generate versioned HTML docs for any Kirana project
./dist/kiranadoc.exe --config kiranadoc.json --version v0.1.0
```

---

## Documentation, Author & Sponsor

- **Documentation & API Reference**: [https://rvanveshana.github.io/kiranadoc/](https://rvanveshana.github.io/kiranadoc/)
- **Author**: Ravikirana Byadarahalli
- **Sponsored by**: **[RV Anveshana](https://rvanveshana.com)** ([https://rvanveshana.com](https://rvanveshana.com))
- **License**: MIT
