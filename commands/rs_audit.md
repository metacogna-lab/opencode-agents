---
description: Safety and Architecture Audit
agent: supervisor
---

Scan `src/**/*.rs` for:
1.  Usage of `.unwrap()` or `.expect()`.
2.  `src/core` importing `axum`, `reqwest`, or `tokio` (unless feature-gated).
3.  `Arc<Mutex<>>` usage that could be replaced by Channels.

Report findings in a markdown table.