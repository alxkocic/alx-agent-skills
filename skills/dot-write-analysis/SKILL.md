---
name: dot-write-analysis
description: Write a research or evaluation report to .files/analysis/. Use when the user asks to analyze options, document findings, compare approaches, audit code, investigate a problem, or preserve evidence from exploration.
---

# Write Analysis Report

Write an analysis report for the current topic.

## Output Location

1. If `.files/analysis/` exists, save there.
2. If `.files/` does not exist, initialize it first.
3. Before creating a new file, scan existing files in `.files/analysis/`. Check filenames and L0 headers for similar topics. If a closely related document exists, ask the user whether to update it or create a new one.

## Filename Format

`YYMMDD-HHMM_<short-kebab-description>.md`

Get the current local time using `date +"%y%m%d-%H%M"` or the local platform equivalent. The description should be a short kebab-case summary of the main topic, for example `s3-performance-analysis`, `dependency-audit`, or `auth-flow-review`.

If the user provided a description, use it. Otherwise, infer a description from the session context.

## Document Structure

```markdown
<!-- L0: <one-line summary of what was analyzed and key conclusion> -->
# <Title>

**Date:** <ISO 8601 local timestamp>
**Branch:** <current git branch>

---

## Summary

Brief overview of what was analyzed and the key findings.

## Background

Context and motivation for the analysis. What prompted this investigation.

## Findings

Detailed findings organized by topic. Include evidence: code references, measurements, examples, or comparisons.

## Recommendations

Actionable recommendations based on the findings. Prioritize if there are multiple.

## References

Links to relevant files, documentation, or external resources consulted.
```

## Rules

- The first line must be an `<!-- L0: ... -->` comment summarizing the document. Max about 80 characters, no period.
- Be factual and concise. No filler.
- Include exact file paths, function names, measurements, and evidence where relevant.
- Use portable paths for file references. For files inside the working repo, use repo-relative paths, for example `src/foo.py:42`. For files in other repos, use repo-qualified paths or remote URLs, for example `MHTech/DNA src/dna/Writer.cpp:51` or a GitHub link. Never embed absolute filesystem paths like `D:\...` or `/Users/...`.
- Reference the current git branch from `git branch --show-current`.
- Analysis is read-only research. It does not prescribe implementation steps. For that, use a plan document.
- Do not duplicate progress reports. The analysis describes findings, not session work.
