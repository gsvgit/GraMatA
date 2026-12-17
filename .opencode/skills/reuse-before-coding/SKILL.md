---
name: reuse-before-coding
description: Use before creating any new code or documentation. Run this reuse checklist to find existing material to reuse or generalize instead of duplicating. Enforces the "one source of truth / no duplicates" principle.
---

# Reuse before coding

Before writing new code or docs, search for existing material and reuse or
generalize it. Duplicating an existing function, type, test, or doc section
violates the project's single-source-of-truth principle.

## Checklist

Run through these before creating new material:

- [ ] **Existing modules** — search `src/` for an existing type, function, or
      trait that already does (or nearly does) the job. Prefer generalizing the
      existing one over adding a near-copy.
- [ ] **Shared helpers** — check existing modules for utilities to reuse rather
      than re-implement locally.
- [ ] **Tests** — check existing tests for helpers/patterns to extend rather
      than duplicate.
- [ ] **Docs** — check `docs/` and existing rustdoc for a section to update
      rather than add a new page.

## Rules

- If a close match exists, **generalize it** rather than copy-paste.
- Respect the layering in `docs/design.md`: reuse flows downward, never upward.
- Record what is reused in each subtask's **Code** section of
  `tasks/detailed_plan.md`.
- When in doubt, prefer the existing abstraction; only create new material when
  no reasonable generalization is possible.
