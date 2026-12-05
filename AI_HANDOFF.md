# AI Handoff

## Current state

- Branch `main`. The 6 December change extends the `3b703ba` dependency cutover. See Git HEAD for the current revision.
- Last agent: Codex
- Updated: 2026-12-06 HKT

The existing Windows npm junction points to the active patched CLI. Express
resolves proxy-addr 2.0.8 and React DevTools resolves shell-quote 1.9.0.
The current bundle embeds Fast URI 3.1.7 and resolves Undici 7.30.1 at
runtime. The normal import paths and offline launcher `--version` and
`--help` passed. Keep the latest rollback under
`C:/Users/User/AppData/Local/Temp/fix02-clauri06/rollback`. Exact bundle hash
and verification: `C:/Users/User/docs/security-remediation/20261206-critical-high/claudish-fast-uri-undici-cutover-v1.json`.
The verified original trees for rollback are under
`C:/Users/User/AppData/Local/Temp/fix02-claudish-runtime-20261203/rollback-v4`.
The cutover receipt and rollback instructions are in
`C:/Users/User/docs/security-remediation/20261202-critical/claudish-runtime-cutover-v2.json`.

The separate shell-quote cutover preserved the bundle at that checkpoint
and 17,916 unrelated dependency entries. Keep its rollback under
`C:/Users/User/AppData/Local/Temp/fix02-clh06/rollback`. Receipt:
`C:/Users/User/docs/security-remediation/20261206-critical-high/claudish-shell-quote-high-cutover-v1.json`.

The linked Windows CLI now bundles Hono 4.13.23 and MCP SDK 1.32.0.
Express resolves path-to-regexp 8.4.0. Frozen install, local route handling,
in-memory MCP handshake and offline launchers passed. The existing Node
adapter versions remain bound. The macOS bridge source pins Forge 1.4.4
and its synthetic certificate passed on Windows. The existing bridge
bundle was preserved. See `claudish-hono-sdk-forge-cutover-v1.json` in the
6 December remediation evidence, with rollback at
`C:/Users/User/AppData/Local/Temp/fix02-claudish-server-06/rollback`.

A second frozen lock cutover adopted both Brace Expansion, Picomatch and
WebSocket majors and JS YAML 3.15.2. Local parser checks and the actual
Windows React DevTools ws 7 link passed. The existing bridge bundle still
embeds old ws 8. Receipt `claudish-leaf-dependencies-cutover-v1.json`.

The linked Windows CLI and SDK now resolve Hono Node adapter 2.1.11.
Node 24 passed request, in-memory MCP, rebuilt bundle and offline launcher
checks. CLI and root manifests declare Node 20+ as the adapter requires.
The separate bridge package still resolves 1.19.6 and its bundle is
byte-identical. Evidence and rollback: `claudish-node-adapter-cutover-v1.json`.

## Prior baseline

- Pushed pre-revival state to `backup/pre-revival-20260718` at `0823846`.
- Merged upstream v7.15.0 into `main`, excluding upstream `.claude/settings.json` because it auto-enabled plugins.
- Fixed Windows Claude/Bun launch paths, cross-platform builds, Anthropic SSE CRLF parsing, and 429 retry storms.

## Verification

- `bun run typecheck`: pass (active CLI).
- `bun run build`: pass (CLI and macOS bridge bundles on Windows).
- Targeted Anthropic/MiniMax/error tests: 80 pass, 0 fail.

## Decisions / constraints

- Keep native `claude.exe` ahead of `claude.cmd` on Windows.
- The legacy macOS bridge still has pre-existing type errors exposed by `bun run typecheck:bridge`; it is outside the active Windows CLI path.
- Do not share raw `--probe --json` output and do not commit credentials.
- Do not reintroduce the upstream plugin-enabling `.claude/settings.json` without explicit approval.
- The Claudish context percentage can be conservative because session output is cumulative; it is not an enforced provider limit.

## Next handoff

- Preserve both rollback trees. Normal daily use can resume. Track other High cases through SEC-03-T007.
