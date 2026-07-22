---
name: commit-and-pr
description: |
  Follow commit standards and PR template requirements for this codebase.
  Use when committing code, creating or updating pull requests, writing PR
  descriptions, pushing branches, or preparing changes for review. Also use
  when the user says to ship, finalize, wrap up, or get code ready for review.
---

# Commit and PR Standards

## Commits

Follow the [Conventional Commits](https://www.conventionalcommits.org) specification.

### Format

```text
<type>(<optional scope>): <short imperative summary>  ← 72 chars max

<optional body>
Explain WHY, not what — the diff already shows what.
Wrap at 72 chars.

<optional footer>
Closes #<issue>
BREAKING CHANGE: <description>
```

### Commit types

| Type       | When to use                                      |
|------------|--------------------------------------------------|
| `feat`     | A new feature visible to users or callers        |
| `fix`      | A bug fix                                        |
| `docs`     | Documentation only                               |
| `style`    | Formatting or whitespace — no logic change       |
| `refactor` | Code restructure with no behavior change         |
| `test`     | Adding or updating tests                         |
| `chore`    | Build, CI, dependency, or tooling updates        |
| `perf`     | Performance improvement                          |
| `revert`   | Reverts a previous commit                        |

### Rules

- Subject line: imperative mood, no period, 72 chars max ("Add retry logic" not "Added retry logic")
- One logical change per commit — split unrelated changes into separate commits
- Stage intentionally: review `git status` and `git diff --staged` before committing
- Never commit secrets, tokens, `.env` files, or credentials

## Step 1 — Understand the changes

Read all commits and the full diff before writing anything:

```bash
git status
git diff --staged
git log --oneline -10
```

If nothing is staged, ask the user which files to include before proceeding.

## Step 2 — Stage and commit

Show the exact commands and **wait for user approval** before running them:

```bash
git add <specific files>
git commit -m "$(cat <<'EOF'
<type>(<scope>): <summary>

<body — why this change was made>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

## Step 3 — Pull request (if requested)

### Branch workflow

- Always create PRs as **draft** — promotion to "Ready for review" is for humans.
- Push the branch before creating the PR:

```bash
git push -u origin HEAD
```

### PR description template

Write the description to a temp file, then pass it to `gh` via `--body-file`
to avoid shell escaping issues with markdown.

```bash
# 1. Create a temp file and print the path
mktemp -t pr-body.XXXXXX
```

Use the `Write` tool to author the body at that exact path, then:

```bash
# 2. Create the draft PR
gh pr create --draft \
  --title "<type>(<scope>): <summary>" \
  --body-file /tmp/pr-body.XXXXXX.xxxxx

# 3. Clean up
rm /tmp/pr-body.XXXXXX.xxxxx
```

### PR body structure

```markdown
## Changes
<!-- High-level summary of what changed. One bullet per logical concern.
     The diff shows *what*; this section orients the reviewer. -->

## Motivation
<!-- Why this change was made. The problem it solves.
     Link to issues or tickets when relevant. -->

## Testing
<!-- What was verified and how. Be specific.
     For non-behavioral changes (docs, config), use N/A with a reason. -->

## Deployment
<!-- N/A for non-production changes.
     For production: describe rollout, rollback, or feature flag. -->

---
🤖 Generated with [Claude Code](https://claude.ai/code)
```

### PR best practices

- **Title**: same Conventional Commits format as the subject line
- **Size**: aim for < 400 lines; split larger work into stacked PRs
- **Scope**: one concern per PR — never mix a refactor with a feature
- **Reviewers**: assign at least one before converting from draft
- **Link issues**: use `Closes #N` or `Fixes #N` to auto-close on merge
- **Keep it true**: never invent symbols, counts, or metrics to sound authoritative

## Hard limits

- Never force-push to `main` or `master`
- Never commit secrets, keys, tokens, or credentials
- Never amend a published commit — create a new fixup commit instead
- Never skip pre-commit hooks (`--no-verify`) unless explicitly instructed
