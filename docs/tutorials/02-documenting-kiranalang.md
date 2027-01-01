# Documenting a KiranaLang Library with KDoc

Write KEP-002 `##` docstrings for KiranaLang modules, classes, and functions, validate them with KiranaLint, and generate interactive API reference pages.

KiranaLang uses `##` KDoc comments (KEP-002) as a zero-overhead documentation format shared by KiranaDoc, KiranaLint, and `kirana-lsp`. Because `##` lines are comments rather than runtime strings, they add zero bytes to compiled binaries while allowing KiranaDoc to extract signatures, parameter tables, callout notes, warnings, cross-references, and multi-scenario examples automatically.

In this tutorial, you will create a small KiranaLang library, document it thoroughly in English and Kannada, verify it with `kiranalint --kdoc --strict`, and inspect the generated API reference site.

## Step 1: Set Up the Project Layout

Create a project directory containing `src/`, `docs/`, and `kiranadoc.json`:

```bash
mkdir -p money-kit/src money-kit/docs/tutorials
cd money-kit
```

Create `kiranadoc.json` pointing `sources` at `["src"]`:

```json
{
  "name": "MoneyKit",
  "version": "v0.1",
  "versionGranularity": "minor",
  "description": "Currency arithmetic and formatting library for KiranaLang.",
  "docsDir": "docs",
  "assetsDir": "docs/assets",
  "sources": ["src"],
  "outDir": "site",
  "accent": "#14b8a6",
  "accentDark": "#0d9488"
}
```

## Step 2: Write a Module with Full KEP-002 KDoc

Create `src/currency.krn`. Keep three rules in mind as you write:

1. Place a blank line between the module-level `##` summary at the top of the file and the first `from ... import` or symbol docblock.
2. Place symbol `##` comments directly above `class` or `def` (or directly above any `@decorator` lines attached to that declaration), with **no blank line** in between.
3. Match every `@param <name>:` tag to the exact parameter name in the function signature so `kiranalint --kdoc --strict` passes `D002`.

```kirana
# kirana: language=en
## moneykit.currency — Exact minor-unit money values and formatting helpers.
##
## Stores monetary amounts as integer minor units (cents or paise) to avoid
## binary floating-point rounding drift.

## Immutable monetary amount stored in integer minor units.
## @since v0.1.0
## @see format_minor()
class Money:
    ## Creates a new Money value from an integer minor-unit amount and ISO code.
    ## @param minor: Amount in minor units (for example `1250` for `12.50`).
    ## @param code: Three-letter ISO 4217 currency code such as `"INR"` or `"USD"`.
    ## @example Creating a positive balance
    ## ```kirana
    ## total = Money(1250, "INR")
    ## ```
    def __init__(minor: int, code: str = "INR"):
        self.minor = minor
        self.code = code

    ## Adds another `Money` value with a matching currency code.
    ## @param other: Another `Money` instance in the same currency.
    ## @returns New `Money` instance containing the sum.
    ## @raises ValueError: When `other.code` differs from `self.code`.
    ## @note Does not mutate either operand.
    def add(other: Money) -> Money:
        if other.code != self.code:
            raise "ValueError: currency mismatch"
        return Money(self.minor + other.minor, self.code)

## Formats an integer minor-unit amount into a decimal display string.
##
## Handles negative values cleanly and preserves two fractional digits.
##
## @param minor: Amount in minor units (cents/paise).
## @param code: Currency prefix shown before the formatted number.
## @param opts: Optional display overrides (`dict[str, str]`).
## @returns Formatted string such as `"INR 12.50"`.
## @raises ValueError: When `code` is empty.
## @note Always emits two decimal digits regardless of locale.
## @warning Do not convert floating-point totals directly without rounding first.
## @since v0.1.0
## @see Money
## @example Standard positive amount
## ```kirana
## label = format_minor(1250, "INR")
## # "INR 12.50"
## ```
## @example Negative adjustment
## ```kirana
## credit = format_minor(-50, "USD")
## # "USD -0.50"
## ```
def format_minor(
    minor: int,
    code: str = "INR",
    opts: dict[str, str] = {"sep": "."}
) -> str:
    if code.strip() == "":
        raise "ValueError: currency code is required"
    sign = "-" if minor < 0 else ""
    abs_m = -minor if minor < 0 else minor
    whole = abs_m // 100
    frac = abs_m % 100
    pad = "0" if frac < 10 else ""
    sep = opts["sep"] if opts.contains("sep") else "."
    return code + " " + sign + str(whole) + sep + pad + str(frac)
