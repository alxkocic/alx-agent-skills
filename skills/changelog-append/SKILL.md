---
name: changelog-append
description: Append a release changelog entry to CHANGELOG.md from git history. Use when the user asks to update a changelog, write release notes, summarize changes since the last release, or prepare a minor or major release entry.
---

# Append Changelog Entry

Analyze git history since the last changelog entry, draft a new entry in knit-api format, and prepend it to `CHANGELOG.md` after user approval.

Changelogs are written for minor and major releases only, not patches.

## Options

The user may provide an optional version string, for example `2.5`. If not provided, auto-detect the version.

## Workflow

### 1. Determine the Version

Search the project for a version file using the local shell:

```bash
find . -name "version.py" -o -name "version.txt" | head -5
```

On PowerShell, use:

```powershell
Get-ChildItem -Recurse -File -Include version.py,version.txt | Select-Object -First 5
```

Read the first match found. Look for `__version__`, `version = `, or a plain version string. If no version file exists or the version cannot be extracted, ask the user.

If the user provided a version string, use that instead.

### 2. Validate Release Level

Read `CHANGELOG.md`, if it exists, and extract the version from the first `## ` heading. Compare it to the current version.

- If the new version is only a patch bump relative to the last entry, for example `3.5.1` when the last entry is `3.5.x`, warn the user: changelogs are for minor and major releases only. Ask whether to proceed or skip.
- If the new version is a minor or major bump, proceed.

### 3. Resolve Repository URL

Get the remote URL so PR and issue links point to the correct repository:

```bash
git remote get-url origin
```

Parse the output into an HTTPS browse URL, for example `https://github.com/org/repo`. Handle both formats:

- SSH: `git@github.com:org/repo.git` to `https://github.com/org/repo`
- HTTPS: `https://github.com/org/repo.git` to `https://github.com/org/repo`

Strip any trailing `.git`. Store this as the base URL for building PR links later, for example `<base>/pull/29`.

If `git remote get-url origin` fails because no remote is configured, omit PR and issue links from the entry entirely.

### 4. Determine Commit Range

Find the boundary for the git log:

1. If the last changelog entry has a date, use `git log --after="<date>"`.
2. If there are git tags matching the previous version, use `git log <tag>..HEAD`.
3. If neither works, show recent commits and ask the user to confirm the range.

Run:

```bash
git log --oneline --no-merges <range>
```

For large histories, also run `git log --stat <range>` to understand scope.

### 5. Categorize Commits

Map conventional commit prefixes to changelog sections:

| Commit prefix | Changelog section |
|---|---|
| `feat` | `Added` |
| `fix` | `Fixed` |
| `chore` | omit unless user-facing, otherwise `Changed` |
| `refactor` | `Changed` when user-facing, otherwise omit |
| rename, API change | `Changed` |
| deprecation, removal | `Removed` |
| performance, quality | `Changed` |

Commits prefixed with `test` are excluded as internal-only.

If a commit does not follow conventional format, infer the section from the message content. When in doubt, omit internal-only changes or use `Changed` for user-facing changes.

### 6. Draft the Entry

Format as:

```markdown
## X.Y.x (YYYY-MM-DD)

### Added:

- Description of new feature
- Another new feature

### Changed:

- `old_name` renamed to `new_name`
- Description of user-facing improvement or behavior change

### Fixed:

- Description of bug fix

### Removed:

- `legacy_function` was removed
```

Rules for the entry:

- Version uses `.x` wildcard for patch position: `4.2.x` not `4.2.0`.
- Date is today in ISO format: `YYYY-MM-DD`.
- Group bullets under level-three markdown section headings, for example `### Changed:`.
- Section bullets do not repeat the section name.
- Write for a developer audience, concise but clear.
- Use backticks for code references, such as function names, classes, and CLI flags.
- Include PR and issue links using the base URL resolved in step 3: `([#29](<base>/pull/29))`.
- Order: Added, Changed, Fixed, Removed.
- Omit sections that have no entries.
- Consolidate related commits into a single bullet when they represent one logical change.
- Exclude purely internal commits, such as CI config, test-only, and linting fixes, unless they have user-facing impact.

Print the draft entry as formatted markdown in the chat so the user can read it clearly. Then ask whether it looks good or needs edits.

### 7. Write to CHANGELOG.md

After approval:

1. If `CHANGELOG.md` does not exist, create it with just the new entry.
2. If `CHANGELOG.md` exists, insert the new entry after any front matter or RST directives at the top, lines starting with `` ``` `` or `..`, but before the first existing `## ` heading.
3. Ensure there is exactly one blank line between the new entry and the previous one.

Insert the entry without overwriting existing entries.

## Rules

- Ask for all questions and confirmations, but never put long content like the draft entry inside the question. Print long content as regular chat text first, then follow with a short approval question.
- Never write to `CHANGELOG.md` without explicit user approval.
- Do not fabricate commit information. Use only what git history shows.
- No emojis in the changelog.
- If there are no meaningful commits to log, tell the user and skip.
