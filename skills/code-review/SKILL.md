---
name: code-review
description: Review changed code for correctness bugs, style problems, and CLAUDE.md compliance before committing
when_to_use: Use before committing changes, or on any file/diff you want vetted. Report bugs first, then style, then standards compliance; suggest fixes but don't apply them unless asked.
argument-hint: [path]
arguments:
  - path
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Glob Grep Bash
effort: medium
---

# Code Review

## Usage

`/claude-plugin:code-review [path]`

## Instructions

1. **Scope**: if a `path` argument is given, review that file. Otherwise review the working-tree changes (`git status`, `git diff`, `git diff --cached`).
2. **Review order**: correctness bugs first (logic errors, edge cases, type mismatches, possible crashes), then style/lint problems, then compliance with the repo's `CLAUDE.md` or `AGENTS.md` standards.
3. **Report**: list findings most-severe first, each anchored to `file:line`, with a concrete failure scenario. Mark pre-existing issues separately from ones the change introduces.
4. **Don't fix unless asked**: report only — suggest fixes, don't apply them unless the user explicitly asks.

## Category

Code Quality
