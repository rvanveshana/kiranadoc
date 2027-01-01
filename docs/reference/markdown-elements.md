# Markdown Elements & Rendering Reference

Complete reference for GitHub-Flavored Markdown blocks, inline syntax, callouts, Mermaid v11 diagrams, syntax highlighting, tables, figures, slugs, and link rewriting.

KiranaDoc's Markdown engine (`src/markdown.krn` and `src/markdown_inline.krn`) compiles standard GitHub-Flavored Markdown into semantic HTML without external parsers or runtime dependencies.

## Headings, Slugs & Table of Contents

- `# H1`: Rendered as `<h1>` and extracted by `extract_title()` (outside fenced code blocks) for the `<title>`, sidebar label, and breadcrumbs.
- `## H2` and `### H3`: Rendered with deduplicated `id="..."` attributes and collected by `extract_toc()` for the right-hand **On This Page** navigation rail (with scroll-spy highlighting).
- `#### H4`: Rendered as `<h4>` (not listed in the TOC rail).

### Unicode & Deduplicated Anchor Slugs

`heading_slug()` lowercases ASCII letters, preserves digits and non-ASCII Unicode letters (such as Kannada script `ಕನ್ನಡ ಮಾರ್ಗದರ್ಶಿ` -> `ಕನ್ನಡ-ಮಾರ್ಗದರ್ಶಿ`), collapses punctuation and spaces into single `-` separators, and falls back to `"section"` if nothing remains.

Repeated headings within one document are deduplicated by `unique_slug()` across both `render_markdown()` and `extract_toc()`:

- First `## Setup` -> `id="setup"`
- Second `## Setup` -> `id="setup-2"`
- Third `## Setup` -> `id="setup-3"`

## Callouts & Admonitions

All five GitHub alert markers are supported, including inline text on the opening marker line and multi-line continuation paragraphs:

> [!NOTE] Inline note text on the opening marker line renders inside the callout box.
> Continuation lines prefixed with `> ` become additional paragraphs in the same callout.

> [!TIP]
> Use `Ctrl+K` (or `Cmd+K` on macOS) to search every guide, module, class, method, and function instantly.

> [!IMPORTANT]
> Start every KiranaDoc Markdown file with `# Title` instead of YAML frontmatter (`---`).

> [!WARNING]
> Archived release tracks (`vX.Y/`) are emitted with `noindex, follow` and a canonical pointer to `/latest/`.

> [!CAUTION]
> `[!CAUTION]` renders with warning styling (`callout-warning`) and a `CAUTION` header label.

## Fenced Code Blocks & Client Syntax Highlighting

Fenced blocks (```` ```lang ````) emit a language badge, a one-click **Copy** button, and `<pre><code class="language-<lang>">`. Unclosed fences at EOF are flushed safely so content is never silently dropped. If no language tag is specified, KiranaDoc defaults the label to `kirana`.

The built-in client highlighter (`src/syntax_js.krn`) tokenizes comments (`#` for non-CSS/JSON; `//` for `zig`, `js`, `ts`, `c`, `css`), single/double-quoted strings, `@decorators`, numeric literals (decimal/hex/float), language keywords (KiranaLang EN/KN, JS/TS, Zig, SQL), built-in types, and function calls. Use ```` ```text ```` or ```` ```plain ```` to disable token highlighting.

```kirana
# kirana: language=en
## Computes the arithmetic mean of non-empty float values.
def mean(values: list[float]) -> float:
    if values.length() == 0:
        return 0.0
    total = 0.0
    for v in values:
        total = total + v
    return total / values.length()
```

## Mermaid v11 Diagrams

Fenced blocks labeled ```` ```mermaid ```` render inside `<div class="mermaid-card"><div class="mermaid">...</div></div>`. KiranaDoc checks whether the rendered body contains `class="mermaid"` and lazy-loads `mermaid@11` from jsDelivr with `securityLevel: 'strict'` **only** on pages that actually include a diagram:

```mermaid
flowchart LR
    MD["Markdown (.md)"] --> Inline["markdown_inline.krn"]
    MD --> Block["markdown.krn"]
    Inline --> Block
    Block --> HTML["Semantic HTML + TOC"]
```

## GFM Tables (Strict Separator Detection)

Pipe-delimited tables render inside `<div class="table-wrap"><table>...</table></div>` for horizontal overflow scrolling on mobile. `_is_table_sep_row()` validates every cell in a separator row strictly against `^:?-{1,}:?$`, so data rows containing literal dashes (`a --- b`) are never mistakenly dropped as header dividers:

| Element | Markdown Syntax | Output Element | Special Behavior |
| :--- | :--- | :--- | :--- |
| Table | `\| Col \|` + `\| :--- \|` | `<div class="table-wrap"><table>` | Literal `---` inside data cells is preserved |
| Unordered list | `- item` or `* item` | `<ul><li>` | Supports full inline Markdown |
| Ordered list | `1. item` | `<ol><li>` | Supports full inline Markdown |
| Blockquote | `> quoted text` | `<blockquote>` | Distinct from `> [!NOTE]` callouts |
| Horizontal rule | `---` | `<hr/>` | Skipped by `extract_summary()` |

## Standalone Figures & Badge Rows

- **Standalone image lines** (`![Caption text](docs/assets/diagram.png)`) render as a centered `<figure class="doc-figure">` with `loading="lazy"` and `<figcaption>` when alt text is non-empty.
- **Linked badge lines** beginning with `[![` render inside a flex-wrapped `<div class="badge-row">`.

## Inline Formatting & Token Protection

`render_inline()` processes inline syntax in a fixed, XSS-safe order:

1. `` `inline code` `` spans are HTML-escaped and protected with temporary tokens so `**`, `*`, or `[links](...)` inside backticks are never parsed.
2. Linked badges (`[![alt](img)](href)`) and inline images (`![alt](img)`) are resolved and tokenized.
3. Remaining raw text is escaped via `esc_html()`.
4. Hyperlinks (`[text](href)`), **bold** (`**text**`), and *italic* (`*text*`) are rendered.
5. Protected tokens are restored.

## Internal `.md#fragment` Link & Image Rewriting

### Hyperlinks (`resolve_href()`)

- Blocks `javascript:`, `vbscript:`, and `data:` schemes (returning `"#"`).
- Leaves `http://`, `https://`, `mailto:`, and same-page `#fragment` links unchanged (external `http(s)` links receive `target="_blank" rel="noopener"`).
- Rewrites relative `.md` links (preserving any `#fragment`):
  - `README.md` or `../README.md` -> `<depth_prefix>` (or `./` on Home) + `#fragment`
  - `docs/<path>.md#frag` or `../<section>/<file>.md#frag` -> `<depth_prefix>guides/<heading_slug(path)>/#frag`

### Images (`resolve_img()`)

- Allows `http://`, `https://`, `/...`, relative paths, and safe raster/SVG `data:image/...` URIs; rejects `javascript:`, `vbscript:`, and non-image `data:` URIs.
- Strips leading `./`, `../`, and `docs/assets/` on local paths and rewrites them to `<depth_prefix>assets/<path>` so images resolve identically on Home (`depth_prefix = ""`) and nested guide/API pages (`depth_prefix = "../../"`).

## Related Guides

- Learn cross-linking conventions for multi-section docs in [Organizing Documentation with Diataxis](../how-to/organize-diataxis-docs.md).
- Inspect `render_markdown()` and `render_inline()` under **API Reference**.