```

Notice how `format_minor` spans multiple lines, contains a generic type `dict[str, str]` with a comma inside brackets, and uses two named `@example` headings (`Standard positive amount` and `Negative adjustment`). KiranaDoc preserves the full signature and renders each named `@example` under its own heading (`Example — Standard positive amount`).

## Step 3: Add a Kannada Module (Optional)

KiranaDoc's KDoc parser recognizes English (`class`/`def`), Kannada romanized (`roopa`/`kriya`), and Kannada Unicode (`ರೂಪ`/`ಕ್ರಿಯೆ`) declarations identically. Create `src/ganita.krn`:

```kirana
# kirana: language=knu
## ಗಣಿತ ಸಹಾಯಕ ಘಟಕ.

## ಸರಳ ಲೆಕ್ಕಾಚಾರಕ್ಕಾಗಿ ರೂಪ.
## @since v0.1.0
ರೂಪ ಗಣಕ:
    ## ಎರಡು ಪೂರ್ಣಾಂಕಗಳನ್ನು ಕೂಡಿಸುತ್ತದೆ.
    ## @param ಅ: ಮೊದಲ ಸಂಖ್ಯೆ.
    ## @param ಬ: ಎರಡನೇ ಸಂಖ್ಯೆ.
    ## @returns ಮೊತ್ತ.
    ಕ್ರಿಯೆ ಕೂಡಿಸು(ಅ: int, ಬ: int) -> int:
        return ಅ + ಬ
```

## Step 4: Lint Your KDoc Comments with KiranaLint

Before building the site, run KiranaLint in strict KDoc mode to confirm every public symbol has documentation and every `@param` matches the declaration:

```bash
kiranalint --kdoc --strict src
```

Expected output:

```text
KiranaLint: checked 2 file(s) | 0 error(s), 0 warning(s), 0 info(s)
```

> [!TIP]
> If thorough multi-scenario KDocs push a module over KiranaLint's default 450-line file limit (`W004`), add a `kiranalint.json` at your repository root with `{"maxFileLines": 900}` while leaving all other lint rules strict.

## Step 5: Build and Inspect the API Reference

Add a brief `README.md`, then run `kiranadoc`:

```bash
kiranadoc --config kiranadoc.json --out site
```

Expected output:

```text
KiranaDoc OK | guides=0 | api_modules=2 | search_items=8 | out=site/v0.1
```

Serve `site/` locally (`python3 -m http.server 8080 --directory site`) and open `http://localhost:8080/latest/api/currency/`:

- **Module Symbols bar**: Because `currency` exports both `Money` and `format_minor()`, KiranaDoc renders a quick-jump symbol bar at the top of the page.
- **Class & method cards**: `Money` appears under **Classes** with `#class-Money`, and its methods appear nested inside with `#Money.__init__` and `#Money.add`. (Private `_helper` symbols are omitted automatically, while `__init__`, `__enter__`, `__exit__`, and `__str__` are always included.)
- **Search integration**: Press `Ctrl+K` and type `format_minor` or `Money.add` — modules, classes, methods, and functions are all indexed with direct fragment links.

## Next Steps

- Review every supported KDoc tag and parser edge case in the [KEP-002 KDoc Syntax Reference](../reference/kdoc-syntax.md).
- Learn how to combine hand-written guides with generated API docs in [Organizing Documentation with Diataxis](../how-to/organize-diataxis-docs.md).
