# Configuration Reference (`kiranadoc.json`)

Complete schema, defaults, path resolution rules, color validation, and sponsor showcase fields for `kiranadoc.json`.

KiranaDoc starts from neutral defaults (`default_doc_config()`) with zero hardcoded personal names, repository URLs, or sponsor widgets. Any field omitted from `kiranadoc.json` falls back to its default value.

## Top-Level Fields

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | `"Kirana Project"` | Site title rendered in the top bar, `<title>`, OpenGraph `og:site_name`, and JSON-LD `headline`. |
| `version` | `string` | `"v0.1"` | Active version tag or branch name (normalized via `versionGranularity`). Overridden by `--version`. |
| `versions` | `string[]` | `["latest", "v0.1"]` | Initial version list; merged dynamically at build time with existing `versions.json` and `vX.Y` directories in `outDir`. |
| `versionGranularity` | `"minor" \| "patch"` | `"minor"` | `"minor"` collapses `vX.Y.Z` to `vX.Y`; `"patch"` keeps exact version tags. Overridden by `--track`. |
| `description` | `string` | `"Developer Guides and API Reference."` | Site-wide fallback SEO description used when a page has no qualifying opening paragraph. |
| `author` | `string` | `""` | Optional author name emitted in `<meta name="author">`, page footer, and JSON-LD `author` (`Person`). |
| `sponsorName` | `string` | `""` | Optional sponsor or organization name shown in the footer and JSON-LD `publisher` (`Organization`). |
| `sponsorUrl` | `string` | `""` | Optional URL paired with `sponsorName` in the footer and JSON-LD `publisher.url` (also fallback for `sponsors.corporateUrl`). |
| `repoUrl` | `string` | `""` | Repository URL used for the GitHub header icon and the footer `CONTRIBUTING.md` link. |
| `baseUrl` | `string` | `""` | Public HTTPS origin plus optional subpath with **no trailing slash** (e.g. `"https://org.github.io/repo"`). Drives canonical links, `sitemap.xml`, OpenGraph `og:url`, and subpath-aware `robots.txt`. |
| `docsDir` | `string` | `"docs"` | Directory walked recursively for `.md` guides (resolved relative to `configDir`). |
| `assetsDir` | `string` | `"docs/assets"` | Directory copied byte-for-byte into `<track>/assets/` (resolved relative to `configDir`). |
| `sources` | `string[]` | `["lib", "src"]` | List of directories walked recursively for `.krn` KDoc modules (resolved relative to `configDir`). Set to `[]` for Markdown-only sites. |
| `outDir` | `string` | `"site"` | Output directory for generated tracks and root SEO files. Overridden by `--out`. |
| `accent` | `hex string` | `"#14b8a6"` | Primary theme accent CSS color (`#RGB`, `#RGBA`, `#RRGGBB`, or `#RRGGBBAA`). Invalid values log a warning and revert to `#14b8a6`. |
| `accentDark` | `hex string` | `"#0d9488"` | Secondary accent CSS color exposed as `--accent-dark`. Invalid values log a warning and revert to `#0d9488`. |
| `customCssPath` | `string` | `""` | Optional path to a CSS file appended once per build to the compiled site stylesheet (resolved relative to `configDir`). |
| `customHeadHtml` | `string` | `""` | Optional trusted HTML injected directly before `</head>` on every page. |
| `customFooterHtml` | `string` | `""` | Optional trusted HTML rendered inside `<div class="footer-custom">` in every page footer. |
| `updateLatest` | `bool` | `true` | When `true`, building a versioned tag also updates `<outDir>/latest/`. Set to `false` via `--no-latest`. |
| `nav` | `list` | `[]` | Reserved configuration key preserved during loading. Sidebar navigation is generated automatically from `docsDir` sections and `sources`. |
| `sponsors` | `object` | `{}` | Optional opt-in sponsor showcase configuration (see schema below). |

## Path Resolution, BOM & Escape Rules

