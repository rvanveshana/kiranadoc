# Security Model & Output Hardening

Understand how KiranaDoc prevents HTML/XSS injection, blocks dangerous URI schemes, validates CSS hex tokens, enforces strict Mermaid rendering, and defines trust boundaries.

Static documentation generators ingest Markdown guides, JSON configuration, and source-code comments from contributors and emit HTML, CSS, JSON, and JavaScript served on project domains. KiranaDoc applies defense-in-depth at both build time (in KiranaLang) and runtime (in client-side JavaScript).

## Build-Time Defenses

### 1. Strict HTML Entity Escaping (`esc_html()`)

Every untrusted or user-authored text value—titles, headings, inline Markdown text, code block bodies, parameter names, types, attribute values, and sitemap URLs—passes through `esc_html()` in `src/utils.krn`, escaping `&`, `<`, `>`, `"`, and `'` into `&amp;`, `&lt;`, `&gt;`, `&quot;`, and `&#39;`.

In `render_inline()`, inline code spans (`` `...` ``), linked badges, and images are extracted and HTML-escaped into placeholder tokens first; the remaining text is escaped via `esc_html()` before link and emphasis rules run. Raw HTML tags typed inside Markdown paragraphs are escaped as visible text rather than executed.

### 2. Obfuscation-Resistant URL Scheme Filtering

Both `sanitize_href()` and `sanitize_img_src()` normalize candidates through `_compact_scheme_probe()`, which trims, lowercases, and strips all ASCII control characters (`<= 0x20` and `0x7F`) before inspecting the scheme prefix. That blocks plain and obfuscated payloads alike:

| Function | Blocked Schemes | Allowed Schemes / Values | Fallback on Block |
| :--- | :--- | :--- | :--- |
| `sanitize_href()` | `javascript:`, `vbscript:`, `data:` | `http://`, `https://`, `mailto:`, `#fragment`, relative paths | `"#"` |
| `sanitize_img_src()` | `javascript:`, `vbscript:`, non-image `data:` (e.g. `data:text/html,...`) | `http://`, `https://`, `/...`, relative paths, `data:image/{png,jpeg,jpg,webp,gif,svg+xml}` | `""` |

External `http://` and `https://` links rendered by Markdown and sponsor widgets automatically include `target="_blank" rel="noopener"`.

### 3. Strict CSS Hex Color Validation & `</style` Neutralization

Before emitting `--accent` and `--accent-dark` in `src/theme_css.krn` (and while loading `kiranadoc.json` in `src/config.krn`), `is_valid_hex_color()` validates the value against:

```text
^#(?:[0-9a-fA-F]{3}|[0-9a-fA-F]{4}|[0-9a-fA-F]{6}|[0-9a-fA-F]{8})$
```

Any payload attempting CSS rule breakout—such as `#14b8a6;} body{display:none}`—fails validation and falls back to `#14b8a6` / `#0d9488`.

When `customCssPath` is loaded, `render_theme_css()` replaces every `</style` occurrence with `<\/style` so stylesheet contents cannot close the enclosing `<style>` element.

### 4. Script & JSON-LD Tag Breakout Protection

- **JSON-LD (`_build_json_ld()`)**: Encodes structured metadata with `kirana.json.encode()` and replaces every `</` with `<\/` before placing it inside `<script type="application/ld+json">`.
- **Client script literals (`_js_str()` in `src/syntax_js.krn`)**: Encodes `depth_prefix` and `track` with `kirana.json.encode()` and replaces `</` with `<\/` before embedding them into `<script>`.

## Client-Side Runtime Defenses

### 1. DOM-Safe Search and Version Switcher

In `src/syntax_js.krn`, dynamic data fetched from `search_index.json` and `../versions.json` is never interpolated into `innerHTML`:

- **Search results (`runSearch()`)**: Constructs every `<a>`, `<strong>`, `<span class="s-kind">`, and `<small>` via `document.createElement()` and assigns values via `.textContent`. Each result's `href` passes through client-side `safeHref()`, which strips control characters/whitespace and blocks `javascript:`, `vbscript:`, and `data:`.
- **Version dropdown**: Validates each version entry from `versions.json` against `/^[A-Za-z0-9._-]+$/` (`safeVer()`), encodes path segments with `encodeURIComponent()`, and builds `<option>` nodes via `document.createElement('option')` and `.textContent`.

### 2. Strict Mermaid v11 Rendering

Pages containing a ` ```mermaid ` block lazy-load Mermaid v11 with `securityLevel: 'strict'`. Diagram definitions cannot execute embedded `<script>` tags or click-handler JavaScript callbacks. Pages without Mermaid blocks do not load the external Mermaid module at all.

## Trust Boundaries

Two optional fields in `kiranadoc.json` are intentionally **trusted maintainer HTML hooks** and are emitted without HTML escaping:

- `customHeadHtml`: Emitted verbatim before `</head>` (for analytics tags, font links, or search-console verification `<meta>` tags).
- `customFooterHtml`: Emitted verbatim inside `<div class="footer-custom">` in the page footer (for license links or legal notices).

> [!WARNING]
> Treat `kiranadoc.json` as code in code review. Never populate `customHeadHtml`, `customFooterHtml`, or `customCssPath` from untrusted third-party input.

## Related Guides

- Review the automated XSS and sanitization tests in `tests/kiranadoc_test.krn`.
- See how `customCssPath`, `customHeadHtml`, and `customFooterHtml` work in [Customizing Themes, CSS, Headers, Footers & Sponsors](../how-to/customize-theme-and-branding.md).
