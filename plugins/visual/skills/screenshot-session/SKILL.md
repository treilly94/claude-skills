---
name: screenshot-session
description: Start a dev server and capture screenshots of specified routes, in desktop and mobile viewport sizes, then upload them to a PR
when_to_use: Use when you need visual verification of specified website routes across screen sizes, and want to attach the screenshots to a PR
argument-hint: [PR number] [route ...]
arguments:
  - PR number
  - route ...
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Bash Glob Grep mcp__plugin_playwright_playwright__browser_navigate mcp__plugin_playwright_playwright__browser_resize mcp__plugin_playwright_playwright__browser_take_screenshot mcp__plugin_playwright_playwright__browser_snapshot
effort: threshold: high
---

# Screenshot Session

## Usage

`/visual:screenshot-session [PR number] [route ...]`

- `[PR number]` — optional. If given, the screenshots are uploaded to this PR.
- `[route ...]` — one or more routes to capture (e.g. `/`, `/dictionary`, `/term/9b9b4057-beaf-4e08-acca-acad64fd7e47`). If omitted, defaults to `/`.

## Instructions

1. **Start the dev server**: Run `bun run dev` in the `website/` directory. The Vite dev server starts on port 5173 by default. Wait for the server to be ready (check with `curl http://localhost:5173/`).

2. **Determine the routes to capture**:
   - If `[route ...]` arguments were given, use those exactly.
   - If no routes were given, default to `/`.

3. **For each route, capture two screenshots**:
   - **Desktop** (1440×900 CSS pixels):
     a. Resize the viewport: `await page.setViewportSize({ width: 1440, height: 900 })`
     b. Navigate to the route
     c. Take full-page screenshot: `await page.screenshot({ fullPage: true, path: '<route-filename>-desktop.png', scale: 'css' })`
   - **Mobile** (390×844 CSS pixels):
     a. Resize the viewport: `await page.setViewportSize({ width: 390, height: 844 })`
     b. Navigate to the route
     c. Take full-page screenshot: `await page.screenshot({ fullPage: true, path: '<route-filename>-mobile.png', scale: 'css' })`

4. **Keep screenshots in memory or a temp dir**: The screenshots exist only to attach to the PR — they do **not** belong in the codebase and must not be committed. Keep them in memory/session where possible; if they must be written to disk, use a temp dir (e.g. `$CLAUDE_JOB_DIR/tmp` or `mktemp -d`). They don't need to be persisted once posted to the PR.

   Save each screenshot with a descriptive name matching the route, e.g. for route `/`:
   - `desktop.png` / `mobile.png` (or prefix with a label if multiple routes)

5. **Upload to PR with the `gh` CLI**: The GitHub MCP server **cannot** upload attachments — use `gh` for the images. If a PR number was given as the skill argument, upload to it.

   a. **Check the `gh` version** is 2.99.0 or newer (attachments need it). If older, say so and stop:
   ```bash
   gh --version
   ```
   b. **Attach the images** with the repeatable `--attach` flag (one comment, all screenshot files):
   ```bash
   gh pr comment <number> --body "<short summary of routes>" \
     --attach <file1>.png --attach <file2>.png ...
   ```
   `gh pr create` and `gh pr edit` accept `--attach` too.

   **Limits:**
   - Needs push access to the repository.
   - Works on GitHub.com and GitHub Enterprise Cloud, not Enterprise Server.
   - Cloud sessions have been reported as unable to upload images. If the upload fails there, report the error.

6. **After capturing**: Report back to the user with:
   - A summary of all routes captured
   - The file paths of the saved screenshots
   - Confirmation the images were attached to the PR (include the PR URL)
   - Note any upload failures verbatim

## Plugin

Visual
