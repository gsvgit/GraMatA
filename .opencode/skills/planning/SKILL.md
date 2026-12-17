---
name: planning
description: Use when planning tasks: creating global plans across multiple tasks, decomposing a task into atomic subtasks, or authoring new task descriptions. Covers multi-task planning, detailed plan format, atomic subtask requirements, and task authoring guidelines.
---

# Planning

## Multi-task Planning

When the user asks to work on a **set of tasks** (several task IDs), do NOT jump
directly into implementation. First create a high-level global plan in
`tasks/global_plan.md`.

The global plan must:

- List all tasks to be done with their IDs and brief descriptions.
- Identify dependencies between tasks (which must be done before which).
- Identify potential conflicts or overlapping changes (e.g., two tasks
  modifying the same module).
- Identify shared infrastructure (types, helpers, test utilities) that multiple
  tasks need. Create shared modules to avoid duplication across tasks.
- Identify existing reusable abstractions (modules, functions, traits) that
  new tasks should use rather than reinvent.
- **Reuse analysis**: load the `reuse-before-coding` skill and run the reuse
  checklist against existing code and documentation before creating new material.
- Align tasks with the target module layout in `docs/design.md`.
- Propose an execution order that minimizes rework and avoids conflicts.

After the global plan is created, proceed with the normal working loop: one
task at a time, feature branch per task, detailed plan in
`tasks/detailed_plan.md` for each.

## Detailed Plan (Atomic Subtasks)

`tasks/detailed_plan.md` MUST decompose the task into atomic subtasks. Each
subtask:

- Is small enough to complete in a single focused work session (typically
  30–90 minutes).
- Produces a **compilable, green increment** — after it, the quality checks for
  the touched code pass and no partial/`todo!()`/ignored/broken work is left
  uncommitted.
- Has a unique identifier (e.g., "S1", "S2") used in commit messages and plan
  tracking.

If a task is ambiguous or underspecified **during planning** (conflicting
requirements, unclear scope, missing constraints), do not guess. Ask the user
for clarification, then transfer the guidance to the task per the
`user-guidance-transfer` skill before proceeding with decomposition.

Before writing the detailed plan, load the `reuse-before-coding` skill and run
the reuse checklist: search existing documentation and code for definitions and
doc sections that can be reused or generalized. Record what is reused in each
subtask's **Code** section.

### Subtask Format

Each subtask in `tasks/detailed_plan.md` MUST include these four sections. **A
subtask with missing Code, Tests, or Docs sections is incomplete and must not
be executed.**

```
### SN: <title>

**Code:** <.rs files to create or modify, items to add>
**Tests:** <tests to add/update; "none — pure refactoring" if not applicable>
**Docs:** <rustdoc/comments/docs to write/update. Use the `documentation` skill to
         determine which docs are affected.>

**Spec:**
- <detailed implementation specification>
```

### Documentation Mapping

For the mapping of source changes to required doc actions, load the
`documentation` skill — it is the single source of truth. Use it when writing
the **Docs** section of each subtask.

### Granularity

If a subtask cannot be committed as a self-contained, green increment, it is too
large — split it further. The commit message format lives in the "Contribution
guidelines" section of `docs/developer.md`; the operational commit procedure
lives in the `git-workflow` skill.

### Bounded uncommitted work

Uncommitted work on a feature branch must never exceed one atomic subtask. If a
session is interrupted, the loss is bounded to that single subtask.

## Post-Implementation Design Notes

When a task hits a blocking technical or design limitation — partially
completed, with failing checks or remaining work — append a `## Design Notes`
section to `tasks/detailed_plan.md`. This serves as persistent design knowledge
for future task refinement. The section must be structured as follows:

```
## Design Notes (discovered during implementation)

### <Topic Title>

Design rationale, encodings, invariants — as confirmed by the user.

### <Failure Topic Title>

- Root causes with concrete examples
- What was attempted and why it didn't fully work
- Remaining work: concrete, actionable items
```

Requirements:

- Every limitation MUST be traceable to a concrete failure, a concrete
  function/module, and a concrete attempt.
- Never write vague descriptions like "some tests fail" — specify which test,
  which behavior is missing, and what was tried.
- Remaining work items must be actionable — not vague goals.
- If the user provided design guidance, record it verbatim in the
  `### <Topic>` section as the authoritative reference.

## Task Authoring Guidelines

When creating a new task issue (`gh issue create`, label `task`), follow these
rules (they apply to the issue body):

- **Specify the contract upfront.** If the task introduces an API, include the
  exact Rust signatures (types, params, return, errors) in the task description.
- **Keep tasks single-responsibility.** A task should do one thing. If it
  requires more than 5 sub-items or spans multiple unrelated concerns, split it
  into multiple tasks.
- **Specify compatibility requirements.** For any behavior change, state what
  existing behavior/tests must remain equivalent.
- **Specify generality.** If an API must be generic/reusable, state it
  explicitly.
- **Specify reuse expectations.** If the task builds on existing infrastructure,
  name the dependencies. This prevents reinvention.

## Task Completeness Verification

See the `subtask-cycle` skill — it is the single source of truth for verifying
task completion before a task is considered done.
