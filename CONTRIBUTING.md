# Contributing to KiranaDoc

Thank you for your interest in contributing to **KiranaDoc** and the **KiranaLang** ecosystem. Every contribution — bug fixes, security improvements, test cases, documentation edits, or new features — is welcome.

## Ways You Can Contribute

- **Code & Features**: Improve Markdown rendering, KEP-002 KDoc parsing, theme components, or CLI ergonomics.
- **Bug & Security Fixes**: Address edge cases, cross-platform path quirks, HTML/URL sanitization, or build determinism.
- **Documentation & Examples**: Refine guides in `docs/`, expand `##` KDoc docstrings, or add real-world configuration snippets.
- **Testing & Issue Reports**: Add unit or end-to-end tests in `tests/` or open reproducible bug reports.

## Development Workflow

1. **Fork & Clone** the repository and create a branch (`feat/...`, `fix/...`, or `docs/...`).
2. **Follow Kirana Standards**:
   - **KEP-001**: 4-space indentation, `snake_case` functions and variables, `PascalCase` classes, LF line endings, and modular files (<= 450 lines).
   - **KEP-002**: Document all public modules, classes, methods, and functions with `##` KDoc (`@param`, `@returns`, `@raises`, `@since`, `@example`).
3. **Run Tests & Build** before opening a Pull Request:
   ```bash
   kirana test
   kirana build
   ./dist/kiranadoc --help
   ./dist/kiranadoc --config kiranadoc.json --out site_preview
   ```
4. **Open a Pull Request** describing what changed, why it matters, and how you verified it.

---

- **Author**: Ravikirana Byadarahalli
- **Sponsored by**: **[RV Anveshana](https://rvanveshana.com)** ([https://rvanveshana.com](https://rvanveshana.com))
- **License**: All contributions are licensed under the MIT License.
