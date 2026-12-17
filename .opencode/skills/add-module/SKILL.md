---
name: add-module
description: Use when adding a new Rust module or public API to the codebase. Covers placement, wiring, conventions, layering, tests, and docs.
---

# Add a module

A "module" is a new `.rs` module/file (or a focused public API addition) in the
codebase.

## Where it goes

Place code per the target layout in `docs/design.md`. Current state is a small
binary (`src/main.rs`); as it grows, factor logic into `src/lib.rs` and focused
`src/<module>.rs` modules. If the right home is unclear or the layout needs to
change, record the decision in `docs/design.md` (see `documentation`) before
creating the file.

## Wiring

1. Create the `.rs` file and declare it (`mod <name>;` / `pub mod <name>;`) in
   its parent (`main.rs` or `lib.rs`) as appropriate.
2. Keep visibility minimal (`pub(crate)`/private unless part of the intended API).
3. `cargo build` / `cargo test` must succeed.

## Module conventions

Each new module must:

1. Have a clear single responsibility (state it in a `//!` module doc when
   non-obvious), including any architecture-related design decision so the code
   and rustdoc are self-contained (see `documentation`).
2. Depend only on **lower** layers (respect dependency direction in
   `docs/design.md`); no cycles.
3. Expose names that express the **contract**, not a local implementation detail.
4. Carry rustdoc/comments on public items stating invariants/contracts and errors
   where relevant (see `documentation`).
5. Have tests where they add value (unit tests in-module or integration tests).

## Reuse first

Before writing the module, run the `reuse-before-coding` skill's checklist. If a
close match exists, generalize and reuse it rather than duplicating. Record what
is reused in the subtask's **Code** section of `tasks/detailed_plan.md`.

## Verify

Run the checks in `docs/developer.md` / `build-and-test` (fmt, clippy, test,
doc). All must be clean.
