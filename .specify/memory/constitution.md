# rag-wiki Constitution

## Core Principles

### I. Rails-First
Ruby on Rails conventions over custom abstractions. Use ActiveRecord, ActionMailer, ActiveJob before reaching for any gem. Every new gem requires written justification. No reinventing what Rails already provides.

### II. Retrieve-Generate-Verify-Gate
Every query pipeline MUST traverse all four stages in order: (1) retrieval from compiled wiki pages, (2) generation from retrieved pages only, (3) verification against operational-schema, (4) gate decision (pass / escalate / refuse). Skipping any stage is a defect, not a shortcut.

### III. Guideline-In-The-Loop
Every generated answer is verified against the domain operational-schema before delivery. A failed verification MUST escalate or return an honest "I don't know" — passing a failed answer through is never acceptable. Silent failures are bugs.

### IV. Ratchet Eval (Non-Negotiable)
Every micro-wiki has an eval set of gold-standard QA pairs written by domain experts. The eval set runs before any feature is marked done. A change that drops the ratchet score MUST NOT merge. New capability may be added; existing capability cannot regress.

### V. Micro-wiki Isolation
One micro-wiki per domain. No cross-domain bleed. Each micro-wiki owns its own wiki tree, operational-schema (LLMs.txt or schema.yaml), eval set, and escalation rules. A change in one micro-wiki cannot affect another's correctness or score.

### VI. Writeback Mandatory
Human-resolved escalations MUST be written back to the correct micro-wiki page. Writeback includes provenance metadata (source, resolver, date). A system that accepts escalations but does not write back is incomplete by definition. Writeback path is not optional — it is part of the feature contract.

## Observability
Every retrieval step is logged with page identifiers and relevance scores. Every verification decision (pass / fail / escalate / refuse) is logged with its reason code. Silent failures are bugs. Logging is required for any change to be considered shippable.

## Source Integrity
Wiki content is generated ONLY from ingested sources — never from model memory. The model reasons over ingested pages; it does not contribute new factual claims. Any wiki page without a traceable source is invalid.

## Escalation as a Feature
Escalation is not a failure mode — it is a first-class feature. The three escalation types (scope refusal, uncertainty escalation, red-line refusal) are all correct behaviors. A system that never escalates is probably wrong. Escalation rate is a tracked metric.

## Governance
This constitution supersedes all other guidance in the repository. Amendments require documented rationale and version increment. All PRs must demonstrate constitution compliance before merge. Complexity must be justified against the principles above.

**Version**: 1.0.0 | **Ratified**: 2026-04-20 | **Last Amended**: 2026-04-20
