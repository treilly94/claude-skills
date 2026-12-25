---
name: pr
description: Open a pull request from the current branch so GitHub Actions runs its branch checks (work on a branch → checks on the branch → merge to main releases/deploys). Every PR body includes a copy-pasteable `## Run locally` section with instructions to check out the branch and run the dev server locally.
when_to_use: Use when the changes are committed on a feature branch and you want to open a PR targeting main so GitHub Actions can run its checks
argument-hint: [title]
arguments:
  - title
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Glob Grep Bash
effort: medium
---

# Open a PR (branch → checks → merge to main)

## Usage

`/code:pr [title]`

The workspace flow: work on a descriptive branch, let GitHub Actions run the
checks on the branch, then merge to `main` to trigger release-please + deploy.
Every PR opened by this skill includes a **Run locally** section so a reviewer
can check out the branch and run the change — copy-paste ready.

## Instructions

1. **Confirm the branch**: run `git branch --show-current`. If the current
   branch is `main`, create a descriptive branch first
   (`feat/<short-description>`, `fix/<short-description>`,
   `chore/<short-description>`) and commit the work there — never open a PR
   from `main`.
2. **Commit pending changes**: if there are uncommitted changes, create a
   conventional commit (`<type>(<scope>): <subject>`) ending with
   `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
3. **Push the branch**: `git push -u origin <branch>`.
4. **Build the `## Run locally` section** (mandatory — every PR gets one; a
   single fenced `bash` block that works when pasted at the repo root of a
   fresh clone).

   a. Checkout line, always first — use the branch name (not the PR number,
      since the number isn't known yet):

   ```bash
   git fetch origin <branch> && git checkout <branch>
   ```

   (With `gh` available, `gh pr checkout <number>` is an equivalent
   alternative once the PR exists.)

   b. Install step — detected from lock/build files, verified against real
      files (never guessed):

   - `bun.lock` or `package.json` present → `bun install`
   - `package-lock.json` present → `npm ci`
   - `uv.lock` or `pyproject.toml` present → `uv sync`
   - Monorepo/package in a subdirectory (e.g. `website/`, `app/`) → `cd <dir>`
     before install and run commands

   c. Dev server command, in this priority order (pick the first that exists
      and verify it against the repo's actual files):

      1. The repo's `CLAUDE.md` or `README.md` documents the dev command
         (authoritative — use it exactly).
      2. `package.json` has `scripts.dev` → `bun run dev` (bun) /
         `npm run dev` (npm).
      3. Makefile has a `dev:` target → `make dev`.
      4. Taskfile.yaml has a `dev:` task → `task dev`.
      5. Python: entry point from `pyproject.toml` `[project.scripts]` →
         `uv run <script>`.
      6. None found → the block ends after install with a note:
         "No dev server in this repo — verify with `make test` (or similar)."

   d. Environment: if `.env.example` exists, add `cp .env.example .env`
      before the run command.

   Example (bun + Vite app, code lives in `website/`):

   ```bash
   git fetch origin feat/drum-tuning && git checkout feat/drum-tuning
   cd website
   bun install
   cp .env.example .env     # omit if the repo has no .env.example
   bun run dev
   # dev server: http://localhost:5173
   ```

5. **Create the PR**: prefer the GitHub MCP `create_pull_request` tool;
   fall back to `gh pr create --base main --head <branch> --title "<title>"
   --body "<body>"`.
   - Title: the supplied `title` argument, or a conventional-commit style
     title (e.g. `feat: ...`).
   - Body: a short summary of the changes, then the `## Run locally`
     section, ending with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.

   PR body template:

   ```markdown
   <one-paragraph summary of what changed and why>

   ## Run locally

   ```bash
   <checkout + install + run commands, copy-pasteable from the repo root>
   ```

   🤖 Generated with [Claude Code](https://claude.com/claude-code)
   ```

6. **Report**: print the PR URL. Note that GitHub Actions runs the branch
   checks (lint, test, audit, typecheck) on the PR, and that merging to
   `main` triggers the release-please + deploy pipeline.
7. **Do not merge** unless the user explicitly asks.

## Plugin

Code