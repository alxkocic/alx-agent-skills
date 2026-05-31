---
name: dot-reflect
description: Review recent .files documents and update .files/reflection.md with the current project state. Use when the user asks to reflect on project notes, summarize recent work, consolidate observations, or capture current decisions and open items.
---

# Reflect on Project Notes

Review recent project documents and update the project reflection.

## Process

1. Read `.files/observations.md` if it exists.
2. Scan L0 headers, first line, of all files in `analysis/`, `plans/`, and `progress/` to identify recent and relevant documents.
3. Read documents that appear relevant based on L0 headers.
4. Write or rewrite `.files/reflection.md` with the current project state.
5. If observations exceed 50 entries, ask the user whether to archive entries older than 30 days. If approved, move them to `archive/observations-YYMMDD.md`, using the current date as suffix, and update `archive/index.md`.

## reflection.md Format

```markdown
<!-- L0: current project state as of YYYY-MM-DD -->
# Project Reflection

**Updated:** <ISO 8601 local timestamp>

## Current state

What's actively being worked on, recent decisions, open questions.

## Key decisions

Important decisions made recently, with brief rationale.

## Open items

Things that need attention, unresolved blockers, next steps.
```

## observations.md Format

If `observations.md` does not exist, create it:

```markdown
<!-- L0: append-only log of project observations -->
# Observations

- YYYY-MM-DD [tag]: observation text
```

Tags are freeform, for example `[decision]`, `[blocker]`, `[lesson]`, `[idea]`, or `[risk]`.

## Rules

- Be factual and concise. No filler.
- The reflection should be short enough to read in under a minute.
- Do not duplicate content from existing documents. Summarize and reference by filename.
- Rewrite `reflection.md` entirely each time. It reflects the current state, not history.
- Never delete observations. Old observations are archived, not removed.
