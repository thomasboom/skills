---
name: pr-review-fixer
description: Use this skill when the user asks to fix review comments, address PR feedback, resolve requested changes, or clean up a pull request. Automatically discovers the pull request associated with the current branch, fetches review comments, applies fixes, verifies the changes using the repository's standard validation process, and prepares the branch for another review.
---

# PR Review Fixer

## When to use

Use this skill when the user asks things like:

- "Fix this PR."
- "Address the review comments."
- "Resolve the requested changes."
- "Fix the comments on this PR."
- "Can you clean up the review feedback?"
- "Apply the review suggestions."

Do **not** use this skill when the user only wants a code review or explanation.

---

# Goal

Determine which pull request belongs to the current branch, collect all actionable review comments, implement the requested fixes, validate the changes using the repository's existing workflow, and summarize the results.

---

# Determine repository type

Run:

```bash
git remote get-url origin
```

- If the remote points to **github.com**, use the GitHub CLI.
- If the remote points to **codeberg.org**, use the Forgejo REST API via `curl`.
- Otherwise, use the forge's native tooling if supported. If not, explain that the forge is unsupported.

---

# GitHub workflow

## Find the pull request

```bash
gh pr view --json number,title,headRefName,state || gh pr list --head "$(git branch --show-current)" --state all --json number,title,state
```

Stop if no pull request exists.

---

## Fetch review information

Retrieve:

- Review comments
- Review threads
- Requested changes
- Unresolved conversations

Prefer:

```bash
gh pr view <number> --comments
```

and use `gh api graphql` when additional review thread information is needed.

Collect every actionable review comment and ignore praise or informational comments.

---

## Implement fixes

Work through every unresolved review comment.

For each comment:

1. Understand the requested change.
2. Apply the minimal code changes necessary.
3. Preserve the project's existing style and architecture.
4. Combine related fixes where appropriate.
5. Avoid unrelated refactoring.

---

## Validate

Follow the repository's standard validation workflow.

Use the project's existing build, lint, formatting, test, and verification commands as appropriate for that repository. Do not invent or substitute your own workflow.

Resolve any validation failures before considering the work complete.

---

## Summary

When finished:

- Summarize each review comment addressed.
- Describe the code changes made.
- Mention the validation that was performed.
- Highlight anything requiring human judgement.

Do **not** push, merge, or resolve review threads unless the user explicitly requests it.

---

# Codeberg workflow

Determine the repository owner and name from the git remote.

Find the current branch:

```bash
git branch --show-current
```

Locate the matching pull request:

```bash
curl ...
```

Retrieve the pull request, review comments, and reviews using the Forgejo REST API.

Collect actionable review comments exactly as with GitHub.

Implement the requested changes.

Validate using the repository's normal workflow.

Summarize the results.

---

# Principles

- Never fabricate review comments.
- Never claim a comment has been addressed unless the requested change has actually been implemented.
- Keep changes focused on the review feedback.
- Respect existing project conventions.
- Ask before making subjective architectural decisions.
- Do not push, merge, force-push, or resolve conversations unless explicitly instructed.
