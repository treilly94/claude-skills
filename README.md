# Claude Plugin

A personal collection of reusable Claude skills for Claude Code. This repo holds skills that can be versioned, shared, and maintained independently across projects.

## Skills

This repo contains a `skills/` directory with individual skill modules. Each skill has a `SKILL.md` file with YAML frontmatter defining its name, description, and invocation command.

Skills are grouped into categories:

| Category | Skills |
| --- | --- |
| Code Quality | `code-review`, `commit` |
| Project Management | `raise-issue`, `backlog-refinement` |
| Project Setup | `project-setup` |

To add a new skill, create a directory under `skills/` with a `SKILL.md` file:

```markdown
---
name: <skill-name>
description: What the skill does and when to use it
---

<skill instructions>
```

Skills are available via `/claude-plugin:<skill-name>` after the plugin is loaded. The full registry with `when_to_use` and `allowed-tools` per skill lives in `skills.yaml`.

## License

This project is licensed under the [GPL-3.0](LICENSE).

## Standards

This project follows the workspace standards defined in the root `CLAUDE.md`:
- GitHub remote under `treilly94` org (personal/POC work)
- OSI-approved licence file
- Plugin skills namespaced as `/claude-plugin:<skill>`
