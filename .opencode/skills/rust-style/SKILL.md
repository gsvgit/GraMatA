---
name: rust-style
description: Use before committing to check Rust conventions. Enforced by rustfmt/clippy and review; pointer to docs/developer.md for commands.
---

# Rust style

Style is enforced by **tools** (`cargo fmt`, `cargo clippy -- -D warnings`) and
**review** (see `code-review`). The commands live in `docs/developer.md`.

## Conventions

- **Formatting.** `rustfmt` is authoritative; no manual formatting fights.
- **Lint-clean.** Clippy warnings are errors in CI. Fix the cause; do not add
  blanket `#[allow]`/suppression without a narrow, justified reason.
- **Naming.** Names express intent/contract. Modules/types `CamelCase`/`snake_case`
  per Rust conventions; avoid unclear abbreviations.
- **One responsibility per module.** Keep modules focused; split when concerns mix
  (see `add-module`).
- **Layering.** Dependencies point downward only, per `docs/design.md`. No
  cyclic or upward deps.
- **Errors/panics.** Handle errors explicitly; do not `unwrap()`/`expect()` in
  library/core paths without an invariant documented at the call site.
- **Unsafe.** Avoid `unsafe`; if unavoidable, isolate it and document the
  invariant it relies on.
- **Docs/comments.** `///`/`//!` document public behavior and invariants (the
  why/contract). No commented-out dead code. Do not add trivial comments.
- **Imports/API.** Import only what is used; keep public surface minimal and
  intentional.

## Pre-commit

Run `cargo fmt --all --check` and `cargo clippy --all-targets --all-features
--locked -- -D warnings` (and the rest of the gate per `quality-gate`).
