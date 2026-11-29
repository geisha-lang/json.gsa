# AGENTS.md — Maintenance & PR Rules (`json.gsa`)

Pure-Geisha RFC 8259 JSON parser and serializer built on `parsec` and `std.codec` (`native`, `wasm32`, `wasm-gc`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/json.gsa`**:
   - Keep `~/code/json.gsa` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/json.gsa worktree add -b <type>/<topic> <workspace>/json-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Architecture & Invariants

1. **Built on `parsec` + `std.codec`**:
   - Parse directly over `parsec.ByteCursor` using `quotedString` (SIMD fast path), `floatLit` (Clinger IEEE-754 fast path), `skipSpaces`, and `formatParseError`.
   - Reuse `std.codec.{Value, DecodeErr, Decoder, Encode, ...}` so values interoperate seamlessly across `json`, `toml`, and downstream libraries.
2. **Strict RFC 8259 compliance**:
   - Reject leading zeros (`01`, `-01`), leading `+`, trailing commas, unescaped control characters (`< 0x20`), non-finite float overflow (`1e500`), integer overflow beyond signed 64-bit (`Int64`), trailing tokens after root value, and nesting exceeding `maxDepth` (default `128`).
3. **Contracts & TCO**:
   - Keep `verified def` contracts passing `geisha verify`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc json
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
```
