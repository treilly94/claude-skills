---
name: backlog-refinement
description: Groom the issue backlog — triage, relabel, re-prioritize, and close stale items
when_to_use: Use when the issue backlog needs tidying: unstated priorities, missing labels, wrong assignees, or stale open items
argument-hint: [state]
arguments:
  - state
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Bash mcp__plugin_github_github__list_issues mcp__plugin_github_github__issue_write mcp__plugin_github_github__update_issue_status
effort: medium
---

# Backlog Refinement

## Usage

`/claude-plugin:backlog-refinement [state]`

## Instructions

1. **Remote repos**: list open GitHub Issues via `list_issues` (filter by `state` if given). Review each for stale activity, missing labels, wrong assignees, or outdated milestones. Propose updates and apply them with `issue_write` (method `update`) or `update_issue_status` only after the user agrees.
2. **Local repos**: review `planning/` markdown files and repo issue-tracking markdown; suggest edits, splits, or closures.
3. **Report**: summarize what was triaged, updated, closed, and skipped, with reasons for each.

## Category

Project Management
