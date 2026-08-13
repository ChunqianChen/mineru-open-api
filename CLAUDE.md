# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`mineru-open-api` is a zero-dependency Go CLI for document extraction and web crawling against the MinerU Open API. It is one component of the `MinerU-Ecosystem` monorepo (path `cli/mineru-open-api`), but this checkout is self-contained. It is built on top of a published SDK module `github.com/opendatalab/MinerU-Ecosystem/sdk/go` (v0.2.0) and uses `cobra` for the command tree.

The CLI is intentionally a **thin wrapper**: it owns the CLI ergonomics (arg parsing, stdin, batch input, output routing, polling, exit codes) and delegates all HTTP/API interaction to the SDK. `main.go` just calls `cmd.Execute()`.

## Build & Verify

Requires Go 1.21+. All networking for `go` commands goes through the configured proxy (see the global CLAUDE.md convention: prefix network-needing Bash commands with `source ~/.zshrc 2>/dev/null; set-proxy;`).

```bash
go build ./...      # build the binary
go vet ./...        # static checks (CI runs this)
go build -o mineru-open-api .   # build the named binary
```

Run the binary and inspect it:

```bash
./mineru-open-api --help
./mineru-open-api version
```

### Integration tests

Tests live in the repo-root `integration_test.go` and are gated behind a build tag, so they never run in a plain `go test`:

```bash
go test -tags integration ./...
```

These tests build the real binary in `TestMain`, then exercise it via `exec.Command`. They split into two groups:

- **Offline/validation tests** (no token, no network): version output, help text, flag acceptance, stdout-mode validation errors (`no input files`, `binary format`, `multiple formats`, `batch mode requires -o`, `no API token`). These run unconditionally.
- **Real API tests** (require network + a token): guarded by `requireToken(t)`, which reads `MINERU_TOKEN` (env or a `.env` JSON file) and calls `t.Skip` when absent. They hit public URLs (arxiv PDFs) and `testdata/` fixtures that are gitignored and not present in a fresh checkout, so most will skip locally.

There are no other unit tests in the codebase.

## Architecture

### Command layer (`cmd/`)

One file per cobra command, all in package `cmd`, registered in each file's `init()` via `rootCmd.AddCommand`:

- `root.go` — root command + persistent flags (`--token`, `--base-url`, `-v/--verbose`).
- `extract.go` — precision extraction (auth required). The most complex file: single/stdin/batch modes, format routing, output-mode validation, and shared helpers used by other commands (`collectSources`, `parseFormats`, `validateOutputMode`, `resolveOutputTarget`, `pollBatch`, `handleSDKError`).
- `flash_extract.go` — no-auth fast extraction; uses the SDK's flash client.
- `crawl.go` — web extraction; always sets `WithModel("html")`.
- `status.go` — query a task by ID, optionally `--wait` and download.
- `auth.go`, `set_source.go`, `update.go`, `version.go`, `verbose.go`.

Per-command `RunE` follows a consistent flow: collect sources → parse formats → `validateOutputMode` → `config.ResolveToken` (fails if empty) → build client via `newClient`/`newFlashClient` in `client.go` → set source → submit → poll → write output.

### `internal/` packages

- `internal/config` — token/base-url/source resolution. Token precedence: `--token` flag → `MINERU_TOKEN` env → `~/.mineru/config.yaml`. Reads/writes the YAML config at `~/.mineru/config.yaml`. See `ResolveToken`, `GetBaseURL`, `ResolveSource`.
- `internal/output` — `Status()`/`Errorf()` write **status/progress to stderr only** (no ANSI). The stdout/stdout separation contract is core to the product: extracted content goes to stdout, everything else to stderr, so results can be piped.
- `internal/exitcode` — maps typed SDK errors to stable process exit codes (0–7, see constants) plus human-readable `Hint`s. `handleSDKError` in `extract.go` applies these.

### Output contract (important invariant)

- With no `-o/--output`, content goes to **stdout** and status/progress/errors to **stderr**. Never write status messages to stdout — the integration tests assert this.
- Stdout mode allows only one source and one format, and rejects binary formats (`docx`). Batch or multi-format requires `-o` pointing at a directory.

### Distribution / packaging (not compiled into the binary)

- `install/` — `install.sh` / `install.ps1` download a prebuilt binary from the CDN.
- `npm/` — a meta npm package (`mineru-open-api`) with per-platform optional dependencies, each of which ships a static `bin/mineru-open-api` binary. Not built from source here.
- `pypi/` — a `hatchling` wheel whose console entry point (`src/mineru_open_api/_cli.py`) locates a bundled platform binary and shells out to it via `subprocess`.
- `Dockerfile.ci` — builds/verifies inside a monorepo context (copies `sdk/go/` sibling); supports `TARGETS` for cross-compilation and `LDFLAGS`. Version comes from `VERSION` / ldflags.

### Windows-specific

`console_windows.go` (filename `_windows` suffix → compiled only on Windows) forces the console to UTF-8 (code page 65001) so CJK output isn't mangled. `console_windows.go` is the only OS-gated source file.

## Conventions & gotchas

- Version is injected at build time via ldflags into `cmd/version.go`'s `version`, `commit`, `date` vars (`dev`/`none`/`unknown` at dev time). `VERSION` holds the released tag.
- Boolean flags that default differently from "unset" use `cmd.Flags().Changed(...)` before applying, so defaults aren't sent to the API unless the user overrides them (see `buildExtractOpts`, `runFlashExtract`). `--formula=false`/`--table=false` are valid spellings.
- `--concurrency` is a reserved, not-yet-implemented flag on extract/crawl.
- The `min` helper is defined locally in the test file; Go 1.21's builtin `min` is available but the local one coexists.
