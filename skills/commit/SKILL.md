---
name: commit
description: Create a conventional commit message for the current repository with required Co-Authored-By attribution
when_to_use: Use when changes are ready to commit and you want a conventional-commit message following workspace standards
argument-hint: [scope]
arguments:
  - scope
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Bash
effort: low
---

# Commit

## Usage

`/claude-plugin:commit [scope]`

## Instructions

1. **Inspect changes**: run `git status` and `git diff --cached` (or `git diff` if nothing is staged) to understand what changed.
2. **Commit type**: ask the user for the type (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `perf`, `build`) unless it's obvious from the diff. Use the optional `[scope]` argument if given.
3. **Message format**: `type(scope): subject` with an optional body. Imperative mood, subject line under 72 characters, body wrapped at 72 characters.
4. **Attribution**: end the commit message with:

   `Co-Authored-By: Claude Code <noreply@anthropic.com>`

5. **Apply**: hand the message to the user, or run `git commit` only if they ask.

## Category

Code Quality
