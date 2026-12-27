---
name: setup
description: Scaffold a new project following workspace standards (language, formatter, linter, build file, licence, GitHub remote, CI, GitHub repo settings, deploy target)
when_to_use: Use when starting a new project under ~/Documents/code
argument-hint: [name]
arguments:
  - name
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Write Bash Glob
effort: high
---

# Project Setup

## Usage

`/project:setup <name>`

## Instructions

Ask the user for each choice, then create files only after they confirm:

1. **Location**: under `~/Documents/code/` — flat at the root for `hacking`/`homelab`, or `repos/<name>` for anything else.
2. **Language**: Python → uv; TypeScript → bun; Go; or none.
3. **Formatter & linter**: configure one of each for the chosen language.
4. **Build file**: Makefile, Taskfile.yml, or taskfile.
5. **Licence**: OSI-approved; default GPL-3.0 (full text in `LICENSE`, as used by hate-highlighter).
6. **Remote**: GitHub only — `treilly94` for personal/POC work, `snailhat` for mature/production work.
7. **CI**: GitHub Actions for lint, test, and CD; release-please for releases.
8. **Issue tracking**: GitHub Issues for remote repos; Markdown files for local (no-remote) repos.
9. **Default branch**: `main`; new work happens on descriptive branches (`feat/<name>`, `fix/<name>`, `chore/<name>`), CI checks run on the branch via PR, and merging to `main` triggers release-please + deploy.
10. **Deploy**: Fly.io or Firebase — ask which, or skip.
11. **GitHub repo settings** (see `reference/github-repo-settings.md`):
    - **Branch protection on `main`**: enable branch protection, requiring status checks to pass before merging
    - **Auto-delete branches**: enable automatic deletion of head branches after PR merge
    - **Reviewers**: do not require PR reviewers before merging (reviews optional)

Write nothing until the user confirms all choices.

## Plugin

Project
