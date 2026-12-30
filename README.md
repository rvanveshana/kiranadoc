# KiranaDoc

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
