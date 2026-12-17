# Design

The **what** and **why** of the project. This page holds design decisions and
non-trivial constraints that cannot be reconstructed from the source. It is the
north star that the `add-module` skill and the planning phase align to.

## What we are building

GraMatA (early stage). Current deliverable is a small Rust binary
(`src/main.rs`).

## Target module layout

This is the intended shape of `src/`. It is a target, not a mandate — the
planning phase decides the exact decomposition per task. Keep the dependency
direction acyclic and pointing downward:

```
src/
├── main.rs        # entrypoint / CLI wiring (thin)
├── lib.rs         # library root (when logic grows beyond main)
└── <module>.rs    # focused modules with a single responsibility
```

Rules of thumb:

- **Keep I/O at the edges.** `main` handles args/IO; core logic lives in
  testable modules.
- **One concern per module.** Split when a module mixes responsibilities.
- **Names are the API.** Public items are named for their contract, not a local
  call site.
- **No cycles / downward deps.** Lower layers do not depend on higher ones.

## Standing design decisions

Record decisions here as they are made, so they survive the session that made
them. Format: a short title, the decision, and the *why*.

- **Rust stable + Cargo.** Rust stable toolchain (see `rust-toolchain.toml`),
  built/tested with Cargo. CI enforces fmt/clippy/tests/doc on Linux/macOS/Windows.
- **Binary-first, lib when needed.** Start as a binary; extract `lib.rs` modules
  as logic grows so core behavior is unit-testable.
- **Green checks are verification.** `fmt`/`clippy -D warnings`/`test`/`doc -D warnings`
  passing is the definition of done (see `docs/developer.md` and CI).

## Open questions

- Problem domain and CLI/API shape (to be defined by the first real tasks).
- Module boundaries once functionality is specified.

These are to be resolved in planning, not assumed here.
