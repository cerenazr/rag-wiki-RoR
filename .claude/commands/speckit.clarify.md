---
description: Ask up to 5 targeted clarification questions for the current spec, encode answers back into spec.md.
---

## Input
$ARGUMENTS — optional focus area

## Steps

1. Load spec path from `.specify/feature.json`, read spec.md.

2. **Ambiguity scan** — check each category, mark Clear / Partial / Missing:
   - Functional scope & out-of-scope boundaries
   - User roles and permissions
   - Data entities, relationships, lifecycle
   - Non-functional: performance, security, availability
   - Edge cases and error handling
   - Integration dependencies

3. **Generate question queue** (max 5, highest-impact first). Only ask if the answer materially changes architecture, data model, security, or acceptance tests.

4. **Ask one question at a time**:
   - Show `**Recommended:** Option X — reasoning`
   - Present options as a markdown table
   - After answer: update spec immediately (append to `## Clarifications / ### Session YYYY-MM-DD`, apply to relevant section), save file

5. Stop when: all critical items resolved, user signals done, or 5 questions reached.

6. **Report**: questions asked, sections updated, coverage summary, suggested next command.

## Rules
- Never exceed 5 questions total
- Save spec after each accepted answer
- Replace vague adjectives with measurable criteria
- If no ambiguities found, say so and suggest proceeding
