---
description: Run unit or integration tests
agent: supervisor
---

# Arguments
$1: The type of test ("unit", "int", or empty for all)

# Instructions
If $1 is "unit" or empty:
    Run `cargo test --lib` (Unit Tests).
    Ensure `mockall` is used correctly for Traits.

If $1 is "int":
    Run `cargo test --test '*'` (Integration Tests).
    Remind the user that Docker/Qdrant must be running.

If any test fails, analyze the failure and propose a fix.