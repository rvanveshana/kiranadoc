# KEP-002 KDoc Standard (`##`)

KiranaLang uses one unified, zero-overhead documentation syntax across the entire ecosystem: **`##` KDoc** (KEP-002). Unlike runtime docstring strings that consume heap memory in every binary, `##` comments are parsed exclusively by `KiranaDoc`, `KiranaLint`, and `kirana-lsp` with **0 bytes** of runtime cost.

## Supported Tags

| Tag | Usage |
| :--- | :--- |
| `## <summary>` | Module, class, method, or function description (supports Markdown) |
| `## @param <name>: <desc>` | Documents a function or method parameter |
| `## @returns <desc>` | Documents the return value |
| `## @raises <Type>: <desc>` | Documents exceptions raised on failure |
| `## @deprecated <note>` | Renders a red deprecation badge with migration advice |
| `## @example` | Starts a Markdown code example block |

## Complete KiranaLang Example

```kirana
# kirana: language=en
## High-precision financial rounding and currency formatting helpers.

## Formats a currency amount with thousand separators and symbol.
## @param amount: Numeric value to format.
## @param symbol: Currency prefix such as `"INR"` or `"$"`.
## @returns Formatted human-readable string.
## @raises ValueError: If `amount` is negative when strict mode is enabled.
## @example
## ```kirana
## label = format_currency(12500.5, "INR")
## print(label)
## ```
def format_currency(amount: float, symbol: str = "INR") -> str:
    return symbol + " " + str(amount)
```

> [!TIP]
> Pair `KiranaDoc` with `kiranalint src/ --kdoc` in CI to ensure every public class and function stays documented as your API evolves.
