# rag-wiki

Narrow-domain, guideline-gated Q&A on a pre-compiled wiki. Not a chatbot. Not generic RAG.
Read `idea.md` first.

## Core pattern

retrieve → generate → verify → gate

Verification fail = escalate or "I don't know". Never pass a failed answer through.

## Stack

Ruby on Rails. Rails conventions over custom abstractions. Prefer built-in ActiveRecord, ActionMailer, ActiveJob before reaching for gems. New gem = justify it.

## Build rules

- One micro-wiki, one domain. No cross-domain bleed.
- No abstraction before second use.
- Every retrieval step is logged. Silent failures are bugs.
- Writeback is not optional. Human-resolved escalations go back to wiki.
- Run eval set before marking any task done. No ratchet regression.

## Hard limits

- Do not generate wiki content from model memory — ingested sources only.
- Do not merge a change that drops ratchet score.
