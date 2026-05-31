---
name: dot-organize
description: Organize and clean up the project-local .files directory. Use when the user asks to tidy project notes, archive stale analysis or plans, fix .files naming conventions, categorize loose files, or review the .files structure.
---

# Organize .files

Organize the `.files/` directory at the project root.

Always present proposed changes and get user approval before moving or renaming anything.

## Directory Structure

```text
.files/
├── .venv/            # active virtual environment, do not touch
├── analysis/         # analysis reports and research (YYMMDD-HHMM_slug.md)
├── archive/          # archived documents, organized by category
│   ├── index.md      # auto-generated catalog of archived files
│   ├── analysis/     # archived analysis reports
│   ├── plans/        # archived plans
│   └── progress/     # archived progress reports
├── observations.md   # append-only log of dated observations
├── plans/            # planning documents for upcoming changes (YYMMDD-HHMM_slug.md)
├── progress/         # session progress logs (YYMMDD-HHMM_slug.md)
├── resources/        # reference material (PDFs, images, external docs)
├── scripts/          # one-off Python scripts and utilities
└── reflection.md     # current project state, rewritten by dot-reflect skill
```

## Rules

1. Date-time prefix on documents: all markdown files in `analysis/`, `plans/`, and `progress/` must be prefixed with `YYMMDD-HHMM_` using the file's creation or last-modified date, for example `260208-1330_versioning-analysis.md`.
2. Analysis documents, such as research, reports, and evaluations, go in `analysis/` with `YYMMDD-HHMM_slug.md` format.
3. Plan documents, such as design, architecture, and implementation plans for upcoming changes, go in `plans/` with `YYMMDD-HHMM_slug.md` format.
4. Progress files keep their existing `YYMMDD-HHMM_slug.md` format inside `progress/`.
5. Scripts, such as `.py`, `.ps1`, and `.sh` files, go in `scripts/`. After moving, search all `.files/**/*.md` files for references to the old path and update them.
6. Reference material, such as PDFs, images, and external documents not authored by us, go in `resources/`.
7. Stale documents are archived to `archive/<category>/`, for example `archive/analysis/`, `archive/plans/`, or `archive/progress/`, preserving the original `YYMMDD-HHMM_slug.md` name. Add the prefix if missing. A document is stale if it has been superseded by a newer version or is no longer relevant to active work. After archiving, update `archive/index.md` with a one-line entry including the reason.
8. Do not touch `.venv/` or `archive/` internals unless explicitly asked.
9. No files at `.files/` root except `observations.md` and `reflection.md`, which are convention files. Everything else goes into a subdirectory. If a file does not fit, categorize it or ask the user.
10. L0 headers: markdown files in `analysis/`, `plans/`, and `progress/` should have an `<!-- L0: ... -->` comment as their first line. If missing, flag it but do not auto-add it because the summary requires understanding the content.

## Procedure

1. Check if the project is a git repository. If it is, verify that `.files` or `.files/` is listed in `.gitignore`. If not, warn the user and offer to add it.
2. List all files and directories in `.files/`, excluding `.venv/`.
3. Categorize each item: current doc, stale doc, script, resource, progress, or unknown.
4. Present the proposed moves to the user for approval before executing.
5. After approval, execute moves, rename with date prefix where needed, and update all internal references.
6. If any files were archived, regenerate `archive/index.md` by scanning `archive/` subdirectories. Each entry is a relative link with a short reason for archival.
7. Show the final tree.
