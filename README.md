# sn46-wire

The bytes on the miner proxy's hot path: the customer's request rewritten for a provider, and the
provider's answer cleaned on its way back. Pure: no I/O, no allocation per event.

- `rewrite::Rewrite` (`RewriteConfig`): the one rewrite of a request body for a provider, as a
  byte-range splice of the top-level object; members we keep keep their exact bytes.
- `clean::Cleaner` (`CleanConfig`): what a customer may see of a provider's event: the public
  model id, our id, vendor fields cut, as byte-range edits that never touch text inside strings.
- `stream::ProxyStream`: splitter, classifier and cleaner in one pass per event, with the same
  totals the router's tap keeps; `cut_at` ends a stream at the customer's output limit.
- `document::Assembler`: one `chat.completion` built from the cleaned stream, for a customer who
  asked without streaming.
- `sse` and `classify` are re-exported from `sn46-hop` (`v2-sn46-shared`), which the router reads
  with too.

## Build and test

```sh
cargo test
cargo +nightly fuzz run rewrite   # list the others: cargo +nightly fuzz list
```

`tests/fixtures/` holds captured provider answers. Full house checks:
`scripts/check-rust-quality.py --root <this clone>` from the v2 workspace.

Used by `sn46-miner-proxy` and `v2-sn46-providers`. Decisions: ADR 0004 (strict inside, easy for
customers), 0005 (one model, thinking off), 0013 (hop crate and stream).
