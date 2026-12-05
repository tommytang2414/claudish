# Claudish Project Guidance

Read `CLAUDE.md` and `AI_HANDOFF.md` before changing this fork. Follow `C:\Users\User\AGENTS.md` for the shared Claude + Codex workflow.

## Local runtime

- The daily launcher is `C:\Users\User\bin\claudish.ps1` (with a matching `.cmd`) and defaults to `mm@MiniMax-M3`.
- Both launchers set `CLAUDE_PATH` to the native Claude Code executable at `C:\Users\User\AppData\Roaming\npm\node_modules\@anthropic-ai\claude-code\bin\claude.exe`. Keep the native executable ahead of `claude.cmd`; the `.cmd` shell path corrupts multi-word prompt arguments on Windows.
- Bun must resolve through `C:\Users\User\bin\bun.ps1` / `bun.cmd` to `C:\Users\User\.bun\bin\bun.exe`. The old hanging binary is retained as `C:\Users\User\bin\bun.stale-20260329.exe` for recovery.
- The npm-global Claudish entry currently junctions to this checkout's `packages/cli`. Build the linked CLI and verify its bundle through the junction. A global npm reinstall can replace the junction.

## Verification

- CLI typecheck: `bun run typecheck`
- Windows build: `bun run build`
- MiniMax/Anthropic regression group: `bun test src/providers/transport/anthropic-compat.test.ts src/handlers/composed-handler-error.test.ts src/format-translation.test.ts` from `packages/cli`
- Real launcher: `& C:\Users\User\bin\claudish.ps1 --version`, then a multi-word exact-response prompt.
- The unfiltered `bun test` suite includes long-running/API-dependent tests and can hang without output. Prefer bounded, explicit test files.
- `bun run typecheck:bridge` exposes the legacy macOS bridge's existing type debt. Do not make unverified networking changes merely to silence it on Windows.

## Gotchas

- `--probe --json` can include raw credential values. Do not share its output or commit it.
- Anthropic-compatible transient 429s retry twice, then open a short circuit. The first automatic retry while the circuit is open becomes a surfaced HTTP 400 so Claude Code stops an infinite silent retry loop.
- Preserve CRLF normalization on the complete Anthropic SSE buffer. Normalizing only each incoming chunk misses `\r` / `\n` split across chunk boundaries.
- MiniMax M3 is catalogued at a 1,000,000-token context window. Claudish tracks and displays that limit but does not compact messages; Claude Code owns `/compact` and automatic compaction.
- Treat the Claudish context percentage as an estimate. `TokenTracker` keeps cumulative session output, so the status line can be conservative after compaction or multiple internal requests.
- `backup/pre-revival-20260718` contains the complete pre-v7.15 fork state and MiniMax M3 work at commit `0823846`.
- Do not add `.claude/settings.json` from upstream without explicit approval; the upstream file enables multiple plugins and changes security posture.

## Changelog

### 2026-12-06 — Patch Fast URI and Undici in the Windows CLI

- Pin Fast URI 3.1.7 for the SDK/Ajv path and raise the direct Undici floor to 7.30.1. The CLI build embeds Fast URI and resolves Undici at runtime.
- Verified both real import paths, rebuilt the CLI, and passed offline launcher checks. Preserve the original affected stores, junctions, manifests and bundle for rollback. Receipt: `C:/Users/User/docs/security-remediation/20261206-critical-high/claudish-fast-uri-undici-cutover-v1.json`.

### 2026-12-06 — Apply shell-quote 1.9.0 to the linked Windows CLI

- Adopt shell-quote 1.9.0 from the integrity-pinned registry artifact and verify the existing React DevTools resolution. The active CLI imports its OpenTUI dependency externally. Preserve the existing bundle and launcher.
- Verify the linked version/help and ordinary quoting, retain the 1.8.4 store and original junctions for rollback, and preserve all unrelated dependency files. Evidence: `C:/Users/User/docs/security-remediation/20261206-critical-high/claudish-shell-quote-high-cutover-v1.json`.

### 2026-12-03 — Adopt the dependency patch in the Windows launcher

- Activated `3b703ba` in the linked checkout. Frozen Bun install with lifecycle scripts disabled and CLI-only build produced the active bundle. Verified Express resolves proxy-addr 2.0.8 and React DevTools resolves shell-quote 1.8.4.
- Preserved the original launcher, bridge output and unrelated dependency files and CLI assets. Both offline launcher checks passed. The verified original dependency and CLI trees are retained for rollback. Evidence: `C:/Users/User/docs/security-remediation/20261202-critical/claudish-runtime-cutover-v2.json`.

### 2026-12-02 — Patch proxy-addr and shell-quote

- Override proxy-addr 2.0.8 for Express and shell-quote 1.8.4 for React DevTools in Bun. Other dependency lock resolutions are preserved.
- Frozen install, CLI typecheck, CLI and bridge builds, and benign transitive package checks passed. The existing installed launcher needs a separate approved adoption step.

### 2026-07-18 — v7.15 revival and Windows hardening

- Synced the fork from its old v6 lineage to upstream Claudish v7.15.0 while preserving the previous tree on a pushed backup branch.
- Upgraded the global daily-use install to the patched local v7.15 build.
- Fixed native Claude Code discovery and permanently configured `CLAUDE_PATH`, restoring Windows multi-word prompts.
- Repaired Bun command resolution, ignored/removed stale `.bun-build` output, and made CLI plus bridge build scripts cross-platform.
- Restored Windows CRLF-safe Anthropic SSE parsing and retained cache-token accounting.
- Added a bounded 429 circuit breaker for MiniMax/Kimi/Z.AI transports with regression coverage.
- Kept the active CLI typecheck clean and separated the legacy macOS bridge typecheck.
- Replaced the obsolete README dual-accounting claim with the current context ownership and MiniMax M3 1M behavior.
