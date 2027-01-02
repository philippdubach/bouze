---
title: CLI reference
description: Commands, flags, defaults, and exit codes accepted by the bouze executable.
---

The `bouze` binary builds static sites and serves them locally over HTTP (`main.blood`).

## Commands

```bash
bouze [build] [options]        # Build once (default command)
bouze serve [options]          # Build and serve the output directory over HTTP
bouze help                     # Print usage information and exit
bouze version                  # Print the version string and exit
```

A bare positional argument is treated as a shorthand for `-s` / `--source`:

```bash
bouze docs
```

The program stops if the first argument is a word, and there is no command and no folder with this name:

```text
error: unknown command 'watch'; expected 'build', 'serve', 'help', 'version' or a folder
```

## Options

| Flag | Default | Description |
| --- | --- | --- |
| `-s`, `--source <dir>` | `.` | Source directory containing `_content/`, `_data/`, `_includes/`, and optional `bouze.yml`. |
| `-o`, `--output <dir>` | `_site` | Output directory. Overrides `site.output` in `bouze.yml`. |
| `-w`, `--workflow <file>` | `<source>/bouze.yml` | Explicit path to a workflow YAML file. When omitted, Bouze looks for `<source>/bouze.yml` and falls back to `<source>/douze.yml`. |
| `-p`, `--parallelism <n>` | `site.parallelism`, else CPU count | Maximum number of parallel worker threads (`>= 1`). |
| `--date <date>` | Current time | Override the build clock (ISO-8601 date or timestamp) used for future-dated post filtering and `"now"`/`"today"` date filters. |
| `--drafts` | `false` (`true` for `serve`) | Include pages with `draft: true` or a future `date:`. |
| `--no-drafts` | `false` | Exclude drafts and future-dated pages even during `bouze serve`. |
| `--port <n>` | `8080` | TCP port for `bouze serve` (`1`–`65535`). |
| `--host <name>` | `localhost` | Bind address for `bouze serve` (`localhost`, `127.0.0.1`, an IPv4 address, or `*` / `0.0.0.0` to listen on all interfaces). |
| `--serve` | — | Alias for the `serve` subcommand. |
| `--print-workflow` | `false` | Print the resolved effective workflow as YAML and exit without building. |
| `--no-cache` | `false` | Accepted as a no-op (Bouze always runs clean in-memory builds). |
| `--plain` | `false` | No effect. Without `--quiet`, Bouze always prints one line for each step. |
| `-q`, `--quiet` | `false` | Suppress per-step progress output; print errors only. |
| `-v`, `--verbose` | `false` | Accepted as a no-op. |
| `-h`, `--help` | — | Show usage information and exit with code `0`. |
| `--version` | — | Print the version string and exit with code `0`. |

Bouze also accepts the options `--cache-dir`, `--var`, `--env`, `--trace`, and `--timeline` of Douze, with their values. They have no effect, and each of them gives a warning:

```text
warn: option '--var' is not supported and has no effect
```

The options `--timezone`, `--keep-going`, `--fail-fast`, `--warnings-as-errors`, and `--trace-units` of Douze stop the build.

## Build date and drafts

The [frontmatter](steps/frontmatter.md) step drops pages with `draft: true` or a front matter `date` later than the build clock (unless `future: true` is set):

- In `bouze build`, drafts and future-dated pages are excluded by default; pass `--drafts` to include them.
- In `bouze serve`, drafts and future-dated pages are included by default; pass `--no-drafts` to preview production output.
- Pass `--date 2026-06-01` (or an RFC 3339 timestamp such as `2026-06-01T12:00:00Z`) to preview scheduled posts at a specific point in time.

## Built-in server (`serve`)

`bouze serve` runs a full build and then starts an HTTP/1.1 static file server over `std.sys.Net` (`serve.blood`):

- Requests to a directory without a trailing slash redirect (`301 Moved Permanently`) to `<path>/`.
- Directory URLs serve `index.html`.
- Missing paths look for `404.html` at the output root (falling back to a plain `404 Not Found` response).
- Responses include `Cache-Control: no-cache` and content types derived from file extensions.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Build succeeded, or `help` / `version` / `--print-workflow` completed. |
| `1` | CLI argument, workflow validation, front matter, template, link, code-check, or I/O error (printed to `stderr` prefixed with `error: `). |

## Examples

```bash
# Build the site in the folder docs
bouze -s docs

# Build with a fixed build date and 4 workers
bouze -s my-blog -o dist --date 2026-12-27 -p 4

# Serve locally on port 3000 without drafts
bouze serve -s docs --port 3000 --no-drafts

# Listen on all interfaces for local network testing
bouze serve -s docs --host '*' --port 8080

# Inspect the inferred default workflow
bouze -s my-site --print-workflow
```
