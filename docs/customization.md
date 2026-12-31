# Customization & Configuration Reference

Configure site metadata, theme accents, custom CSS, head and footer HTML, version granularity, and optional sponsor showcases in `kiranadoc.json`.

KiranaDoc ships with completely neutral defaults—no personal author names, sponsor logos, or external URLs are injected unless you explicitly configure them in `kiranadoc.json`.

---

## Complete `kiranadoc.json` Schema

```json
{
  "name": "My Project",
  "version": "v1.0",
  "versions": ["latest", "v1.0"],
  "versionGranularity": "minor",
  "description": "Concise site-wide description used as fallback SEO metadata.",
  "author": "Your Name or Team",
  "sponsorName": "",
  "sponsorUrl": "",
  "repoUrl": "https://github.com/your-org/your-repo",
  "baseUrl": "https://your-org.github.io/your-repo",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": ["src"],
  "outDir": "site",
  "accent": "#14b8a6",
  "accentDark": "#0d9488",
  "customCssPath": "docs/custom.css",
  "customHeadHtml": "",
  "customFooterHtml": "",
  "updateLatest": true,
  "sponsors": {}
}
```

### Configuration Fields

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | `"Kirana Project"` | Site title shown in header, `<title>`, OpenGraph, and JSON-LD |
| `version` | `string` | `"v0.1"` | Active version tag (normalized according to `versionGranularity`) |
| `versionGranularity` | `"minor" \| "patch"` | `"minor"` | Collapses `v1.2.3` -> `v1.2` (`"minor"`) or preserves exact tags (`"patch"`) |
| `description` | `string` | `"Developer Guides and API Reference."` | Fallback meta description when a page has no opening paragraph |
| `author` | `string` | `""` | Optional author name emitted in `<meta name="author">`, footer, and JSON-LD |
| `sponsorName` | `string` | `""` | Optional publisher/organization name for footer credit and JSON-LD `publisher` |
| `sponsorUrl` | `string` | `""` | Optional publisher/sponsor link paired with `sponsorName` |
| `repoUrl` | `string` | `""` | Repository URL for the GitHub header icon and footer contribution link |
| `baseUrl` | `string` | `""` | Public HTTPS origin + optional subpath (e.g. `https://org.github.io/repo`) |
| `docsDir` | `string` | `"docs"` | Directory scanned recursively for `.md` user guides |
| `assetsDir` | `string` | `"docs/assets"` | Directory copied byte-for-byte into `<track>/assets/` (images, fonts, SVGs) |
| `sources` | `string[]` | `["lib", "src"]` | Directories scanned recursively for `.krn` KDoc API modules (`[]` disables API section) |
| `outDir` | `string` | `"site"` | Output directory where root SEO files and version tracks are written |
| `accent` | `hex string` | `"#14b8a6"` | Primary accent color (`#RGB`, `#RGBA`, `#RRGGBB`, or `#RRGGBBAA`) |
| `accentDark` | `hex string` | `"#0d9488"` | Secondary/darker accent token exposed as `--accent-dark` |
| `customCssPath` | `string` | `""` | Optional path to a custom stylesheet appended to the compiled site CSS |
| `customHeadHtml` | `string` | `""` | Optional HTML snippet injected before `</head>` (analytics, web fonts, verification meta) |
| `customFooterHtml` | `string` | `""` | Optional HTML snippet rendered inside `<div class="footer-custom">` in every page footer |
| `updateLatest` | `bool` | `true` | When `true`, building a version tag also refreshes `latest/` |

> [!IMPORTANT] Color Validation & Security
> Both `accent` and `accentDark` are validated strictly against `#RGB` / `#RGBA` / `#RRGGBB` / `#RRGGBBAA` hex literals before CSS generation. Invalid values log a warning and fall back to `#14b8a6` / `#0d9488` to prevent CSS injection.

---

## Styling & Custom CSS

KiranaDoc compiles its base theme, sponsor styles, and your `customCssPath` file **once per build** and embeds the result cleanly across all pages. Override any CSS variable inside your `customCssPath`:

```css
/* docs/custom.css */
:root {
  --bg: #0b0f17;
  --surface: #121826;
  --accent: #38bdf8;
}

body.light {
  --bg: #ffffff;
  --surface: #f8fafc;
}
```

### Custom Footer HTML

Add legal notices, release links, or community badges across every page using `customFooterHtml`:

```json
{
  "customFooterHtml": "Released under the <a href=\"https://opensource.org/licenses/MIT\">MIT License</a>."
}
```

---

## Optional Sponsors Showcase (`sponsors`)

The tiered Sponsors Showcase is **100% opt-in**. When `sponsors` is omitted or `"enabled": false`, zero sponsor markup is rendered.

```json
{
  "sponsors": {
    "enabled": true,
    "title": "Supported by Our Sponsors",
    "showOnHome": true,
    "showInRightRail": true,
    "rotateSeconds": 8,
    "ctaLabel": "Become a Sponsor",
    "ctaUrl": "https://github.com/sponsors/your-org",
    "corporateLabel": "Enterprise Sponsorship",
    "corporateUrl": "https://example.com/sponsor",
    "items": [
      {
        "name": "Acme Labs",
        "tier": "platinum",
        "url": "https://acme.example.com",
        "logo": "assets/sponsors/acme-light.svg",
        "logoDark": "assets/sponsors/acme-dark.svg",
        "showName": true
      },
      {
        "name": "Cloud Co",
        "tier": "gold",
        "url": "https://cloud.example.com",
        "logo": "https://cdn.example.com/cloud.png"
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

### Sponsor Options & Logo Resolution

- **Remote & Local Logos**: URLs beginning with `https://`, `http://`, `/`, or safe `data:image/...` URIs are preserved as-is. Relative paths like `assets/sponsors/acme.svg` are resolved automatically against every page depth (`""` on Home, `"../../"` on nested guides and API pages) and copied losslessly from `assetsDir`.
- **Automatic Light/Dark Logo Swap**: Specify both `logo` (light theme) and `logoDark` (dark theme) to emit `.ko-logo-light` and `.ko-logo-dark` variants that swap automatically when readers toggle the site theme.
- **Monogram Fallback**: Leave `"logo": ""` to generate a clean two-letter monogram badge automatically.
- **Spotlight Rotation (`rotateSeconds`)**: Controls the rotation interval (in seconds, minimum `1`, default `6`) when two or more `platinum`/`founding`/`gold` sponsors appear in the right-rail spotlight.
- **Tiers**: `platinum` / `founding` (hero showcase + right-rail spotlight), `gold` (grid tiles + right-rail spotlight), and `silver` / `bronze` / `backer` (scrolling community backer strip).
