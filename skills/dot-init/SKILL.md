---
name: dot-init
description: Initialize the project-local .files directory convention. Use when the user asks to create project notes, set up .files, initialize analysis or progress folders, or when a dot-files write or organize workflow needs .files/ but it is missing.
---

# Initialize .files

Initialize the `.files/` directory at the project root.

## When to Run

- When any dot-files write or organize workflow detects `.files/` is missing.
- Manually when the user asks to initialize `.files/`.

## Process

1. Create `.files/` with all standard subdirectories:
   - `analysis/`
   - `archive/`
   - `archive/analysis/`
   - `archive/plans/`
   - `archive/progress/`
   - `plans/`
   - `progress/`
   - `resources/`
   - `scripts/`

2. Create `.files/observations.md`:

   ```markdown
   <!-- L0: append-only log of project observations -->
   # Observations
   ```

3. Create `.files/reflection.md`:

   ```markdown
   <!-- L0: current project state, rewritten by dot-reflect skill -->
   # Reflection
   ```

4. If the project is a git repository, check if `.files` or `.files/` is listed in `.gitignore`. If not, add `.files/` to `.gitignore`.

5. Print the created directory structure.

## Rules

- Do not overwrite existing files or directories.
- Do not create `.venv/`. That is managed by the user.
- If `.files/` already exists, skip creation and only fill in missing subdirectories.
