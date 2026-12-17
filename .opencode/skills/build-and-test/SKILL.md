---
name: build-and-test
description: Use when building/checking the project. The verification surface is the Cargo checks: fmt, clippy, tests, and rustdoc. Thin pointer to docs/developer.md for exact commands; keeps agent notes.
---

# Build and test

What the checks are and the exact commands live in `docs/developer.md` and the
CI workflow (`.github/workflows/ci.yml`). Read those before running anything.
This skill keeps only the project-specific notes.

## The checks

- **`cargo fmt --all --check`** — formatting (no diff).
- **`cargo clippy --all-targets --all-features --locked -- -D warnings`** —
  lint; warnings are errors.
- **`cargo test --all-features --locked`** — unit/integration/doc tests.
- **`RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked`**
  — rustdoc builds and doc warnings fail.

Run the narrowest check that gives signal while iterating, but the full set must
be green before commit/merge (see `quality-gate`).

## Notes

- Use `--locked` (lockfile is committed for this binary).
- Run commands from the workspace root.
- If a check fails due to a missing toolchain component, install it via
  `rustup`/`rust-toolchain.toml` — do not weaken the check.
- The CI workflow is the source of truth for CI behavior; keep local commands in
  sync with it.
