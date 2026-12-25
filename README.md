# Claude Skills

A personal collection of reusable Claude skills for Claude Code. This repo holds skills that can be versioned, shared, and maintained independently across projects.

## Skills

Skills are grouped into plugins, each with its own invocation prefix:

| Plugin | Prefix | Skills |
| --- | --- | --- |
| Code | `/code` | `review`, `commit`, `pr` |
| Backlog | `/backlog` | `add`, `refine` |
| Project | `/project` | `setup` |

To invoke a skill:

`/code:review [path]`
`/code:commit [scope]`
`/code:pr [title]`
`/backlog:add [title]`
`/backlog:refine [state]`
`/project:setup <name>`

To add a new skill, create a directory under `plugins/<plugin>/skills/<name>/` with a `SKILL.md` file:

```markdown
---
name: <skill-name>
description: What the skill does and when to use it
---

<skill instructions>
```

Skills are available via `/<plugin>:<skill-name>` after the plugin is loaded. The full registry with `when_to_use` and `allowed-tools` per skill lives in `skills.yaml`.

## License

This project is licensed under the [GPL-3.0](LICENSE).

## Standards

This project follows the workspace standards defined in the root `CLAUDE.md`:
- GitHub remote under `treilly94` org (personal/POC work)
- OSI-approved licence file
- Plugin skills namespaced as `/<plugin>:<skill>`
