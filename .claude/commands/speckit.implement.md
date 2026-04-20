---
description: Execute all tasks in tasks.md phase by phase. Marks tasks complete as it goes.
---

## Input
$ARGUMENTS — optional starting phase or task ID

## Steps

1. Load feature directory from `.specify/feature.json`. Read tasks.md, plan.md, data-model.md (if exists), contracts/ (if exists).

2. **Verify prerequisites**: constitution.md exists, spec.md exists, plan.md exists, tasks.md exists. Abort with instruction if any missing.

3. **Parse tasks.md**: extract phases, task IDs, descriptions, file paths, `[P]` markers, dependencies.

4. **Execute phase by phase**:
   - Complete each phase before the next
   - Run `[P]` tasks in parallel (different files, no deps)
   - Sequential tasks run in order
   - After each task: mark `[ ]` → `[x]` in tasks.md
   - After each phase: report progress, pause for validation if phase is a checkpoint

5. **On failure**: halt non-parallel task chain, report error with context, suggest fix. Do not silently skip.

6. **After implementation complete**: run `bundle exec rspec` (or applicable test command), report pass/fail against ratchet baseline from `.specify/memory/constitution.md`.

7. **Report**: tasks completed, tests passing, any outstanding items.

## Rules
- Mark tasks [x] immediately after completion — do not batch
- Never skip a phase to work around a failure — fix the failure
- Ratchet eval must pass before marking feature done (constitution requirement)
