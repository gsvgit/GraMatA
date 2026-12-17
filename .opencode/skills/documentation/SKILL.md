---
name: documentation
description: Use when determining which docs to update for a source change. Maps source changes to required documentation actions and defines documentation completeness verification. The single source of truth for doc conventions in this project.
---

# Documentation

Documentation in this project is **rustdoc/comments in `.rs` sources** plus the
prose pages under `docs/`. `cargo doc` renders the API docs; there is no separate
hand-maintained API-reference tree. This skill is the single source of truth for
what docs to update when source changes.

## Mapping: source change -> doc action

| Source change | Required doc action |
|---|---|
| New public item (fn/type/trait/module) | Add `///`/`//!` doc stating purpose, contract/invariants, errors/panics as relevant, and a small example when useful |
| Changed public behavior/signature | Update its doc comment and any examples |
| New module | Add a `//!` module doc stating responsibility and key design decisions (and its place per `docs/design.md`) |
| Removed/renamed API | Update every doc and `docs/` page that references it |
| New architecture-related design decision | Document it in the code (module/item doc) and record in `docs/design.md` when it is a standing decision |
| New non-architecture (build/process) design decision | Record it in `docs/design.md` under "Standing design decisions" |
| Architecture change | Update the target layout in `docs/design.md` and affected module docs |

## Comment conventions

- Use `///` for items and `//!` for modules/crates; keep them factual (what/why/contract).
- State invariants/contracts and error/panic conditions, not just the type.
- Keep examples small and verifiable (doctests where appropriate).
- Do not duplicate facts that are obvious from the signature; do not add trivial comments.

## Completeness verification

A documentation update is complete when:

- [ ] At least one comment/doc (`.rs` or `docs/`) was created or updated for the change.
- [ ] Every new/changed public item has an accurate doc comment stating its contract.
- [ ] Any new standing decision is recorded in `docs/design.md` (and in code where realized).
- [ ] `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked` succeeds.

To build/check docs, see the `build-rustdoc` skill.
