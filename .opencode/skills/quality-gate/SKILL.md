---
name: quality-gate
description: Use before merging a task to dev. Defines the hard gate that must pass (fmt, clippy, test, doc) and how to interpret its result. References docs/developer.md for the exact commands.
---

# Quality Gate

The hard gate a task must pass before merging. It has exactly two terminal
states: **PASS** or **BLOCKED**. There is no "pass with exceptions".

## What the gate is

The gate is the combination of format, lint, tests, and doc build. The exact
commands live in `docs/developer.md`; this skill defines only the gate semantics.

- **Format** — `cargo fmt --all --check`.
- **Lint** — `cargo clippy --all-targets --all-features --locked -- -D warnings`.
- **Tests** — `cargo test --all-features --locked`.
- **Docs** — `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked`.

The CI workflow (`.github/workflows/ci.yml`) is the source of truth for what the
gate runs in CI; this skill only defines the gate semantics.

## Procedure

1. Run the checks above (commands in `docs/developer.md`). All must succeed.
2. Interpret the result:
   - All clean → **PASS**. Proceed to merge (see `git-workflow`).
   - Any failure → **BLOCKED**.

## On BLOCKED

- STOP. Do not merge. Do not mark the task done.
- Do **not** assess whether a failure is pre-existing or unrelated to your
  changes — fix it regardless.
- Do **not** weaken a test, add `#[allow]`/ignore, or skip a check to make it green
  (see the Blocked Work Protocol in the `subtask-cycle` skill).
- Fix every failure and re-run until **PASS**.
