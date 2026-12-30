# Customizing KiranaDoc

Create a `kiranadoc.json` in your repository root:

```json
{
  "name": "My Kirana Library",
  "version": "v0.1.0",
  "versions": ["v0.1.0", "latest"],
  "description": "High-performance KiranaLang library.",
  "repoUrl": "https://github.com/org/my-lib",
  "baseUrl": "https://org.github.io/my-lib",
  "docsDir": "docs",
  "sources": ["lib"],
  "outDir": "site",
  "accent": "#6366f1",
  "customCssPath": "docs/theme.css",
  "customFooterHtml": "MIT License"
}
```

## Versioned GitHub Pages Deployment
Add `.github/workflows/docs.yml` to run `kiranadoc` on every tag/push to `main` and deploy `site/` to GitHub Pages.
