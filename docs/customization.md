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

## Optional Sponsors Showcase (`sponsors`)

KiranaDoc ships with a built-in, **100% opt-in** tiered Sponsors Showcase so open-source maintainers can credit sponsors with logos, links, and taglines simply by editing `kiranadoc.json` (zero HTML/CSS code required). When `sponsors` is omitted or `"enabled": false`, nothing is rendered.

```json
{
  "sponsors": {
    "enabled": true,
    "title": "Powered by Our Sponsors",
    "subtitle": "Independent open-source engineering illuminated by our sponsors and community backers.",
    "showOnHome": true,
    "showInRightRail": true,
    "rotateSeconds": 6,
    "ctaLabel": "Support via Razorpay",
    "ctaUrl": "https://razorpay.me/@ravikiranabyadarahalli",
    "corporateLabel": "Sponsor via RV Anveshana",
    "corporateUrl": "https://rvanveshana.com/contact/",
    "items": [
      {
        "name": "RV Anveshana",
        "tier": "platinum",
        "url": "https://rvanveshana.com",
        "logo": "https://rvanveshana.com/assets/logos/logo1.svg",
        "logoDark": "",
        "showName": true,
        "tagline": "Founding Sponsor — Open-Source Systems & AI Research"
      },
      {
        "name": "Local Logo Partner",
        "tier": "gold",
        "url": "https://example.com",
        "logo": "assets/sponsors/partner.svg",
        "tagline": "Supports CI & cross-platform testing"
      },
      {
        "name": "Community Backer",
        "tier": "backer",
        "url": "https://github.com/example",
        "logo": ""
      }
    ]
  }
}
```

### Logo Resolution Rules (Remote URLs, Local Assets, or Monogram Fallback)
- **Remote URLs**: Any `logo` or `logoDark` starting with `https://`, `http://`, `data:`, or `/` is rendered verbatim.
- **Local Assets**: Any relative path (such as `assets/sponsors/rvanveshana.svg` stored under `docs/assets/sponsors/`) is automatically copied into every version track and resolved cleanly across root and nested pages.
- **Dark/Light Variants**: Provide both `logo` (light theme) and `logoDark` (dark theme) to swap automatically with the theme toggle.
- **Logo-less Fallback**: Leave `"logo": ""` to render a crisp styled monogram + wordmark card automatically.
- **Tiers**: `platinum` / `founding` (featured landing-page card + compact sidebar credit), `gold` (medium cards + sidebar credit), and `silver` / `bronze` / `backer` (compact pill badges).
