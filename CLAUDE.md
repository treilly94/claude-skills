# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal collection of reusable Claude skills for Claude Code, split into multiple plugins. Skills are versioned, shared, and maintained independently across projects (see README.md). Each plugin has its own invocation prefix.

## Structure

- `plugins/<plugin>/skills/<skill-name>/SKILL.md` — each skill is its own directory containing one SKILL.md file. The file starts with YAML frontmatter (name, description, when_to_use, argument-hint, arguments, disable-model-invocation, user-invocable, allowed-tools, effort) followed by the skill instructions.
- `skills.yaml` — human-facing list of available skills, grouped by plugin. Claude Code discovers skills from `plugins/*/skills/*/SKILL.md`, so this file is documentation only.
- `plugins/<plugin>/plugin.json` — per-plugin manifest (name, version 1.0.0, GPL-3.0, `defaultEnabled: true`, repo `https://github.com/treilly94/claude-skills`).
- `README.md` — overview and licence pointer; `LICENSE` — full GPL-3.0 text.

Plugins:

| Plugin | Prefix | Skills |
| --- | --- | --- |
| Code | `/code` | `review`, `commit`, `pr` |
| Backlog | `/backlog` | `add`, `refine` |
| Project | `/project` | `setup` |

## Commands

There is no build system, linter, or test suite — the repo is skill metadata, not compiled code. No package.json, Makefile, pyproject.toml, or CI config exists, so there are no build/lint/test commands to run.

- Add a skill: create `plugins/<plugin>/skills/<skill-name>/SKILL.md` with YAML frontmatter (at minimum `name` and `description`), then add a matching entry to `skills.yaml`.
- Develop a skill: edit its SKILL.md and verify it by invoking `/<plugin>:<skill-name>` in Claude Code.
- List available skills: read `skills.yaml` or the frontmatter of each `plugins/*/skills/*/SKILL.md`.

## Standards

Licence: GPL-3.0 (OSI-approved, full text in LICENSE). Skill invocations are namespaced as `/<plugin>:<skill>`. Remote is the `treilly94` org (personal / POC work) per the workspace CLAUDE.md. These are existing-repo conventions — do not retro-apply new-project standards (GitHub Actions, release-please, etc.) to this repo.
