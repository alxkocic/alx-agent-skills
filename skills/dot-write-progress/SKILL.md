---
name: dot-write-progress
description: Write a session progress report to .files/progress/. Use when the user asks to log work, summarize what changed, record test results, capture remaining TODOs, or preserve progress before stopping.
---

# Write Progress Report

Write a progress report for the current session.

## Output Location

1. If `.files/progress/` exists, save there.
2. If `.files/` does not exist, initialize it first.
3. Before creating a new file, scan existing files in `.files/progress/`. Check filenames and L0 headers for similar topics. If a closely related document exists, ask the user whether to update it or create a new one. Progress reports are typically unique per session, so this will rarely trigger.

## Filename Format

`YYMMDD-HHMM_<short-kebab-description>.md`

Get the current local time using `date +"%y%m%d-%H%M"` or the local platform equivalent. The description should be a short kebab-case summary of the main topic, for example `s3-package-repository-plugin`, `fix-cache-invalidation`, or `chocolatey-packaging`.

If the user provided a description, use it. Otherwise, infer a description from the session context.

## Document Structure

```markdown
<!-- L0: <one-line summary of what was accomplished this session> -->
# <Title> - Progress Report

**Date:** <ISO 8601 local timestamp>
**Branch:** <current git branch>

## What was done

Summarize the work completed in this session. Group by logical units, such as features, fixes, or scripts. Include file paths.

## What was tested

List specific tests that were run and their results.

## Files created/modified

Table of files with their status, such as Created, Modified, or Deleted.

## Known issues / TODO

Bullet list of known problems, edge cases, or deferred work.

## Remaining roadmap

If applicable, show the overall roadmap with completed items struck through.

## How to reproduce

Code block with the exact commands to reproduce the test or verify the work.
```

## Rules

- The first line must be an `<!-- L0: ... -->` comment summarizing the document. Max about 80 characters, no period.
- Be factual and concise. No filler.
- Include exact commands, paths, and error messages where relevant.
- Do not include the full plan document content. Reference it by path if needed.
- Use the current git branch name from `git branch --show-current`.
- After writing the progress report, extract notable decisions, blockers, and lessons from the report. Append them as observations to `.files/observations.md`, one line each, using `- YYYY-MM-DD [tag]: text` format. Skip items already recorded there.
