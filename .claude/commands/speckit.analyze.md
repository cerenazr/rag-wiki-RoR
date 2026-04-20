---
description: Read-only cross-artifact consistency check across spec.md, plan.md, tasks.md. Outputs findings table, no file modifications.
---

## Input
$ARGUMENTS — optional focus area

## Steps

1. Load feature directory from `.specify/feature.json`. Read spec.md, plan.md, tasks.md, `.specify/memory/constitution.md`.

2. **Build inventory**:
   - Requirements: all FR-NNN, SC-NNN items
   - Tasks: all TNNN items with file paths
   - Constitution: all MUST principles

3. **Detection passes**:
   - **Duplication**: near-duplicate requirements or tasks
   - **Ambiguity**: vague adjectives without metrics (fast, scalable, secure, intuitive)
   - **Coverage gaps**: requirements with zero tasks; tasks with no mapped requirement
   - **Constitution violations**: any MUST principle not reflected in plan or tasks
   - **Inconsistency**: terminology drift, conflicting requirements, entity present in plan but absent in spec

4. **Severity**:
   - CRITICAL: constitution MUST violated, core requirement with zero task coverage
   - HIGH: conflicting requirements, ambiguous security/performance attribute
   - MEDIUM: terminology drift, missing non-functional task
   - LOW: wording improvements, minor redundancy

5. **Output findings table**:
   ```
   | ID | Category | Severity | Location | Summary | Recommendation |
   ```
   Max 50 rows. Aggregate overflow.

6. **Coverage summary**: requirements covered vs. total, unmapped tasks list.

7. **Next actions**: if CRITICAL exists → must resolve before `/speckit.implement`. Otherwise list improvements.

## Rules
- NEVER modify any file
- Constitution violations are always CRITICAL
- Ask user before suggesting remediation edits
