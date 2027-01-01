# Migrating from Docusaurus, VitePress, or MkDocs Material

Move an existing Markdown documentation repository to KiranaDoc by stripping frontmatter, mapping callouts, reorganizing assets, and simplifying CI.

Teams usually migrate to KiranaDoc to remove Node.js or Python build dependencies from CI, drop build times from tens of seconds down to ~0.1 seconds, or unify Markdown guides with KiranaLang KDoc API docs. Because KiranaDoc reads standard GitHub-Flavored Markdown, most content transfers with minimal edits.

## Migration Checklist

1. Create `kiranadoc.json` at the repository root (set `"sources": []` for non-Kirana repositories).
2. Remove YAML frontmatter blocks (`---`) from the top of Markdown files and start each page with `# Page Title` plus a one-sentence summary paragraph.
3. Convert framework-specific admonition syntax into GitHub callouts (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`).
4. Move static images, SVGs, and diagrams into `docs/assets/` (or point `assetsDir` at your existing asset folder).
5. Group guides into `docs/tutorials/`, `docs/how-to/`, `docs/topics/`, and `docs/reference/`.
6. Update internal `.md` cross-links to `../<section>/<file>.md` (and `../README.md` for links back to Home).
7. Replace your Node/Python CI workflow with the single-binary GitHub Pages or Cloudflare Pages workflow.

## Step-by-Step Conversions

### 1. Remove YAML Frontmatter

Docusaurus, VitePress, and MkDocs often place metadata at the top of each `.md` file:

```markdown
---
title: Getting Started
description: Install the CLI and run your first build.
sidebar_position: 1
---

Content starts here...
```

KiranaDoc does **not** strip YAML frontmatter—a leading `---` renders as a horizontal rule `<hr/>`. Replace the frontmatter block with an `# H1` title and a concise opening paragraph (120–155 characters):

```markdown
# Getting Started

Install the CLI, create your configuration file, and run your first local build.

Content starts here...
```

To control sidebar order inside a section (replacing `sidebar_position`), prefix filenames with zero-padded numbers such as `01-getting-started.md` and `02-configuration.md`. KiranaDoc displays the `# H1` heading in the sidebar rather than the numeric prefix.

### 2. Convert Admonitions / Callouts

Replace framework-specific directive blocks with standard GitHub callout syntax:

| Source Framework | Old Syntax | KiranaDoc (GFM) Syntax |
| :--- | :--- | :--- |
| Docusaurus / VitePress | `:::tip` ... `:::` | `> [!TIP]` followed by `> ...` |
| Docusaurus / VitePress | `:::warning` ... `:::` | `> [!WARNING]` followed by `> ...` |
| Docusaurus / VitePress | `:::danger` ... `:::` | `> [!CAUTION]` followed by `> ...` |
| MkDocs Material | `!!! note` + indented body | `> [!NOTE]` followed by `> ...` |
| MkDocs Material | `!!! warning` + indented body | `> [!WARNING]` followed by `> ...` |

KiranaDoc also preserves text placed directly on the opening marker line:

```markdown
> [!IMPORTANT] Always set `baseUrl` without a trailing slash before publishing.
```

### 3. Remove MDX / Vue / Jinja Extensions

KiranaDoc compiles pure Markdown without a JavaScript or Python runtime:

- **Docusaurus `.mdx` files**: Rename to `.md` and replace JSX components (`<Tabs>`, `<Admonition>`) with standard Markdown headings, tables, or callouts.
- **VitePress Vue components**: Replace inline `<script setup>` or Vue tags with standard Markdown or Mermaid diagrams.
- **MkDocs `pymdownx` extensions**: Convert tabbed code blocks into sequential `###` subsections and convert custom diagram fences to ` ```mermaid `.

### 4. Reorganize Static Assets

Copy images, SVGs, and icons from `static/img/` (Docusaurus), `docs/public/` (VitePress), or `docs/images/` (MkDocs) into `docs/assets/`.

Reference them in Markdown using paths relative to `docs/assets/`:

```markdown
![Build architecture](docs/assets/architecture.png)
```

KiranaDoc copies every file under `assetsDir` byte-for-byte into `<track>/assets/` (`_copy_binary_file()`), preserving binary PNG, JPEG, WebP, ICO, WOFF2, and SVG assets losslessly.

### 5. Update Cross-Links and URL Expectations

KiranaDoc rewrites local `.md` links to clean trailing-slash routes under `guides/<slug>/`:

- `docs/tutorials/01-first-site.md` -> `/latest/guides/tutorials-01-first-site/`
- `docs/reference/cli.md` -> `/latest/guides/reference-cli/`
- `README.md` -> `/latest/`

If you previously published docs at different URL paths and have high-traffic external backlinks, consider adding redirect rules at your host (for example a Cloudflare Pages `_redirects` file placed in your deployment step) pointing legacy paths to the new `/latest/guides/<slug>/` routes.

### 6. Replace Your Build & CI Configuration

Delete `package.json`, `docusaurus.config.js`, `.vitepress/`, or `mkdocs.yml` (if they existed solely for docs), add `kiranadoc.json`, and run a local verification build:

```bash
kiranadoc --config kiranadoc.json --out _doc_verify
```

Inspect the printed guide count and preview `_doc_verify/latest/` locally before deleting `_doc_verify` and pushing your updated CI workflow.

## Related Guides

- Learn how KiranaDoc groups folders in [Organizing Documentation with Diataxis](../how-to/organize-diataxis-docs.md).
- Configure GitHub Pages in [Deploying Versioned Docs to GitHub Pages](../how-to/deploy-github-pages.md) or Cloudflare in [Deploying to Cloudflare Pages](../how-to/deploy-cloudflare-pages.md).
- Check every supported Markdown feature in the [Markdown Elements Reference](../reference/markdown-elements.md).
