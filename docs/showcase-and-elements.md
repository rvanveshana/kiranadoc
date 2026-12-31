# Element Showcase & Visual Style Guide

Preview every Markdown, callout, Mermaid diagram, syntax-highlighted code block, table, figure, and Unicode heading element rendered by KiranaDoc.

[![KiranaDoc](https://img.shields.io/badge/engine-KiranaDoc-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![KiranaLang](https://img.shields.io/badge/KiranaLang-KEP--002-f59e0b.svg)](https://rvanveshana.github.io/kiranalang/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

---

## 1. Callouts & Admonitions

KiranaDoc supports multi-line callouts as well as inline text directly on the callout marker line:

> [!NOTE] Inline note text on the opening line is preserved cleanly.
> Additional paragraphs continue smoothly inside the same callout box.

> [!TIP]
> Press `Ctrl+K` (or tap the search button on mobile) to search guides, modules, classes, and functions instantly.

> [!IMPORTANT]
> KiranaDoc generates directory-based trailing-slash routes (`/latest/guides/.../`) so GitHub Pages and Cloudflare Pages serve every page without redirect chains.

> [!WARNING]
> Keep `latest/` indexed (`index, follow`) and archived tracks (`v0.1/`, `v0.2/`) marked `noindex, follow` with canonical pointers to `latest/`.

---

## 2. Mermaid v11 Diagrams (Strict Security Mode)

Mermaid v11 is lazy-loaded only on pages that contain a `mermaid` fenced block and initialized with `securityLevel: 'strict'`.

### Architecture Flowchart

```mermaid
flowchart LR
    Src["KiranaLang Sources (.krn)"] --> KDoc["KEP-002 KDoc Parser"]
    MD["Markdown Guides + Assets"] --> Renderer["GFM + Mermaid Renderer"]
    KDoc --> Builder["KiranaDoc Site Builder"]
    Renderer --> Builder
    Builder --> Latest["/latest/ (Google Indexed)"]
    Builder --> Track["/v0.1/ (NoIndex + Canonical)"]
```

### Build & Deploy Sequence

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub Actions
    participant KD as KiranaDoc Binary
    participant Pages as GitHub Pages
    Dev->>GH: git push main / tag v0.1.0
    GH->>KD: kiranadoc --version v0.1 --out site
    KD-->>GH: HTML + Search JSON + Sitemap + Robots
    GH->>Pages: Publish merged gh-pages branch
```

---

## 3. Syntax Highlighting & Copy Buttons

### KiranaLang (`kirana`)

```kirana
# kirana: language=en
## Computes the average score for a list of measurements.
from kirana.collections import sum

class ScoreSummary:
    ## @since v0.2.0
    def __init__(label: str, values: list[float]):
        self.label = label
        self.values = values

    def average() -> float:
        if self.values.length() == 0:
            return 0.0
        return sum(self.values) / self.values.length()

summary = ScoreSummary("Hampi HDR", [0.88, 0.92, 0.95])
print("Average:", summary.average())
```

### Shell (`bash`)

```bash
# Build docs locally and verify CLI output
kiranadoc --config kiranadoc.json --version v0.1.0 --out site
```

### JSON (`json`)

```json
{
  "name": "My Package",
  "version": "v0.2",
  "versionGranularity": "minor",
  "accent": "#14b8a6"
}
```

---

## 4. Tables with Strict Separator Detection

Data cells containing dashes (`---`) render cleanly as normal rows—only valid GFM delimiter rows (`| :--- | :---: |`) act as header separators:

| Element | Markdown Syntax | Rendered Output | Notes |
| :--- | :--- | :--- | :--- |
| `Callout` | `> [!TIP]` | Styled accent callout box | Preserves inline & multi-line text |
| `Mermaid` | ```` ```mermaid ```` | Live SVG diagram (Mermaid v11) | `securityLevel: 'strict'` |
| `Code Block` | ```` ```kirana ```` | Syntax-highlighted block + Copy | Unclosed fences flush safely at EOF |
| `Figure` | `![Caption](assets/img.png)` | Centered `<figure>` + `<figcaption>` | Binary-safe asset copy |
| `Separator Dash` | `a --- b` | Literal `a --- b` cell text | Never mistaken for a delimiter row |

---

## 5. Links, Fragments & Unicode Headings

### ಕನ್ನಡ ಮಾರ್ಗದರ್ಶಿ (Unicode Heading Slugs)

Non-ASCII headings (including Kannada script) preserve readable Unicode anchor slugs (`#ಕನ್ನಡ-ಮಾರ್ಗದರ್ಶಿ-unicode-heading-slugs`), and repeated headings within the same page are deduplicated automatically (`#setup`, `#setup-2`) across both the rendered HTML and the right-hand Table of Contents.

1. **Bold emphasis**, *italic emphasis*, and inline `code_identifier()` pills.
2. Internal guide links with fragments—such as [CLI Reference](docs/getting-started.md#cli-reference) and [KEP-002 KDoc Standard](docs/kdoc-standard.md#supported-kdoc-tags)—rewrite to clean trailing-slash routes while preserving `#fragment`.
3. External links such as [RV Anveshana](https://rvanveshana.com) open with `rel="noopener"`, and dangerous URL schemes (`javascript:`, `vbscript:`, `data:`) are blocked automatically.
