---
description: Generate plan.md, data-model.md, research.md, and contracts/ from the current feature spec. Stack: Ruby on Rails + PostgreSQL + RSpec.
---

## Input
$ARGUMENTS — tech stack details or constraints (optional; default: Rails, PostgreSQL, RSpec)

## Steps

1. Load spec from `.specify/feature.json`. Read spec.md and `.specify/memory/constitution.md`.

2. **Constitution gate**: Verify spec against all MUST principles. ERROR if violation is unjustified.

3. **Phase 0 — Research** → `research.md`:
   - List unknowns from spec (mark NEEDS CLARIFICATION items)
   - For each: document Decision, Rationale, Alternatives considered
   - Rails-specific: identify gems needed (justify each), ActiveRecord patterns, migration strategy

4. **Phase 1 — Design** → write these files into the feature directory:
   - `plan.md`: tech stack, architecture, directory structure, Rails conventions used
   - `data-model.md`: ActiveRecord models, associations, validations, state machines
   - `contracts/`: API contracts or service interfaces (skip if purely internal)

5. **Re-check constitution** after design. Flag any new violations.

6. Update `.specify/feature.json` with plan path.

7. **Report**: feature directory, generated artifacts, any deferred decisions.

## Rules
- Default stack: Rails 8, PostgreSQL, RSpec, no custom abstractions over Rails built-ins
- Every gem must be justified against "could Rails do this natively?"
- ERROR on unresolved NEEDS CLARIFICATION that blocks design
