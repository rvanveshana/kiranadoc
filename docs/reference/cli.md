# CLI Reference (`kiranadoc`)

Complete specification for every `kiranadoc` command-line flag, precedence rule, validation diagnostic, exit code, and build output format.

## Synopsis

```text
kiranadoc [--config kiranadoc.json] [--out site] [--version v0.1] [--track minor|patch] [--no-latest] [--help]
```

When running directly from source via the KiranaLang interpreter instead of the compiled native binary, pass flags after `--`:

```bash
kirana run src/main.krn -- --config kiranadoc.json --out site
```

## Options

| Flag | Value | Default | Overrides `kiranadoc.json` Key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--config` | `<path>` | `kiranadoc.json` | — | Path to the JSON configuration file. Relative paths inside the config resolve relative to this file's parent directory (`configDir`). |
| `--out` | `<dir>` | `outDir` in config (`site`) | `outDir` | Output root directory where `latest/`, `<track>/`, `robots.txt`, `sitemap.xml`, `versions.json`, `404.html`, `index.html`, and `.nojekyll` are written. |
| `--version` | `<tag>` | `version` in config (`v0.1`) | `version` | Version tag or branch name (for example `v1.2.3`, `main`, `master`, `latest`). Normalized according to `--track` / `versionGranularity`. |
| `--track` | `minor \| patch` | `versionGranularity` in config (`minor`) | `versionGranularity` | Controls version normalization: `minor` collapses `vX.Y.Z` to `vX.Y`; `patch` keeps the exact tag string. |
| `--no-latest` | *(flag)* | `false` | `updateLatest` (`false`) | Writes only the specified version track without creating or overwriting `<outDir>/latest/`. |
| `--help`, `-h` | *(flag)* | `false` | — | Prints the usage line to stdout and exits immediately with status `0`. |

## Option Precedence

1. Neutral defaults from `default_doc_config()`.
2. Values loaded from `--config <path>` (if the file exists).
3. Non-empty CLI overrides (`--out`, `--version`, `--track`, and `--no-latest`).

Passing `--help` or `-h` anywhere in the argument list before an invalid token prints the usage text and returns without loading configuration or touching the filesystem.

## Validation & Error Diagnostics

`parse_cli_args()` inspects every token in `kirana.sys.argv()` starting at index `0` and rejects malformed invocations before any build work runs:

| Condition | Printed Error Message | Exit Behavior |
| :--- | :--- | :--- |
| Unrecognized flag or positional arg | `Error: Unknown option '<token>'` | Prints usage and raises `CLIError` (non-zero exit) |
| Missing value after `--config`, `--out`, `--version`, or `--track` | `Error: Missing value for option '<flag>'` | Prints usage and raises `CLIError` (non-zero exit) |
| Invalid `--track` value | `Error: Invalid --track value '<val>' (expected 'minor' or 'patch')` | Prints usage and raises `CLIError` (non-zero exit) |

## Standard Output Format

On a successful build, `kiranadoc` prints a single summary line to stdout:

```text
KiranaDoc OK | guides=<N> | api_modules=<M> | search_items=<K> | out=<outDir>/<track>
```

- `guides`: Total Markdown files discovered under `docsDir`.
- `api_modules`: Total `.krn` modules with at least one documented symbol or module summary discovered under `sources`.
- `search_items`: Total entries written to `<track>/search_index.json` (home + guides + modules + classes + methods + functions).
- `out`: Path to the primary built track directory (`<outDir>/latest` or `<outDir>/<track>`).

## Exit Codes

| Exit Code | Meaning |
| :---: | :--- |
| `0` | Build completed cleanly, or `--help` / `-h` printed usage text. |
| Non-zero | CLI validation failed (`CLIError`) or an unrecoverable filesystem error occurred. |

## Examples

```bash
# 1. Build using kiranadoc.json in the current directory
kiranadoc

# 2. Build a specific release tag (normalizes v1.4.2 -> site/v1.4/ and updates site/latest/)
kiranadoc --config kiranadoc.json --version v1.4.2 --out site

# 3. Build only latest/ from the main branch
kiranadoc --config kiranadoc.json --version main --out site

# 4. Backport docs to an archived patch tag without touching site/latest/
kiranadoc --config kiranadoc.json --version v0.9.4 --track patch --no-latest --out site

# 5. Build a project whose config lives in a subdirectory
kiranadoc --config packages/sdk/kiranadoc.json --out build/sdk-docs
```

## Related Reference

- See all JSON fields overridden by CLI flags in the [Configuration Reference](../reference/configuration.md).
- See the programmatic CLI parser API (`parse_cli_args`, `cli_usage_text`) under **API Reference -> `config`**.
