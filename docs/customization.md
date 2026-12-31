# Customization, Versioning & SEO Standards

KiranaDoc is designed to meet modern **Google Search**, **GitHub Pages**, and **Cloudflare Pages** routing and technical SEO standards out of the box.

## `kiranadoc.json` Reference

```json
{
  "name": "KiranaIMG",
  "version": "v0.1",
  "versions": ["latest", "v0.1"],
  "versionGranularity": "minor",
  "description": "Native RAW/EXIF parser, perceptual hashing & 16-bit color engine for KiranaLang.",
  "author": "Ravikirana Byadarahalli",
  "sponsorName": "RV Anveshana",
  "sponsorUrl": "https://rvanveshana.com",
  "repoUrl": "https://github.com/rvanveshana/kiranaimg",
  "baseUrl": "https://rvanveshana.github.io/kiranaimg",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": ["lib"],
  "outDir": "site",
  "accent": "#f59e0b",
  "customCssPath": ""
}
```

## Trailing-Slash Clean URLs (GitHub Pages & Cloudflare Pages)

Every page is generated as a directory with `index.html`:
- Home: `/latest/` (`latest/index.html`)
- User Guides: `/latest/guides/<slug>/` (`latest/guides/<slug>/index.html`)
- API Modules: `/latest/api/<module>/` (`latest/api/<module>/index.html`)

This eliminates `.html` extensions and prevents 301 trailing-slash redirect loops across both GitHub Pages and Cloudflare Pages.

## Multi-Version Preservation & SEO Hygiene

| Track | Folder | Search Indexing | Canonical Target | Banner |
| :--- | :--- | :---: | :--- | :---: |
| **Latest** | `/latest/` | `index, follow` | Self (`/latest/<route>`) | None |
| **Archived Minor** | `/v0.1/`, `/v0.2/` | `noindex, follow` | `/latest/<route>` | Outdated version banner |

- **No patch-version bloat**: By default (`"versionGranularity": "minor"`), `v0.1.2` updates `v0.1/` in place rather than generating redundant folders.
- **Dynamic Version Switcher**: Every page fetches `../versions.json` at runtime, so even frozen archived snapshots list newly released versions automatically.
- **Rich SEO Metadata**: Emits `<link rel="canonical">`, `robots.txt` (`Allow: /latest/`, `Disallow: /v*/`), `sitemap.xml`, OpenGraph (`og:*`), Twitter Cards, `404.html`, and JSON-LD `TechArticle` structured data.
- **Rich Rendering**: Built-in Kirana-first syntax highlighting, Mermaid v11 diagrams, GitHub callouts (`[!NOTE]`, `[!TIP]`, `[!WARNING]`), responsive figures, SVG header icons, and zero horizontal scroll on mobile screens.
