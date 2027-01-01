# KEP-002 KDoc Syntax Reference (`##`)

Complete reference for KEP-002 `##` docstrings, tags, multilingual KiranaLang keywords, multi-line signatures, decorator attachment, and parser rules.

KiranaDoc's `src/kdoc_parser.krn` extracts API reference pages from `.krn` files under `cfg["sources"]` using the KEP-002 `##` comment convention shared with `KiranaLint` and `kirana-lsp`.

## Docblock Attachment Rules

1. **Module-level header**: Consecutive `##` lines at the top of a `.krn` file (immediately after an optional `# kirana: language=...` directive on line 1) attach to the module itself. Separate the module header from the first symbol docblock with a **blank line**.
2. **Symbol docblocks**: Consecutive `##` lines directly above a `class` or `def` declaration—or directly above one or more `@decorator` lines preceding that declaration—attach to that symbol. Any blank line resets the pending docblock buffer.
3. **Comment prefix stripping**: Lines beginning with `## ` strip the leading 3 characters; bare `##` lines strip 2 characters (preserving blank lines between Markdown paragraphs inside the docblock).

## Supported KDoc Tags

| Tag | Syntax | Multiple? | Rendered Output |
| :--- | :--- | :---: | :--- |
| Summary prose | `## <Markdown text>` | Yes | Full GFM Markdown paragraphs rendered at the top of the card (`div.kdoc-summary`). |
| `@param` | `## @param <name>: <description>` | Yes | Two-column parameter table (`Parameter`, `Description`) with inline Markdown support. |
| `@returns` / `@return` | `## @returns <description>` (optional `:`) | Last wins | Highlighted `RETURNS` strip (`div.kdoc-ret`) with inline Markdown support. |
| `@raises` / `@raise` | `## @raises <Type>: <description>` | Yes | Bulleted `Raises` list with styled exception type `code.err-ty`. |
| `@since` | `## @since <version>` (optional `:`) | Last wins | Teal pill badge (`Since <version>`) above the summary. |
| `@deprecated` | `## @deprecated <reason>` (optional `:`) | Last wins | Red pill badge (`Deprecated: <reason>`) above the summary. |
| `@note` | `## @note <text>` (optional `:`) | Yes | Styled `NOTE` callout box (`div.callout-note`). |
| `@warning` | `## @warning <text>` (optional `:`) | Yes | Styled amber `WARNING` callout box (`div.callout-warning`). |
| `@see` | `## @see <symbol>` (optional `:`) | Yes | `See also:` chip bar (`div.kdoc-see`) rendering each target as `<code>`. |
| `@example` | `## @example [Optional Scenario Title]` | Yes | Dedicated `Example` (or `Example — <Title>`) subsection rendering fenced Markdown code blocks. |

### Multi-Scenario `@example` Blocks

Place an optional title on the `@example` line (with or without a colon) to give each usage scenario a clear heading:

```kirana
## @example Standard minor-track normalization
## ```kirana
## track = normalize_version_track("v1.4.2", "minor")
## ```
## @example Exact patch snapshot
## ```kirana
## track = normalize_version_track("v1.4.2", "patch")
## ```
```

> [!WARNING]
> Inside an `@example` block, `_parse_doc_block()` ends the example as soon as it sees a line whose trimmed text starts with `@` (treating that line as the next KDoc tag). Place `@param`, `@returns`, `@raises`, `@note`, `@warning`, `@since`, `@deprecated`, and `@see` **before** `@example` blocks, and avoid placing raw `@decorator` lines at the start of a line inside `@example` code fences.

## Multilingual Declaration Support (EN / KN / KNU)

`parse_kdoc_module()` recognizes class, method, and top-level function declarations across all three KiranaLang language modes:

| Construct | English (`en`) | Kannada Romanized (`kn`) | Kannada Unicode (`knu`) |
| :--- | :--- | :--- | :--- |
| Class | `class Name(Base):` | `roopa Name(Base):` | `ರೂಪ ಹೆಸರು(ಮೂಲ):` |
| Function | `def fn(...) -> T:` / `async def fn(...):` | `kriya fn(...) -> T:` / `async kriya fn(...):` | `ಕ್ರಿಯೆ ಹೆಸರು(...) -> T:` / `async ಕ್ರಿಯೆ ...` |
| Method (4-space indent) | `    def m(...) -> T:` | `    kriya m(...) -> T:` | `    ಕ್ರಿಯೆ m(...) -> T:` |

## Multi-Line Signatures, Generics & Decorators

- **Balanced multi-line signatures**: `_collect_balanced_def()` joins lines until parentheses reach depth `0` and the header ends with `:`, stripping inline `#` comments outside quoted strings.
- **Nested-bracket argument splitting**: `split_sig_args()` and `split_top_level()` track `(...)`, `[...]`, `{...}`, and single/double quotes with `\` escapes. Signatures like `items: list[tuple[int, str]], sep: str = ",", opts: dict[str, int] = {}` render with accurate syntax highlighting for argument names, types, and defaults.
- **Single- and multi-line decorators**: `_consume_decorator()` consumes `@decorator` and multi-line `@decorator(\n ...\n)` blocks without clearing `pending_doc`, keeping the `##` comment attached to the decorated class, method, or function.

## Symbol Visibility & Anchor IDs

- **Public filter**: Classes, functions, and methods whose names begin with `_` are treated as private and omitted from generated API docs.
- **Lifecycle dunder exceptions**: Inside a public class, `__init__`, `__enter__`, `__exit__`, and `__str__` are always included even though they start with `_`.
- **Module inclusion**: A `.krn` file generates an API page if it contains at least one public class, one public function, or a non-empty module summary.
- **Generated permalink anchors**:
  - Class card: `#class-<ClassName>`
  - Method block: `#<ClassName>.<methodName>`
  - Top-level function card: `#fn-<funcName>`
- **Module Symbols quick-index**: Rendered automatically at the top of any module page with 2 or more top-level classes/functions.

## Validation with KiranaLint

Run `kiranalint --kdoc --strict src` in CI to enforce KEP-002 compliance:

- `D001`: Public module, class, method, or function is missing a `##` docblock.
- `D002`: A parameter in the declaration is missing a matching `## @param <name>:` line, or a `@param` name does not exist in the signature.
- `W004`: File exceeds `maxFileLines` (default `450`). Add `"maxFileLines": 900` in `kiranalint.json` if thorough multi-scenario KDocs push a module over 450 lines.

## Related Guides

- Walk through documenting a full library in [Documenting a KiranaLang Library with KDoc](../tutorials/02-documenting-kiranalang.md).
- Inspect `parse_kdoc_module()` and `render_kdoc_html()` under **API Reference**.
