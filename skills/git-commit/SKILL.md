---
name: git-commit
description: Analyze current git changes and create a conventional commit. Use when the user asks to commit changes, write a commit message, stage and commit work, push after committing, split changes into commits, or suggest a branch name from the diff.
---

# Git Commit Helper

## Options

Before starting, inspect the user's full request for these standalone option words:

| Request option | Ask questions? | Push? |
|---|---|---|
| no option | Yes | No |
| `go` | No | No |
| `push` | Yes | Yes |
| `go push` | No | Yes |

- `go`: skip all clarifying questions and confirmations. Analyze the diff, pick the best commit type and message, stage the relevant files, and commit immediately. After committing, print the full commit message as the final output. Do not just say "Committed" or "Done". The user needs to see exactly what was committed.
- `push`: after committing, push the current branch to the remote. If the branch has no upstream, use `git push -u origin HEAD`.

Only treat `go` or `push` as active when the user includes the exact standalone word in the skill request, for example `/git-commit go`, `$git-commit go`, `use git-commit go push`, or `commit go push`. Do not infer `go` from phrases like "go ahead" or "looks good".

When neither option is present, follow the standard interactive workflow below.

## Overview

Analyze the diff, suggest a branch name and commit message, then ask the user for permission to execute. Never run `git commit`, `git add`, or `git push` without explicit user approval unless `go` is present. If the user approves, execute the commands directly.

## Conventional Commit Format

```text
<type>: <description>
```

For `feat` and `test` commits, a body is optional. Ask the user whether to include one before generating the final command. For `fix` and `chore` commits, use the subject line only, no body.

## Commit Types

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `test` | Add or update tests |
| `chore` | Maintenance or miscellaneous change |

## Subject Rules

- Complete the sentence: "If applied, this commit will..."
- Imperative present tense ("add" not "added")
- No period at the end
- Maximum 72 characters total, including type, colon, and space
- Be brief yet descriptive

## Breaking Changes

```text
feat!: remove deprecated endpoint

# or with footer
feat: allow config to extend other configs

BREAKING CHANGE: `extends` key behavior changed
```

## Branch Naming Convention

Branch names must use one of these prefixes followed by a descriptive kebab-case name:

- `feat-` for new features or enhancements
- `fix-` for bug fixes
- `test-` for adding missing tests
- `chore-` for maintenance, docs, or build changes

Examples:

- `feat-avatar-upload`
- `fix-null-pointer-login`
- `test-user-authentication`
- `chore-update-dependencies`

## Workflow

### 1. Analyze Changes

Run these three commands in parallel:

```bash
git status --porcelain
git diff --stat        # use --staged if files are already staged
git log --oneline -10
```

Use `--stat` output to understand scope before loading full diffs. Then:

- Small changeset, few files and low line count: fetch the full diff in one call.

  ```bash
  git diff            # or git diff --staged
  ```

- Large changeset, many files or high line count: fetch per-file diffs only for files relevant to understanding the commit intent. Do not load the full diff.

  ```bash
  git diff HEAD -- path/to/file
  ```

Use git commands to inspect source changes for commit intent.

Never suggest committing secrets such as `.env`, `credentials.json`, or private keys.

### 2. Ask Clarifying Questions If Needed

If the purpose of the changes is unclear from the diff alone, ask the user before proceeding. Do not guess at intent for ambiguous changes.

### 3. Suggest Options

Present suggestions for:

- Branch name, if on `main` or `master`, or if the user asks
- Commit type, one of `feat`, `fix`, `test`, or `chore`
- Commit message, subject line only for `fix` and `chore`; for `feat` and `test`, ask the user if a body should be included before producing the final command
- File grouping, if changes span multiple logical concerns

### 4. Ask Permission and Execute

First, print the proposed commit message as plain text so the user can read it. Then ask for permission. Once approved, execute directly.

```bash
# Stage files
git add path/to/file1 path/to/file2

# Commit, single line
git commit -m "feat: add avatar upload to user profile"

# Commit, multi-line
git commit -m "$(cat <<'EOF'
feat: add avatar upload to user profile

Enable users to upload and update profile avatars with
automatic resizing and format validation.
EOF
)"
```

## Best Practices

- One logical change per commit
- Present tense: "add" not "added"
- Imperative mood: "fix bug" not "fixes bug"
- Focus on what changed and why, not how
- Describe the logical change, not file-path or implementation details. For example, do not say "remove Linux dh_lights.ma" when the intent is "replace scene-file lights with JSON builder".
- Reference issues in footer: `Closes #123`, `Refs #456`
- Keep release notes user-focused, not technical

## Git Safety Protocol

- Ask for explicit approval before staging, committing, or pushing unless the user supplied the `go` option.
- NEVER update git config.
- NEVER run destructive commands such as `--force` or hard reset without explicit request.
- NEVER skip hooks with `--no-verify` unless the user asks.
- NEVER force push to `main` or `master`.
- If commit fails due to hooks, fix and create a new commit. Do not amend.
- NEVER add co-authorship or AI attribution lines, such as `Co-Authored-By`, to commits.
