---
name: build-rustdoc
description: Use when rendering/checking Rust API documentation. Thin pointer to docs/developer.md for the exact command; keeps agent notes.
---

# Build rustdoc

The exact command lives in `docs/developer.md` and CI (`.github/workflows/ci.yml`).
This skill keeps only agent-specific notes.

## Notes

- **Rustdoc is built from code.** Public API docs come from `///`/`//!` in
  `.rs` sources. If docs are missing or wrong, fix the source — do not create a
  parallel doc page.
- **Warnings fail the check.** Run with `RUSTDOCFLAGS="-D warnings"` as in CI.
- **Output is build artifact** under `target/doc/` (git-ignored). Do not commit it.
- After adding/renaming modules or public items, confirm the rendered docs build
  cleanly.
