# KEP-002 KDoc Standard (`##`)

Document KiranaLang modules, classes, methods, and functions using zero-overhead `##` KDoc comments across English, Kannada romanized, and Kannada Unicode syntax.

KiranaLang uses **`##` KDoc** (KEP-002) as a single documentation standard shared by `KiranaDoc`, `KiranaLint`, and `kirana-lsp`. Because `##` lines are comments rather than runtime string literals, they add **0 bytes** to compiled binaries while generating rich API reference pages automatically.

---

## Supported KDoc Tags

| Tag | Purpose |
| :--- | :--- |
| `## <summary>` | Module, class, method, or function description (full GFM Markdown supported) |
| `## @param <name>: <desc>` | Documents a function or method parameter (rendered in a structured parameter table) |
| `## @returns <desc>` | Documents the return value (`@return` also accepted) |
| `## @raises <Type>: <desc>` | Documents exceptions raised on failure (`@raise` also accepted) |
| `## @since <version>` | Renders a teal `Since <version>` badge on the API card |
| `## @deprecated <note>` | Renders a red deprecation badge with migration guidance |
| `## @example` | Starts a Markdown code example block (multiple `@example` blocks supported) |

---

## Language & Syntax Support

KiranaDoc's KDoc parser handles real-world KiranaLang codebases cleanly:

- **Multilingual Keywords**:
  - English (`# kirana: language=en`): `class`, `def`, `async def`
  - Kannada romanized (`# kirana: language=kn`): `roopa`, `kriya`, `async kriya`
  - Kannada Unicode (`# kirana: language=knu`): `ರೂಪ`, `ಕ್ರಿಯೆ`
- **Multi-Line Signatures**: Functions and methods split across multiple lines are parsed cleanly across balanced parentheses (`(...)`), preserving nested generic annotations such as `dict[str, list[tuple[int, str]]]` and default string values containing commas or colons.
- **Decorator Preservation**: One or more `@decorator` lines (including multi-line decorator calls) placed between a `##` docblock and its `class`/`def` keep the docblock attached to the symbol.
- **Visibility Rules**: Public symbols (not prefixed with `_`) are documented automatically, along with special lifecycle methods (`__init__`, `__enter__`, `__exit__`, `__str__`).

---

## Complete English Example

```kirana
# kirana: language=en
## High-precision financial rounding and currency formatting helpers.

## Formats a currency amount with an explicit prefix and precision.
## @param amount: Numeric value to format.
## @param symbol: Currency prefix such as `"INR"` or `"$"`.
## @param options: Optional formatting overrides (`dict[str, str]`).
## @returns Formatted human-readable string.
## @raises ValueError: If `amount` is negative when strict mode is enabled.
## @since v0.2.0
## @example
## ```kirana
## label = format_currency(12500.5, "INR")
## print(label)
## ```
@export("format_currency")
def format_currency(
    amount: float,
    symbol: str = "INR",
    options: dict[str, str] = {"sep": ","}
) -> str:
    return symbol + " " + str(amount)
```

---

## Kannada (`kn` & `knu`) Examples

KiranaDoc extracts Kannada romanized and Kannada Unicode classes, methods, and functions into the exact same structured API cards:

```kirana
# kirana: language=knu
## ಗಣಿತ ಸಹಾಯಕ ಘಟಕ.

## ಸಂಖ್ಯೆಗಳ ಲೆಕ್ಕಾಚಾರಕ್ಕಾಗಿ ರೂಪ.
## @since v0.2.0
ರೂಪ ಗಣಕ:
    ## ಎರಡು ಪೂರ್ಣಾಂಕಗಳನ್ನು ಕೂಡಿಸುತ್ತದೆ.
    ## @param ಅ: ಮೊದಲ ಸಂಖ್ಯೆ.
    ## @param ಬ: ಎರಡನೇ ಸಂಖ್ಯೆ.
    ## @returns ಮೊತ್ತ.
    ಕ್ರಿಯೆ ಕೂಡಿಸು(ಅ: int, ಬ: int) -> int:
        return ಅ + ಬ
```

> [!TIP] Separate your module-level `##` header docblock from the first class or function docblock with a blank line so KiranaDoc attaches the module summary to the page header and symbol docs to each API card.
