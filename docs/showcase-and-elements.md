# Element Showcase & Visual Style Guide

This live showcase demonstrates **every Markdown, diagram, code, callout, table, and API documentation element** rendered by **KiranaDoc** — making it easy to verify dark/light themes, syntax highlighting, Mermaid rendering, mobile responsiveness, and typography in one place.

[![KiranaDoc](https://img.shields.io/badge/engine-KiranaDoc-14b8a6.svg)](https://rvanveshana.github.io/kiranadoc/) [![KiranaLang 0.6](https://img.shields.io/badge/KiranaLang-v0.6.0-f59e0b.svg)](https://rvanveshana.github.io/kiranalang/) [![Sponsor: RV Anveshana](https://img.shields.io/badge/sponsor-RV%20Anveshana-8b5cf6.svg)](https://rvanveshana.com)

---

## 1. Callouts & Admonitions

> [!NOTE]
> Use `> [!NOTE]` for background architecture details or subtle runtime behavior.

> [!TIP]
> Press `Ctrl+K` (or tap the Search icon on mobile) to search across all guides, classes, methods, and functions instantaneously.

> [!IMPORTANT]
> KiranaDoc emits directory-based trailing-slash routes (`/latest/guides/.../`) so GitHub Pages and Cloudflare Pages serve every page with zero `.html` redirect hops.

> [!WARNING]
> Always keep `latest/` indexed (`index, follow`) and archived minor tracks (`v0.1/`, `v0.2/`) marked `noindex, follow` with a canonical link to `latest/`.

---

## 2. Live Mermaid Diagrams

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

## 3. Kirana-First Syntax Highlighting

### KiranaLang (`kirana`)

```kirana
# kirana: language=en
## Computes the average score for a list of measurements.
from kirana.collections import sum

class ScoreSummary:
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

### Shell & CLI (`bash`)

```bash
# Build docs locally and preview every element
kiranadoc --config kiranadoc.json --version v0.1.0 --out site
```

### JSON Configuration (`json`)

```json
{
  "name": "My Kirana Package",
  "version": "v0.1",
  "versionGranularity": "minor",
  "author": "Ravikirana Byadarahalli",
  "sponsorName": "RV Anveshana",
  "sponsorUrl": "https://rvanveshana.com"
}
```

---

## 4. Styled Specification Tables

| Element | Markdown Syntax | Rendered Component | SEO / Mobile Support |
| :--- | :--- | :--- | :---: |
| `Callout` | `> [!TIP]` | Styled accent callout box | Responsive |
| `Mermaid` | ```` ```mermaid ```` | Live SVG diagram (Mermaid v11) | Scroll-safe card |
| `Code Block` | ```` ```kirana ```` | Syntax-highlighted block + Copy button | Overflow-x safe |
| `Figure` | `![Caption](assets/img.jpg)` | Centered `<figure>` with `<figcaption>` | `max-width: 100%` |
| `KDoc API` | `## @param ...` | Angular-style Class/Method/Function card | Indexed in Search |

---

## 5. Lists & Inline Formatting

1. **Bold emphasis**, *italic emphasis*, and inline `code_identifier()` pills.
2. Internal guide cross-links like [Getting Started](docs/getting-started.md) and [KEP-002 KDoc Standard](docs/kdoc-standard.md) automatically rewrite to clean trailing-slash routes.
3. External links such as [RV Anveshana](https://rvanveshana.com) open safely with `rel="noopener"`.
