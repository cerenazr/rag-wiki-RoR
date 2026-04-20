---
description: Update the rag-wiki project constitution at .specify/memory/constitution.md.
---

## Input
$ARGUMENTS — principle changes or additions

## Steps

1. Read `.specify/memory/constitution.md`.

2. Apply changes from $ARGUMENTS. If empty, review for placeholder tokens and fill from repo context.

3. **Version bump**:
   - MAJOR: principle removed or redefined incompatibly
   - MINOR: new principle or section added
   - PATCH: wording clarification only

4. Update `Last Amended` date to today. Ensure no `[PLACEHOLDER]` tokens remain.

5. Verify: each principle is declarative and testable ("MUST" not "should"), dates are ISO format, no contradictions.

6. Write back to `.specify/memory/constitution.md`.

7. **Report**: version change, modified principles, suggested commit message.
