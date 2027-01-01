# KiranaDoc

Zero-dependency native static documentation generator for Markdown guides and KiranaLang KEP-002 `##` KDoc API references, compiling versioned SEO-ready sites in ~0.1 seconds.

[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/rvanveshana/kiranadoc/blob/main/LICENSE) [![Zero Runtime Deps](https://img.shields.io/badge/Runtime-Single%20Native%20Binary-10b981.svg)](docs/topics/architecture-and-pipeline.md)

**KiranaDoc** compiles `README.md`, `docs/**/*.md` guides, binary/SVG assets, and optional KiranaLang (`.krn`) source files into a self-contained static HTML site—with no Node.js, no Python virtualenvs, and no plugin matrices. Set `"sources": []` to document any repository (Go, Rust, Python, TypeScript, C, Zig, or product docs), or point `"sources"` at `.krn` directories to extract structured KDoc API pages automatically.

---

## First Steps

New to KiranaDoc? Start here to install the binary and build your first site in under two minutes:

```bash
# 1. Verify the installed binary (or build from source with `kirana build`)
kiranadoc --help

# 2. Build a versioned static site from kiranadoc.json
kiranadoc --config kiranadoc.json --version v0.1.0 --out site

# 3. Preview locally over HTTP (required for Ctrl+K search and versions.json)
python3 -m http.server 8080 --directory site
```

- **New site (any language)**: Follow [Build Your First Static Docs Site](docs/tutorials/01-first-site.md).
- **KiranaLang package**: Follow [Documenting a KiranaLang Library with KDoc](docs/tutorials/02-documenting-kiranalang.md).
- **Migrating existing docs**: See [Migrating from Docusaurus, VitePress, or MkDocs Material](docs/how-to/migrate-existing-docs.md).

---

## Tutorials

Hands-on, step-by-step walkthroughs that build a complete working site from scratch:

- [Build Your First Static Docs Site](docs/tutorials/01-first-site.md) — Install the binary, create `README.md`, guides, and `kiranadoc.json` with `"sources": []`, build version tracks, and preview locally.
- [Documenting a KiranaLang Library with KDoc](docs/tutorials/02-documenting-kiranalang.md) — Write KEP-002 `##` docstrings (EN and Kannada), validate with `kiranalint --kdoc --strict`, and inspect the generated API reference.

---

## How-to Guides

Task-focused recipes for organizing, branding, deploying, and migrating production documentation:

- [Organizing Documentation with Diataxis Sections](docs/how-to/organize-diataxis-docs.md) — Structure `tutorials/`, `how-to/`, `topics/`, and `reference/` folders with automatic sidebar grouping, breadcrumbs, and fragment-safe cross-links.
- [Customizing Themes, CSS, Headers, Footers & Sponsors](docs/how-to/customize-theme-and-branding.md) — Configure accent hex colors, `customCssPath` tokens, `customHeadHtml`, `customFooterHtml`, and opt-in sponsors with dark/light logo swapping.
- [Deploying Versioned Docs to GitHub Pages](docs/how-to/deploy-github-pages.md) — Complete GitHub Actions workflow preserving archived `vX.Y/` tracks on `gh-pages` alongside `latest/`.
- [Deploying to Cloudflare Pages](docs/how-to/deploy-cloudflare-pages.md) — Deploy via direct Git integration or GitHub Actions with Wrangler.
- [Migrating from Docusaurus, VitePress, or MkDocs Material](docs/how-to/migrate-existing-docs.md) — Strip frontmatter, convert callouts, move static assets, and simplify CI.

---

## Topic Guides

In-depth explanations of KiranaDoc's internals, versioning model, SEO behavior, and security guarantees:

- [Architecture & Build Pipeline](docs/topics/architecture-and-pipeline.md) — Module map across all 11 `src/*.krn` files, single-pass CSS compilation, deterministic sorting, lossless binary asset copy, and search index generation.
- [Versioning Lifecycle & Technical SEO](docs/topics/versioning-and-seo.md) — Minor vs patch tracks, `versions.json` merging, `noindex` + canonical rules on archived tracks, subpath-aware `robots.txt`, `sitemap.xml`, and JSON-LD `TechArticle`.
- [Security Model & Output Hardening](docs/topics/security-model.md) — HTML escaping, obfuscation-resistant URL scheme filtering, CSS hex validation, `</style`/`</script` breakout protection, DOM-safe client JS, and strict Mermaid v11.

---

## Reference

Exact specifications for every CLI option, JSON field, KDoc tag, and Markdown construct:

- [CLI Reference (`kiranadoc`)](docs/reference/cli.md) — Every flag (`--config`, `--out`, `--version`, `--track`, `--no-latest`, `--help`), precedence, validation diagnostics, and exit codes.
- [Configuration Reference (`kiranadoc.json`)](docs/reference/configuration.md) — Full schema, neutral defaults, `configDir` relative path resolution, and opt-in `sponsors` options.
- [KEP-002 KDoc Syntax Reference (`##`)](docs/reference/kdoc-syntax.md) — All tags (`@param`, `@returns`, `@raises`, `@since`, `@deprecated`, `@note`, `@warning`, `@see`, named `@example`), EN/KN/KNU keywords, multi-line signatures, and decorators.
- [Markdown Elements & Rendering Reference](docs/reference/markdown-elements.md) — GFM tables, all 5 GitHub callouts, Mermaid v11, syntax highlighting, figures, Unicode slugs, and `.md#fragment` link rewriting.

---

## API Reference

KiranaDoc documents its own KiranaLang source modules automatically on the hosted site under **API Reference** in the left sidebar (`builder`, `config`, `html_theme`, `kdoc_parser`, `main`, `markdown`, `markdown_inline`, `sponsors`, `syntax_js`, `theme_css`, and `utils`).

---

## Author, Sponsor & Contributing

- **Documentation & API Reference**: [https://rvanveshana.github.io/kiranadoc/](https://rvanveshana.github.io/kiranadoc/)
- **Author**: Ravikirana Byadarahalli
- **Founding Sponsor**: **[RV Anveshana](https://rvanveshana.com)** — Open-Source Systems, Tooling & AI Research ([Corporate Sponsorship](https://rvanveshana.com/contact/))
- **Community Support**: [Support via Razorpay (UPI / Card)](https://razorpay.me/@ravikiranabyadarahalli)
- **License**: MIT · Contributions are welcome — see [CONTRIBUTING.md](https://github.com/rvanveshana/kiranadoc/blob/main/CONTRIBUTING.md).
