# Architecture & Build Pipeline

Understand KiranaDoc's 11-module architecture, single-pass CSS compilation, deterministic filesystem traversal, binary asset copying, and search index generation.

KiranaDoc is implemented entirely in KiranaLang and compiled ahead-of-time to a single native binary. It has zero external runtime dependencies—all Markdown parsing, KEP-002 KDoc extraction, HTML templating, JSON encoding, and static SEO file generation happen in one fast, deterministic pass.

## End-to-End Pipeline

```mermaid
flowchart LR
    CLI["main.krn + config.krn"] --> Cfg["Effective Config + configDir"]
    Cfg --> CSS["theme_css.krn + sponsors.krn (1x CSS Pass)"]
    Cfg --> Guides["docsDir (.md) -> markdown.krn + markdown_inline.krn"]
    Cfg --> Sources["sources (.krn) -> kdoc_parser.krn"]
    Cfg --> Assets["assetsDir -> Binary Copy"]
    Sources --> APIHtml["html_theme.krn (API Cards + TOC)"]
    Guides --> Shell["html_theme.krn + syntax_js.krn"]
    APIHtml --> Shell
    CSS --> Shell
    Shell --> Tracks["site/latest/ + site/vX.Y/ + search_index.json"]
    Assets --> Tracks
    Cfg --> RootSEO["index.html, 404.html, .nojekyll, versions.json, robots.txt, sitemap.xml"]
```

## Module Map (`src/`)

Each module in `src/` owns a single responsibility:

| Module | Responsibility |
| :--- | :--- |
| `main.krn` | CLI entrypoint: parses `argv()`, applies CLI overrides over `kiranadoc.json`, calls `build_docs_site()`, and prints the build summary line. |
| `config.krn` | Neutral default config (`default_doc_config()`), JSON config loader with BOM stripping and `configDir` capture, hex color validation, version track normalizer, and strict CLI argument parser. |
| `utils.krn` | Shared primitives: `starts_with`, `ends_with`, `esc_html`, `clean_json_escapes`, `sanitize_href`, `sanitize_img_src`, `is_valid_hex_color`, `strip_trailing_slash`, `extract_url_path_prefix`, `sort_strings`, and `is_abs_path`. |
| `kdoc_parser.krn` | KEP-002 parser extracting module docblocks, classes, methods, functions, multi-line balanced signatures, `@decorator` blocks, nested generic arguments, and EN/KN/KNU keywords. |
| `markdown_inline.krn` | Token-protected inline GFM renderer, Unicode/Kannada `heading_slug()` and `unique_slug()`, `.md#fragment` route rewriter (`resolve_href()`), and image path resolver (`resolve_img()`). |
| `markdown.krn` | Block-level GFM renderer (fenced code blocks with EOF flush, Mermaid cards, GitHub callouts, strict separator-row tables, lists, figures, badge rows), `extract_title()`, `extract_summary()`, and `extract_toc()`. |
| `sponsors.krn` | Opt-in tiered Obsidian Sponsor Gallery (home), rotating Right-Rail Spotlight, compact mobile strip, light/dark logo resolver, and GPU-composited sponsor CSS. |
| `theme_css.krn` | Compiles the base dark/light stylesheet, validated hex accent tokens, sponsor CSS, and escaped `customCssPath` overrides once per build. |
| `syntax_js.krn` | Generates the inline client `<script>` bundle (DOM-safe `Ctrl+K` search, live `versions.json` switcher, syntax highlighter, scroll-spy TOC, theme toggle, sponsor controls) and conditional Mermaid v11 ES module loader. |
| `html_theme.krn` | Renders KDoc HTML fragments (`render_kdoc_html()`), API module pages (`render_api_module_html()`), inline SVG favicon, JSON-LD `TechArticle`, breadcrumbs, pager cards, and full HTML5 document shells (`render_page_shell()`). |
| `builder.krn` | Orchestrates the full static build (`build_docs_site()`): directory creation, deterministic walks, Diataxis section grouping, binary asset copy, track writes, version merging, and root SEO outputs. |

## Key Design Decisions

### 1. Config-Relative Path Resolution (`configDir`)

When `load_doc_config("packages/sdk/kiranadoc.json")` loads a config outside the current working directory, it records `cfg["configDir"] = "packages/sdk"`. Inside `builder.krn`, every relative path—`docsDir`, `assetsDir`, each entry in `sources`, `customCssPath`, and the landing page `README.md`—is resolved via `_resolve_cfg_rel()` against `configDir`. Absolute POSIX or Windows paths (`is_abs_path()`) are used unchanged.

This guarantees builds behave identically whether invoked from the repository root or from a CI wrapper script in another directory.

### 2. Single-Pass CSS Compilation

Rather than regenerating CSS for every HTML page, `build_docs_site()` reads `customCssPath` once and calls `build_site_css(cfg, extra_css)` once before the page loop. The resulting minified stylesheet string is passed directly into `render_page_shell()` for every guide and API page.

### 3. Deterministic Lexicographical Ordering

Filesystem directory listing order (`list_dir()`) varies across operating systems and filesystems (APFS, ext4, NTFS). KiranaDoc runs every directory listing through `sort_strings()` (ascending codepoint order) inside `_walk_ext()`, `_copy_dir_assets()`, and `_merge_versions()`. Combined with fixed Diataxis section ranks (`_section_rank()`), two builds from the same commit produce identical navigation order, search index order, and `sitemap.xml` entries on Linux and Windows.

### 4. Lossless Binary Asset Copying

Static assets under `assetsDir` are copied with `kirana.files.read_bytes()` and `write_bytes()` (`_copy_binary_file()`) rather than UTF-8 text I/O. Binary files such as `.png`, `.jpg`, `.webp`, `.ico`, `.woff2`, and `.pdf` are preserved byte-for-byte without encoding corruption or null-byte truncation.

### 5. Unified Client-Side Search Index (`search_index.json`)

During `build_docs_site()`, KiranaDoc builds a flat JSON array written to `<track>/search_index.json` containing:

- **Home**: `{title: "<name> Overview", kind: "home", url: "", summary}`
- **Guides**: `{title, kind: "<Section Label>", url: "guides/<slug>/", summary}`
- **API Modules**: `{title: "<module>", kind: "module", url: "api/<slug>/", summary}`
- **API Classes**: `{title: "<module>.<Class>", kind: "class", url: "api/<slug>/#class-<Class>", summary}`
- **API Methods**: `{title: "<module>.<Class>.<method>()", kind: "method", url: "api/<slug>/#<Class>.<method>", summary}`
- **API Functions**: `{title: "<module>.<fn>()", kind: "function", url: "api/<slug>/#fn-<fn>", summary}`

On page load, the inline script fetches `DP + 'search_index.json'` asynchronously and performs instant client-side substring filtering across `title`, `kind`, and `summary` (capped at 15 hits per query), requiring zero backend services or external search SaaS.

## Related Guides

- Learn how version tracks and SEO artifacts are generated in [Versioning Lifecycle & Technical SEO](../topics/versioning-and-seo.md).
- Read about escaping, scheme filtering, and DOM safety in [Security Model & Output Hardening](../topics/security-model.md).
- Browse the auto-generated API docs for every `src/*.krn` module in the sidebar under **API Reference**.
