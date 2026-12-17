# AGENTS.md

GraMatA is a **Rust** project (Rust stable toolchain, Cargo build, MIT) in an
early stage.

This file is an **entrypoint / TOC only** — details live in the skills linked
below and in `docs/`.

## Start here

At the start of every session, load the `workflow-management` skill
(`.opencode/skills/workflow-management/SKILL.md`) first, before doing anything
else. It drives the loop: plan → feature branch → subtasks → review → quality
gate → merge, and points to the other workflow skills below.

## Main Principles

* **Documentation is about "What" and "Why". Skills are about "How".**
* This file is a short entry point for a fast, cold, error-free start.
* **Only one source of truth. No duplicates.** Each thing — in code, issues,
  PR descriptions, and docs — is described exactly once. Use generalization,
  cross-references, and links to avoid duplication. Find what you can to reuse
  before creating something new.
* **Source-of-truth hierarchy: code, scripts, CI configs > docs.** If a fact
  can be extracted from the sources, scripts, or CI configs, it is not
  duplicated in docs. Docs hold only what cannot be unambiguously reconstructed
  from code: design decisions, non-trivial constraints. Skills stay thin
  pointers to docs, code, or CI — they never re-describe them.
* **Green checks are the unit of verification.** A change is verified only when
  `cargo fmt --all --check`, `cargo clippy --all-targets --all-features
  --locked -- -D warnings`, `cargo test --all-features --locked`, and
  `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features --locked`
  pass. No ignored/disabled test or `#[allow]`/suppression is a substitute.
* **The code is the source of behavior.** The `.rs` sources define behavior;
  `md` files are for development documentation only (design decisions,
  constraints, how-to). Architecture-related design decisions are documented in
  code comments / module docs and in `docs/design.md` so the code and rendered
  rustdoc are understandable without external explanation (see the `rust-style`,
  `documentation`, and `add-module` skills).
* **Tools, not instructions.** If an existing tool does the job, run the tool.
  No long manual procedures for regular tasks. If a regular task has no tool,
  the tool must be installed and configured appropriately.
* **Always learn, never forget** — encode patterns before the session ends.
* **Issues, pull requests, and their comments are a knowledge base.** Log
  task-related findings in the descriptions or comments of the respective
  issues/PRs. When facing a problem, first check whether a similar problem was
  already solved or described.

## Module layout

The target layout and standing design decisions live in
[`docs/design.md`](docs/design.md) — the single source of truth for the
architecture. Current state: a small binary (`src/main.rs`). As it grows,
split into focused modules (`src/lib.rs` / `src/<module>.rs`) with an acyclic
dependency direction; keep I/O at the edges and core logic testable.

## Skills

### Domain

| Skill | When to use |
|---|---|
| `.opencode/skills/build-and-test` | Building/checking the project (fmt, clippy, test, doc) |
| `.opencode/skills/add-module` | Adding a new Rust module/API to the codebase |
| `.opencode/skills/build-rustdoc` | Rendering rustdoc documentation |
| `.opencode/skills/rust-style` | Rust conventions before commit |

### Workflow / process

| Skill | When to use |
|---|---|
| `.opencode/skills/workflow-management` | Driving the overall task loop |
| `.opencode/skills/planning` | Global plans, atomic subtasks, task authoring |
| `.opencode/skills/subtask-cycle` | Executing one atomic subtask |
| `.opencode/skills/git-workflow` | Branching, commits, merging |
| `.opencode/skills/reuse-before-coding` | Finding existing code/docs to reuse, not duplicate |
| `.opencode/skills/user-guidance-transfer` | Recording user guidance verbatim |
| `.opencode/skills/documentation` | Mapping source changes to doc updates |
| `.opencode/skills/quality-gate` | The pre-merge gate that must pass |
| `.opencode/skills/code-review` | Whole-repo review before merge |
| `.opencode/skills/release` | Cutting a version |

Contribution templates (tasks, bugs, features) live under `.github/` and are
the source of truth for the required fields.
