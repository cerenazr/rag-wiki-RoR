---
description: Create a new feature spec from a natural language description. Output: specs/NNN-slug/spec.md
---

## Input
$ARGUMENTS — feature description (required)

## Steps

1. **Slug**: Extract 2-4 word slug from description (e.g. "wiki-ingestion", "query-pipeline").

2. **Directory**: Scan `specs/` for existing NNN prefixes, pick next (001, 002…). Create `specs/NNN-slug/`.

3. **Write spec.md**: Use `.specify/templates/spec-template.md` structure. Fill every section from the description:
   - User Stories with priorities (P1=MVP, P2, P3…), each independently testable
   - Acceptance scenarios (Given/When/Then)
   - Functional Requirements (FR-NNN, testable, no tech stack)
   - Success Criteria (measurable, technology-agnostic)
   - Assumptions

4. **Clarifications**: Mark ambiguities as `[NEEDS CLARIFICATION: question]`. Max 3. Present as a table with options and recommendation. Wait for answers, then update spec.

5. **Save state**: Write `{"feature_directory": "specs/NNN-slug"}` to `.specify/feature.json`.

6. **Report**: Output spec path and readiness for `/speckit.clarify` or `/speckit.plan`.

## Rules
- Focus on WHAT and WHY — no tech stack, no implementation details
- Every requirement must be testable
- Max 3 clarification markers; make informed guesses for the rest
