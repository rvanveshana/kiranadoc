# Customizing Themes, CSS, Headers, Footers & Sponsors

Tailor accent colors, override CSS tokens, inject custom `<head>` or footer HTML, and enable the optional sponsor showcase with dark/light logos.

KiranaDoc ships with neutral defaults: no author credit, sponsor markup, or third-party links appear unless you configure them in `kiranadoc.json`. This guide covers every customization hook exposed by the generator.

## Changing Accent Colors

Set `accent` and `accentDark` in `kiranadoc.json` to any valid CSS hexadecimal color (`#RGB`, `#RGBA`, `#RRGGBB`, or `#RRGGBBAA`):

```json
{
  "accent": "#0ea5e9",
  "accentDark": "#0284c7"
}
```

KiranaDoc exposes these values as `--accent` and `--accent-dark` on `:root`. Both values are checked against a strict hex regex (`is_valid_hex_color()`) before CSS generation. If a non-hex value (such as `"teal"` or a malformed string) is supplied, KiranaDoc prints a warning and falls back to `#14b8a6` and `#0d9488`.

## Overriding Styles with `customCssPath`

For typography, spacing, or palette overrides beyond the accent color, point `customCssPath` to a CSS file relative to `kiranadoc.json`:

```json
{
  "customCssPath": "docs/custom.css"
}
```

KiranaDoc reads `customCssPath` once per build, escapes any `</style` sequence to `<\/style`, and appends it to the compiled stylesheet embedded in every page.

Common theme custom properties you can override in `docs/custom.css`:

```css
/* Dark mode tokens (default) */
:root {
  --bg: #0b0f17;
  --surface: #111827;
  --surface2: #182235;
  --surface3: #1f2d44;
  --border: #26344d;
  --text: #edf2f7;
  --muted: #94a3b8;
  --accent: #38bdf8;
  --accent-dark: #0284c7;
}

/* Light mode tokens (applied when user toggles light theme) */
body.light {
  --bg: #ffffff;
  --surface: #f8fafc;
  --surface2: #f1f5f9;
  --surface3: #e2e8f0;
  --border: #cbd5e1;
  --text: #0f172a;
  --muted: #475569;
}

/* Optional reading width adjustment */
main {
  max-width: 920px;
}
```

## Injecting Custom `<head>` and Footer HTML

### Adding Web Fonts, Analytics, or Verification Tags (`customHeadHtml`)

`customHeadHtml` is injected verbatim immediately before `</head>` on every generated page:

```json
{
  "customHeadHtml": "<meta name=\"google-site-verification\" content=\"YOUR_TOKEN\"><script defer data-domain=\"docs.example.com\" src=\"https://plausible.io/js/script.js\"></script>"
}
```

### Adding Legal Notices or Custom Footer Links (`customFooterHtml`)

`customFooterHtml` renders inside `<div class="footer-custom">` below the standard footer line (which includes the KiranaDoc attribution, optional `author`, optional `sponsorName`/`sponsorUrl`, optional `repoUrl` contribute link, optional sponsor CTA, and current version track):

```json
{
  "customFooterHtml": "Released under the <a href=\"https://opensource.org/licenses/MIT\">MIT License</a>."
}
```

> [!WARNING]
> Because `customHeadHtml` and `customFooterHtml` are trusted maintainer HTML hooks, they are inserted without HTML escaping. Only place audited markup that you control inside these fields.

## Enabling the Optional Sponsor Showcase

Sponsor UI is completely disabled by default. When `"sponsors": {"enabled": true, ...}` is configured, KiranaDoc renders three coordinated placements:

1. **Home Gallery** (`.ko-gallery`): Tiered showcase appended to the bottom of the landing page (`showOnHome: true`).
2. **Right-Rail Spotlight** (`.ko-rail`): Rotating card below `ON THIS PAGE` on desktop viewports (`showInRightRail: true`).
3. **Mobile Strip** (`.ko-mob`): Compact sponsor banner above the footer on viewports `<= 1120px` when `showInRightRail` is enabled.

### Example Multi-Tier Sponsor Configuration

```json
{
  "sponsors": {
    "enabled": true,
    "title": "Supported by Our Sponsors",
    "showOnHome": true,
    "showInRightRail": true,
    "rotateSeconds": 8,
    "ctaLabel": "Become a Sponsor",
    "ctaUrl": "https://github.com/sponsors/your-org",
    "corporateLabel": "Enterprise Sponsorship",
    "corporateUrl": "https://example.com/sponsor",
    "items": [
      {
        "name": "Acme Labs",
        "tier": "platinum",
        "url": "https://acme.example.com",
        "logo": "assets/sponsors/acme-light.svg",
        "logoDark": "assets/sponsors/acme-dark.svg",
        "showName": true
      },
      {
        "name": "Cloud Co",
        "tier": "gold",
        "url": "https://cloud.example.com",
        "logo": "https://cdn.example.com/cloud.png"
      },
      {
        "name": "Community Backer",
        "tier": "backer",
        "url": "https://github.com/example",
        "logo": ""
      }
    ]
  }
}
```

### Tiers, Light/Dark Logos, and Fallbacks

- **Tiers**:
  - `platinum` or `founding`: Featured hero orbit tiles on the home gallery plus inclusion in the right-rail spotlight.
  - `gold`: Compact grid tiles on the home gallery plus inclusion in the right-rail spotlight.
  - Any other tier (`silver`, `bronze`, `backer`): Displayed in the scrolling community backers marquee on the home gallery.
- **Automatic Light/Dark Logo Swap**: Provide both `logo` (shown in light mode via `.ko-logo-light`) and `logoDark` (shown in dark mode via `.ko-logo-dark`). If only one is provided, it renders in both themes.
- **Local vs Remote Logo Paths**: Remote `https://`, root-relative `/...`, and safe `data:image/...` URIs are preserved verbatim. Local paths like `assets/sponsors/acme.svg` are resolved automatically against every page depth (`""` on Home, `"../../"` on guides and API pages) and copied losslessly from `assetsDir`.
- **Monogram Fallback**: Omit `logo` or set `"logo": ""` to display a generated two-letter monogram derived from `name`.
- **Spotlight Rotation**: When two or more `platinum`, `founding`, or `gold` sponsors are configured, the right-rail spotlight rotates every `rotateSeconds` seconds (minimum `1`, default `6`) and pauses on hover.

## Related Guides

- See every configuration key and default in the [Configuration Reference](../reference/configuration.md).
- Read how hex colors and URLs are validated in the [Security Model](../topics/security-model.md).
