---
description: Generate tasks.md with dependency-ordered, user-story-organized tasks from plan.md and spec.md.
---

## Input
$ARGUMENTS — optional scope or focus

## Steps

1. Load feature directory from `.specify/feature.json`. Read plan.md (required) and spec.md (required).

2. **Extract**: tech stack + file structure from plan.md; user stories with priorities (P1, P2…) from spec.md; entities from data-model.md; contracts from contracts/ (if present).

3. **Generate tasks.md** using `.specify/templates/tasks-template.md` structure:

   ```
   Phase 1: Setup        — project init, Rails new, gems, config
   Phase 2: Foundational — DB schema, base models, shared middleware
   Phase 3+: One phase per user story (P1 first)
   Final:    Polish      — cross-cutting, eval set wiring
   ```

4. **Task format** (strict):
   ```
   - [ ] TNNN [P?] [USN?] Description with exact file path
   ```
   - `[P]` = parallelizable (different files, no blocking dep)
   - `[USN]` = user story label (US1, US2…) for story phases only
   - Every task must have an exact file path

5. **Each user story phase** must include: goal, independent test criteria, implementation tasks in order (models → services → controllers → views/API).

6. **Report**: total task count, per-story count, parallel opportunities, MVP scope (P1 only).

## Rules
- Tests are optional — only include if spec requests TDD
- No cross-story dependencies that break independent testability
- Foundational phase MUST complete before any user story phase
