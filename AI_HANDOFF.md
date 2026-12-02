# AI Handoff

## Current state

- Branch / functional commit: `main` / `3b703ba`.
- Last agent: Codex
- Updated: 2026-12-03 HKT

The existing Windows npm junction points to the active patched CLI. Express
resolves proxy-addr 2.0.8 and React DevTools resolves shell-quote 1.8.4.
The linked bundle SHA-256 is
`0a75e1d850948c460489239034f9cc9bd4e62af946aa7fc72f57b0d522eda36a`.
Offline launcher `--version` and `--help` passed. The 80 prior tests were
reused. No bridge build, provider call or npm publication was performed.
The verified original trees for rollback are under
`C:/Users/User/AppData/Local/Temp/fix02-claudish-runtime-20261203/rollback-v4`.
The cutover receipt and rollback instructions are in
`C:/Users/User/docs/security-remediation/20261202-critical/claudish-runtime-cutover-v2.json`.

## Prior baseline

- Pushed pre-revival state to `backup/pre-revival-20260718` at `0823846`.
- Merged upstream v7.15.0 into `main`, excluding upstream `.claude/settings.json` because it auto-enabled plugins.
- Fixed Windows Claude/Bun launch paths, cross-platform builds, Anthropic SSE CRLF parsing, and 429 retry storms.
- Installed the patched local v7.15.0 package globally; daily launchers default to `mm@MiniMax-M3`.

## Verification

- `bun run typecheck`: pass (active CLI).
- `bun run build`: pass (CLI and macOS bridge bundles on Windows).
- Targeted Anthropic/MiniMax/error tests: 80 pass, 0 fail.
- Daily launcher multi-word prompt `Reply with exactly OK`: returned `OK`.

## Decisions / constraints

- Keep native `claude.exe` ahead of `claude.cmd` on Windows.
- The legacy macOS bridge still has pre-existing type errors exposed by `bun run typecheck:bridge`; it is outside the active Windows CLI path.
- Do not share raw `--probe --json` output and do not commit credentials.
- Do not reintroduce the upstream plugin-enabling `.claude/settings.json` without explicit approval.
- The Claudish context percentage can be conservative because session output is cumulative; it is not an enforced provider limit.

## Next handoff

- Preserve the rollback trees. SEC-03 has the scoped receipt for the two AVM cases. Normal daily use can resume.
