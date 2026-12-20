---
name: raise-issue
description: Raise a GitHub Issue in the current remote repository, checking for duplicates first
when_to_use: Use to report a bug, feature request, or task in a GitHub-hosted repo under treilly94 (personal/POC) or snailhat (mature/production)
argument-hint: [title]
arguments:
  - title
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Bash mcp__plugin_github_github__search_issues mcp__plugin_github_github__issue_write mcp__plugin_github_github__list_issues
effort: medium
---

# Raise Issue

## Usage

`/claude-plugin:raise-issue [title]`

## Instructions

1. **Remote only**: this skill is for repos with a GitHub remote. Local-only repos (no remote) track work in Markdown files instead — tell the user to use those.
2. **Duplicate check**: search existing open issues with `search_issues` using key terms from the title. If a duplicate exists, point the user to it instead of creating a new issue.
3. **Create**: if no duplicate, ask for (or use the given) title, body, labels, and assignees, then create the issue via `issue_write` with method `create`.
4. **Report**: give the user the issue number and URL once created.

## Category

Project Management
