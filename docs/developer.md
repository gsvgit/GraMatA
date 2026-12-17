# Developer Guide

The single source of truth for **how to build, verify, and document** this
project. Skills under `.opencode/skills/` are thin pointers to this page and to
the CI workflow — they do not restate the commands here.

## Prerequisites

- **Rust stable toolchain** (see `rust-toolchain.toml`) with `rustfmt` and
  `clippy` components.
- Cargo (ships with Rust).

## Build / check

```sh
cargo fmt --all --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked
```

`cargo test` runs unit/integration/doc tests. There is no separate test runner
beyond Cargo. Use `--locked` (the lockfile is committed for this binary).

## Run

```sh
cargo run --locked
```

## Documentation (rustdoc)

```sh
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked
```

API docs are rendered from `///`/`//!` comments in the `.rs` sources. Comments
are the documentation: write them in the source, not in a separate file. Output
lands in `target/doc/` (git-ignored).

## Clean

```sh
cargo clean
```

## Contribution guidelines

The branching model and commit format. The operational procedure (validation,
merge steps) lives in the `git-workflow` skill; this section is the single
source of truth for the *model*.

### Branching model

- `main` — the release branch. Protected. Only receives merges from `dev` via
  pull request.
- `dev` — the integration branch. Feature branches are created from `dev` and
  merged back into `dev`.
- `feature/<task-id>-<short-description>` — one per task. A task is done when
  its subtask commits are on `dev`.

### Commit message format

Conventional Commits, with **exactly one** subtask identifier in the scope:

```
<type>(<task-id>-S<n>): <imperative summary>

<detailed body: why the change was required>
```

- `<type>` ∈ `feat | fix | refactor | docs | test | chore`.
- `<task-id>` is the GitHub issue number; `S<n>` is the atomic subtask id from
  `tasks/detailed_plan.md`.
- One commit per completed atomic subtask. Ranges, lists, or multiple
  subtask ids in one commit are forbidden — split the changes.

### Issue-closing keywords

Every completed task carries `Closes #<task-id>` (its own issue) as a
standalone line in the **last subtask's commit**, plus one keyword per linked
issue it fully resolves (`Fixes #N` for defects, `Closes #N` otherwise). A
task that only partially addresses a linked issue uses a bare `#N` reference
(no keyword).

### Dependabot

`.github/dependabot.yml` is the source of truth for the settings (GitHub Actions
and Cargo updates). Bot PRs do not use the task/subtask commit model; squash-merge
after CI is green.

## CI as source of truth

`.github/workflows/ci.yml` is the source of truth for what the quality gate runs
in CI (fmt, clippy, test, doc across Linux/macOS/Windows). If a command here and
the workflow disagree, the workflow wins for CI behavior; keep them in sync. See
the `quality-gate` skill for the gate's semantics (PASS / BLOCKED).
