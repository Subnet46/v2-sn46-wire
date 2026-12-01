# sn46-wire

DRAFT: the bytes on the hot path: SSE events, usage, the one body rewrite, response cleaning.

Split out of `sn46-miner-proxy` with its history (ADR 0023); the services pin it by git revision.

Separate workspaces nested here: `fuzz/`, `reference/`.

Checks: `../../scripts/check-rust-quality.py --root <this clone>` from the v2 workspace (fmt, house rules, clippy, tests, canary build, nested builds). House style: sn46-shared's `STYLE.md`.
