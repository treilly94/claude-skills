---
name: example-skill
description: An example skill demonstrating the SKILL.md frontmatter and invocation format
when_to_use: Use when you need a quick code review or common coding task
argument-hint: [file-path]
arguments:
  - path
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Glob Grep Bash
effort: medium
---

# Example Skill

This is a starter skill for the Claude Plugin repo. Customize it for your own use.

## Usage

```
/claude-plugin:example-skill <path>
```

## Instructions

Review the given file path. Report style problems first, then missing tests.
