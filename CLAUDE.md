# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal collection of reusable Claude skills for Claude Code. Skills are versioned, shared, and maintained independently across projects (see README.md). Skills are invoked as `/claude-plugin:<skill-name>` after the plugin is loaded, and follow the skill namespace convention from the workspace CLAUDE.md.

## Structure

- `skills/<skill-name>/SKILL.md` — each skill is its own directory containing one SKILL.md file. The file starts with YAML frontmatter (name, description, when_to_use, argument-hint, arguments, disable-model-invocation, user-invocable, allowed-tools, effort) followed by the skill instructions.
- `skills.yaml` — human-facing list of available skills. Claude Code discovers skills from `skills/*/SKILL.md`, so this file is documentation only.
- `.claude-plugin/plugin.json` — plugin manifest (name `claude-plugin`, version `1.0.0`, GPL-3.0, `defaultEnabled: true`, repo `https://github.com/treilly94/claude-plugin`).
- `README.md` — overview and licence pointer; `LICENSE` — full GPL-3.0 text.

## Commands

There is no build system, linter, or test suite — the repo is skill metadata, not compiled code. No package.json, Makefile, pyproject.toml, or CI config exists, so there are no build/lint/test commands to run.

- Add a skill: create `skills/<skill-name>/SKILL.md` with YAML frontmatter (at minimum `name` and `description`), then add a matching entry to `skills.yaml`. See the example at `skills/example-skill/SKILL.md`.
- Develop a skill: edit its SKILL.md and verify it by invoking `/claude-plugin:<skill-name>` in Claude Code.
- List available skills: read `skills.yaml` or the frontmatter of each `skills/*/SKILL.md`.

## Example skill format

```markdown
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
```

## Standards

Licence: GPL-3.0 (OSI-approved, full text in LICENSE). Skill invocations are namespaced as `/claude-plugin:<skill>`. Remote is the `treilly94` org (personal / POC work) per the workspace CLAUDE.md. These are existing-repo conventions — do not retro-apply new-project standards (GitHub Actions, release-please, etc.) to this repo.
