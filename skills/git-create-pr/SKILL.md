---
name: git-create-pr
description: Create or prepare a GitHub pull request from the current branch. Use when the user asks to open a PR, draft a PR description, push a branch for review, create a draft PR, add reviewers or labels, or summarize branch changes for a pull request.
---

# Create Pull Request

## Overview

Analyze the branch changes, draft a structured PR description, and create the PR via GitHub CLI. Never push or create the PR without explicit user approval.

## Workflow

### 1. Gather Context

Run these commands in parallel:

```bash
git status --porcelain
git branch --show-current
git log --oneline -1 origin/HEAD  # detect default branch
```

Determine the base branch, usually `main` or `master`. Then run in parallel:

```bash
git log --oneline <base>..HEAD
git diff --stat <base>..HEAD
```

If there are unstaged or uncommitted changes, warn the user and ask whether to commit first or proceed with what is already committed.

### 2. Evaluate PR Size

Count the number of files changed and lines added or removed from the diff stat.

- Small, fewer than 10 files and fewer than 400 lines: proceed normally.
- Medium, 10 to 20 files or 400 to 800 lines: note the size, but proceed.
- Large, more than 20 files or more than 800 lines: warn the user that large PRs are harder to review and ask if they want to proceed or split into smaller PRs.

### 3. Extract Context from Branch and Commits

- Look for JIRA ticket IDs using pattern `AP-\d+` in the branch name and commit messages.
- Identify the type of change from commit prefixes, such as `feat`, `fix`, or `refactor`.
- Note any commits marked as breaking changes with a `!` suffix or `BREAKING CHANGE` footer.

### 4. Ask About Optional Sections

Before drafting the PR body, ask the user all of the following:

- JIRA ticket: present any auto-detected IDs as default suggestions, but always ask. Let the user confirm, override, or answer `none`.
- Include test procedure? yes or no.
- Include screenshot or video? yes or no.

### 5. Draft the PR Description

Use the template below. Fill in sections based on the diff analysis and commit history. Only include sections that add value for the reviewer.

### Required Sections

```markdown
## Goal

[1-3 sentences describing what this PR accomplishes and why. Focus on the user or business impact, not implementation details.]

## Description

[Detailed explanation of the changes:
- What was changed and why
- Key design decisions
- How this relates to the broader system
- Breaking changes, if any, called out explicitly

Write for a reviewer who has not seen the code. Describe the logical change, not file paths.]
```

### Optional Sections

Include these only if the user said yes in step 4:

```markdown
## Related JIRA tickets

[Include only if the user said yes in step 4 and provided or confirmed ticket IDs. Omit entirely if they answered "none".]

## Test procedure

[Include only if the user said yes in step 4. Document:
- Specific commands to run
- What to verify
- Edge cases considered]

## Screenshot/video

[Include only if the user said yes in step 4.]
```

### 6. Present and Refine

Show the drafted PR to the user. Ask:

- Whether to create as draft or ready for review
- Whether to add reviewers or labels
- Any edits to the description

### 7. Push and Create

After user approval:

```bash
# push the branch
git push -u origin <branch-name>

# create the PR
gh pr create --title "<title>" --body "<body>" [--draft]
```

The PR title should be concise, under 70 characters, using the format `<type>: <brief description>`. If there is a single JIRA ticket, include it: `<type>: <description> (AP-XXXX)`.

Pass the body via a heredoc to preserve formatting:

```bash
gh pr create --title "feat: add avatar upload" --body "$(cat <<'EOF'
## Goal
...full body here...
EOF
)"
```

After creation, display the PR URL.

## Rules

- Ask explicit questions for all approvals and optional sections.
- Do not infer optional-section inclusion from the diff. Always ask the user in step 4.
- Never push or create a PR without explicit user approval.
- Never add co-authorship or AI attribution lines.
- Never force push. If the branch is behind, warn the user.
- If `gh` is not authenticated, guide the user through `gh auth login`.
- Do not fabricate JIRA tickets. Use only what is found in branch names, commits, or provided by the user.
- Keep the PR title in imperative mood, for example "add", not "added".
- If the base branch has diverged significantly, suggest rebasing before creating the PR.
