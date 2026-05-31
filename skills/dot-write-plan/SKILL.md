---
name: dot-write-plan
description: Write an implementation plan to .files/plans/ with architecture, approach, files to modify, and verification. Use when the user asks to save a plan, document a proposed change, preserve planning work, or turn a design discussion into a plan.
---

# Write Plan Document

Write a plan document for the current task.

## Output Location

1. If `.files/plans/` exists, save there.
2. If `.files/` does not exist, initialize it first.
3. Before creating a new file, scan existing files in `.files/plans/`. Check filenames and L0 headers for similar topics. If a closely related document exists, ask the user whether to update it or create a new one.

## Filename Format

`YYMMDD-HHMM_<short-kebab-description>.md`

Get the current local time using `date +"%y%m%d-%H%M"` or the local platform equivalent. The description should be a short kebab-case summary of the main topic, for example `gui-file-porting-plan` or `shader-refactor-plan`.

If the user provided a description, use it. Otherwise, infer a description from the session context.

## Document Structure

```markdown
<!-- L0: <one-line summary of what this plan achieves> -->
# <Title>

**Branch:** <current git branch> (<repo names>)

---

## Goal

What this plan aims to achieve and why.

## Architecture

How the solution is structured. Include diagrams (ASCII) if helpful.

## Implementation

Step-by-step changes grouped by file or component. Include code snippets for key changes.

## Files to modify

Table of files with repo, action (Create / Modify / Delete), and summary.

## Verification

How to test that the implementation is correct.

## Known limitations

Any trade-offs, deferred work, or things explicitly not addressed.
```

## Rules

- The first line must be an `<!-- L0: ... -->` comment summarizing the document. Max about 80 characters, no period.
- Be factual and concise. No filler.
- Include exact file paths, function names, and code snippets where relevant.
- Use portable paths for file references. For files inside the working repo, use repo-relative paths, for example `src/foo.py:42`. For files in other repos, use repo-qualified paths or remote URLs, for example `MHTech/DNA src/dna/Writer.cpp:51` or a GitHub link. Never embed absolute filesystem paths like `D:\...` or `/Users/...`.
- Reference the current git branch from `git branch --show-current`.
- Do not duplicate the progress report. The plan describes what and how, the progress describes what was done.
