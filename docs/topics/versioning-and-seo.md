# Versioning Lifecycle & Technical SEO

Understand how KiranaDoc normalizes version tracks, merges `versions.json`, prevents duplicate-content penalties across archived releases, and emits SEO metadata.

Documentation sites accumulate multiple release versions over time. If search engines index every archived release equally alongside `latest/`, readers land on outdated API signatures and search rankings split across duplicate URLs. KiranaDoc builds version isolation and canonical SEO rules directly into the generator.

## Version Track Normalization

`normalize_version_track(ver, granularity)` maps any Git branch or tag into a directory name:

| Input `ver` | `granularity = "minor"` (default) | `granularity = "patch"` |
| :--- | :--- | :--- |
| `""`, `"main"`, `"master"`, `"latest"` | `latest` | `latest` |
| `"v0.6.2"` | `v0.6` | `v0.6.2` |
| `"v1.2.0-rc1"` | `v1.2` | `v1.2.0-rc1` |
| `"v2.0"` | `v2.0` | `v2.0` |
| `"2025.04"` (no leading `v`) | `2025.04` | `2025.04` |

### Why `"minor"` Is the Default

Patch releases (`v1.2.1`, `v1.2.2`, `v1.2.3`) fix bugs without introducing breaking API changes. Collapsing them onto `v1.2/` prevents `versions.json` and the `gh-pages` branch from filling up with dozens of nearly identical directories. When you need exact patch snapshots (for compliance or long-term support), pass `--track patch` or set `"versionGranularity": "patch"`.

### Controlling `latest/` Updates

- When `track == "latest"`, KiranaDoc writes only `<outDir>/latest/` with `is_latest = true`.
- When `track` is a versioned tag (such as `v1.2`), KiranaDoc writes `<outDir>/v1.2/` with `is_latest = false`. If `updateLatest` is `true` (default, unless `--no-latest` is passed), it also writes `<outDir>/latest/` with `is_latest = true`.

## Merging Archived Versions (`versions.json`)

`_merge_versions()` builds the authoritative version list in deterministic order without losing previously deployed tracks:

1. Prepends `"latest"` (when `updateLatest` is `true` or `track == "latest"`).
2. Adds `current_track` if not already present.
3. Reads any existing `<outDir>/versions.json` and appends previously recorded versions not yet in the list.
4. Scans `<outDir>` for subdirectories matching the strict regex `^v[0-9]+\.[0-9]+` (sorted via `sort_strings()`), ignoring unrelated folders such as `videos/`, `vendor/`, or `assets/`.

KiranaDoc writes the merged manifest to `<outDir>/versions.json`:

```json
{
  "latest": "latest",
  "current": "v0.2",
  "versions": ["latest", "v0.2", "v0.1"]
}
```

### Live Client-Side Version Switcher

Every generated page embeds the version list known at build time inside `<select class="ver">`, **and** fetches `../versions.json` at runtime. When a new release (`v0.3`) is published later, older frozen pages (`v0.1/`, `v0.2/`) automatically display `v0.3` in their dropdown without needing to be rebuilt.

## Indexability & Canonical Policy

```mermaid
flowchart TD
    Root["site/index.html -> meta refresh + canonical -> /latest/"]
    Latest["site/latest/**\nrobots: index, follow\ncanonical: baseUrl/latest/<route>\nIncluded in sitemap.xml"]
    Archived["site/vX.Y/**\nrobots: noindex, follow\ncanonical: baseUrl/latest/<route>\nExcluded from sitemap.xml\nDisplays outdated-version banner"]
    Root --> Latest
    Archived -. "canonical + banner link" .-> Latest
```

| Track | `<meta name="robots">` | `<link rel="canonical">` | In `sitemap.xml`? | Outdated Banner |
| :--- | :--- | :--- | :---: | :---: |
| **`latest/`** | `index, follow` | `<baseUrl>/latest/<route>` | Yes | No |
| **`vX.Y/`** | `noindex, follow` | `<baseUrl>/latest/<route>` | No | Yes (links to `latest/<route>`) |

## Subpath-Aware `robots.txt`

GitHub Pages project sites are hosted under a subpath (such as `https://org.github.io/kiranadoc`), where crawler paths in `robots.txt` must include `/kiranadoc/`. `extract_url_path_prefix(baseUrl)` extracts the pathname automatically:

- **Root domain** (`"baseUrl": "https://docs.example.com"`):
  ```text
  User-agent: *
  Allow: /latest/
  Disallow: /v*/
  Sitemap: https://docs.example.com/sitemap.xml
  ```
- **Project subpath** (`"baseUrl": "https://rvanveshana.github.io/kiranadoc"`):
  ```text
  User-agent: *
  Allow: /kiranadoc/latest/
  Disallow: /kiranadoc/v*/
  Sitemap: https://rvanveshana.github.io/kiranadoc/sitemap.xml
  ```

## `sitemap.xml`, Meta Descriptions, JSON-LD & Zero-404 Favicon

1. **Clean Trailing-Slash `sitemap.xml`**: Emits one `<url>` entry per page in `/latest/` (priority `1.0` for Home, `0.8` for guides and API modules). Every route ends with `/` matching `<route>/index.html`, eliminating `.html` redirect chains.
2. **Automatic Page Summaries (`extract_summary()`)**: Reads the first plain-text paragraph of at least 20 characters outside code fences, skipping headings, badges, images, tables, callouts, and horizontal rules, truncating at 158 characters (`155 + "..."`). Falls back to `cfg["description"]`. Used in `<meta name="description">`, `og:description`, `twitter:description`, and JSON-LD `description`.
3. **RFC 8259 JSON-LD (`TechArticle`)**: Every page embeds `<script type="application/ld+json">` with `@context`, `@type: "TechArticle"`, `headline`, `description`, `url`, plus `author` (`Person`) and `publisher` (`Organization`) when configured. Every `</` sequence is escaped to `<\/` so values can never close the `<script>` tag.
4. **Inline SVG Favicon & `404.html`**: `favicon_link_tag()` embeds a compact SVG data URI on every page (including root `index.html` and `404.html`) so browsers never log missing `/favicon.ico` 404 responses.

## Related Guides

- Put multi-version publishing into CI in [Deploying Versioned Docs to GitHub Pages](../how-to/deploy-github-pages.md).
- See all SEO-related config keys (`baseUrl`, `description`, `author`, `sponsorName`) in the [Configuration Reference](../reference/configuration.md).
