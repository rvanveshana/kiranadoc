# Organizing Documentation with Diataxis Sections

Structure `docs/` into Tutorials, How-to Guides, Topic Guides, and Reference pages with automatic sidebar grouping, breadcrumbs, and fragment-safe cross-links.

When a project grows past two or three Markdown files, a flat list of links becomes hard to navigate. KiranaDoc natively groups subdirectories under `docsDir` according to the [Diataxis](https://diataxis.fr/) documentation framework, giving readers clear paths for learning, solving tasks, understanding architecture, and looking up exact specifications.

## Directory Layout and Automatic Section Ordering

KiranaDoc scans `docsDir` (default `docs`) recursively for `.md` files and extracts the top-level subdirectory name as the section key. Recognized folder names are mapped to canonical sidebar headings and sorted in a fixed priority order:

| Folder Name(s) under `docs/` | Sidebar Section Heading | Sort Priority | Intended Content |
| :--- | :--- | :---: | :--- |
| `tutorials/`, `tutorial/` | **Tutorials** | 1 | Step-by-step hands-on lessons building something real |
| `how-to/`, `howto/`, `how-to-guides/` | **How-to Guides** | 2 | Practical recipes solving a concrete task or workflow |
| `topics/`, `topic/`, `concepts/` | **Topic Guides** | 3 | Architectural explanations, lifecycles, and design trade-offs |
| `reference/`, `ref/` | **Reference** | 4 | Complete flag, config, syntax, and schema specifications |
| `examples/`, `example/` | **Examples** | 5 | Standalone sample walkthroughs or showcase pages |
| *(root `docs/*.md`)* | **Documentation Guides** | 6 | Flat top-level guides when subdirectories are not used |
| *(any other folder)* | Title-cased folder name | 7 | Custom project sections (e.g. `migrations/` -> `Migrations`) |

If `sources` contains `.krn` modules, KiranaDoc appends **API Reference** after all guide sections.

```text
docs/
├── tutorials/
│   ├── 01-first-site.md
│   └── 02-documenting-kiranalang.md
├── how-to/
│   ├── customize-theme-and-branding.md
│   └── deploy-github-pages.md
├── topics/
│   └── architecture-and-pipeline.md
├── reference/
│   ├── cli.md
│   └── configuration.md
└── assets/
    └── diagram.svg
```

> [!NOTE]
> Inside `docs/`, directories named `assets`, `.git`, `dist`, `.kirana`, and `zig-out` are skipped during Markdown discovery. Store images, SVGs, and fonts under `docs/assets/` (configured via `assetsDir`).

## Controlling Page Order and Sidebar Titles

### Page Ordering

Within each directory, KiranaDoc sorts filenames lexicographically (`sort_strings()`) for identical ordering across Linux, macOS, and Windows filesystems. To enforce a specific reading order—especially in `tutorials/`—prefix filenames with zero-padded numbers:

- `01-first-site.md`
- `02-documenting-kiranalang.md`

### Sidebar Labels & Page Titles

KiranaDoc extracts the display title from the first top-level `# H1` heading outside fenced code blocks (`extract_title()`), stripping backticks and emphasis markers. That means `docs/tutorials/01-first-site.md` starting with `# Build Your First Static Docs Site` displays cleanly as **Build Your First Static Docs Site** in the sidebar, breadcrumbs, pager cards, `<title>`, and `Ctrl+K` search—without showing `01-` in the UI.

If a file omits an `# H1` line, KiranaDoc falls back to title-casing the filename stem (automatically uppercasing common acronyms: `API`, `CLI`, `ORM`, `RAW`, `EXIF`, `SEO`, `CSS`, `UI`, `ONNX`).

## Writing Clean Cross-Links

KiranaDoc rewrites relative `.md` hyperlinks into clean trailing-slash routes while preserving `#fragment` anchors (`resolve_href()`). Use links that work both on GitHub and in the built KiranaDoc site:

| From | Linking To | Markdown Link | Built Route |
| :--- | :--- | :--- | :--- |
| `README.md` | A guide in `docs/tutorials/` | `[First Site](docs/tutorials/01-first-site.md)` | `guides/tutorials-01-first-site/` |
| `docs/tutorials/01-first-site.md` | Sibling in `docs/tutorials/` | `[Next](02-documenting-kiranalang.md)` — **avoid** | *See warning below* |
| `docs/tutorials/01-first-site.md` | Another file in `docs/tutorials/` | `[Next](../tutorials/02-documenting-kiranalang.md)` | `../../guides/tutorials-02-documenting-kiranalang/` |
| `docs/tutorials/01-first-site.md` | A guide in `docs/reference/` | `[CLI Flags](../reference/cli.md#flags)` | `../../guides/reference-cli/#flags` |
| `docs/how-to/deploy-github-pages.md` | Repository root `README.md` | `[Home](../README.md)` | `../../` |

> [!WARNING]
> Because KiranaDoc strips leading `../` and `./` segments and computes the route slug from the remaining relative path (`heading_slug(stem_part)`), links between files inside `docs/<section>/` should always include the section folder (for example `../tutorials/02-documenting-kiranalang.md` instead of bare `02-documenting-kiranalang.md`). That guarantees the slug matches `guides/tutorials-02-documenting-kiranalang/` and works on GitHub too.

## Breadcrumbs and Previous/Next Navigation

Every guide and API page automatically receives:

- A **breadcrumb trail** above `# H1` showing `Home / <Section> / <Page Title>` (omitted on the Home page).
- **Previous / Next pager cards** at the bottom of `<main>` following the exact sidebar order across sections.
- A sticky **On This Page** right-hand Table of Contents populated from `##` and `###` headings.

## Designing the Landing Page (`README.md`)

Use `README.md` as a documentation front door rather than dumping every reference table onto one page. Group links by reader goal ("First steps", "Tutorials", "How-to guides", "Topic guides", "Reference") so visitors can jump directly to what they need on both GitHub and the hosted site.

## Related Guides

- Follow [Build Your First Static Docs Site](../tutorials/01-first-site.md) to try this structure from scratch.
- Review [Markdown Elements Reference](../reference/markdown-elements.md) for heading slugs, tables, and callouts.