- **`configDir` capture**: `load_doc_config()` stores the parent directory of `--config` in `cfg["configDir"]`. Relative paths in `docsDir`, `assetsDir`, `sources`, `customCssPath`, and the home page `README.md` resolve relative to `configDir`. Absolute POSIX (`/...`) and Windows (`C:\...`, `C:/...`, `\\...`) paths are preserved verbatim.
- **UTF-8 BOM tolerance**: Leading bytes before the first `{` (such as a UTF-8 BOM) are stripped automatically before JSON decoding.
- **JSON Unicode escape cleanup**: `name`, `description`, `author`, `sponsorName`, `customHeadHtml`, `customFooterHtml`, and sponsor strings normalize `\u0026`, `\u003c`, `\u003e`, `\u0027`, and `\"` via `clean_json_escapes()` prior to HTML escaping.
- **Missing or invalid config file**: If `--config` does not exist, `load_doc_config()` returns neutral defaults silently. If JSON decoding fails, it logs a warning and returns defaults.

## `sponsors` Object Schema

All sponsor UI is disabled unless `"sponsors": {"enabled": true}` is set.

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enabled` | `bool` | `false` | Master switch for the Home Sponsor Gallery, Right-Rail Spotlight, mobile strip, and footer sponsor link. |
| `title` | `string` | `"Supported by Our Sponsors"` | Heading displayed in the home Sponsor Gallery. |
| `showOnHome` | `bool` | `true` | Renders the tiered Obsidian Sponsor Gallery at the bottom of the Home page. |
| `showInRightRail` | `bool` | `true` | Renders the rotating Right-Rail Spotlight under `ON THIS PAGE` (and the compact mobile strip below `1120px`). |
| `rotateSeconds` | `int` | `6` | Rotation interval in seconds (minimum `1`) when 2+ `platinum`/`founding`/`gold` sponsors appear in the right rail. |
| `ctaLabel` | `string` | `"Become a Sponsor"` | Label for the primary sponsor CTA button on the home gallery. |
| `ctaUrl` | `string` | `""` | Primary sponsorship URL (sanitized via `sanitize_href()`). Also emitted in the footer and right-rail join link. |
| `corporateLabel` | `string` | `"Corporate Sponsorship"` | Label for the secondary corporate sponsorship button on the home gallery. |
| `corporateUrl` | `string` | `cfg["sponsorUrl"]` | Secondary corporate sponsorship URL (also used as target for the open `"Your Logo Here"` slot tile when set). |
| `items` | `object[]` | `[]` | Array of sponsor item objects (see below). |

### `sponsors.items[]` Entry Schema

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | `"Sponsor"` / `"Backer"` | Sponsor display name and image `alt` text; also used to generate a 2-letter monogram when no logo is provided. |
| `tier` | `string` | `"backer"` | Visual tier: `"platinum"` or `"founding"` (hero orbit cards + right rail), `"gold"` (grid tiles + right rail), or any other string such as `"silver"`, `"bronze"`, `"backer"` (scrolling marquee). |
| `url` | `string` | `"#"` | Destination link when clicked (sanitized via `sanitize_href()`). |
| `logo` | `string` | `""` | Primary logo URL or local asset path (shown in light mode when paired with `logoDark`). |
| `logoDark` | `string` | `""` | Optional dark-mode logo variant (shown when `body` does not have `.light`). |
| `showName` | `bool` | `true` | On `platinum`/`founding` hero tiles, toggles whether the brand name appears below the logo orb. |

## Complete Annotated Example

```json
{
  "name": "KiranaDoc",
  "version": "v0.1",
  "versions": ["latest", "v0.1"],
  "versionGranularity": "minor",
  "description": "Fast, zero-dependency static documentation and KEP-002 KDoc API generator compiled to a native binary.",
  "author": "Ravikirana Byadarahalli",
  "sponsorName": "RV Anveshana",
  "sponsorUrl": "https://rvanveshana.com",
  "repoUrl": "https://github.com/rvanveshana/kiranadoc",
  "baseUrl": "https://rvanveshana.github.io/kiranadoc",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": ["src"],
  "outDir": "site",
  "accent": "#14b8a6",
  "accentDark": "#0d9488",
  "customCssPath": "",
  "customHeadHtml": "",
  "customFooterHtml": "",
  "updateLatest": true,
  "sponsors": {
    "enabled": false
  }
}
```

## Related Guides

- Apply custom CSS tokens and sponsor logos in [Customizing Themes, CSS, Headers, Footers & Sponsors](../how-to/customize-theme-and-branding.md).
- See CLI flags that override config keys in the [CLI Reference](../reference/cli.md).
