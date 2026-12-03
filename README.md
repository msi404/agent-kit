# agent-kit

One place for the AI-assistant rules, skills and subagents I reuse across
projects. It is written for React + TypeScript front ends, but the agents and
the git/review workflow work anywhere.

Everything here is generic. Project-specific rules (business terminology, API
contracts, repository paths) stay in each project and are layered on top.

## Layout

| Path | What it holds |
| --- | --- |
| `rules/` | Canonical, deduplicated rules: structure, naming, named domain values, hooks and UI, data fetching, RTL, test ids, git workflow |
| `skills/code-review/` | A read-only frontend review workflow, plus a template for a per-project profile |
| `agents/` | Claude Code subagents: `explore` (code and git search) and `jira-docs-reader` (Jira, Confluence, docs), both on Haiku |
| `claude/` | Example `CLAUDE.md` and `settings.json` for model routing and read-only git permissions |
| `third-party-skills.md` | Skills this setup uses but does not redistribute, with their upstream sources |

## Rules, one version each

| Rule | Notes |
| --- | --- |
| `structure.md` | The full feature-first standard (about 1,700 lines). Use it as `docs/STRUCTURE.md` or link it from `AGENTS.md`. |
| `naming.md` | File, variable and function naming. Value sets point to `named-domain-values.md`. |
| `named-domain-values.md` | Const objects and derived types instead of bare string literals. |
| `hooks-and-ui.md` | Containers render, hooks orchestrate, query hooks own server state. |
| `data-fetching.md` | Three layers, query keys, `enabled` guards, mutations (parts 1–7) and pagination and lazy fetching (part 8). |
| `rtl.md` | Logical utilities, input direction, directional icons, mixed-direction content. |
| `test-ids.md` | Query priority, `data-testid` format, repeated elements and shared components. |
| `git-workflow.md` | Branch from an up-to-date base, branch names, commits, pull requests. Adjust the base branch and ticket format. |

## Use it in a project

Copy or link what you need. Copying is the safest default on Windows, where
symlinks need Developer Mode.

```bash
# Rules, read by any assistant that follows AGENTS.md
mkdir -p .agents && cp -r path/to/agent-kit/rules .agents/rules

# Code review workflow: package plus its baseline rules
mkdir -p .agents/code-review
cp path/to/agent-kit/skills/code-review/{README.md,code-review.md} .agents/code-review/
cp -r path/to/agent-kit/skills/code-review/templates .agents/code-review/
cp -r path/to/agent-kit/rules .agents/code-review/rules
cp .agents/code-review/templates/project.md .agents/code-review/project.md   # then fill it in

# Claude Code subagents (user level: all projects)
cp path/to/agent-kit/agents/*.md ~/.claude/agents/
```

Then point the project's `AGENTS.md` at the rules, for example:

```markdown
## Rules
- [Structure](.agents/rules/structure.md)
- [Naming](.agents/rules/naming.md)
```

Where a project's own rule differs, the project's rule wins. Record those
differences in the project, not here.

## Claude Code setup

`claude/CLAUDE.md.example` and `claude/settings.example.json` show the model
routing used with these agents: a mid-size main model, a stronger advisor,
cheap models only for reading and search, and read-only git commands allowed
without prompts. Merge them into your own `~/.claude/` files; do not overwrite
existing ones. Check the current Claude Code docs for the advisor and subagent
settings, because they change.

## What changed when this was assembled

- Pointer-only stubs were removed (`skills/naming.md`, `skills/architecture.md`).
- Two versions of naming, RTL, structure and data fetching were reduced to one
  each. For data fetching the two files covered different ground, so they were
  merged rather than one being dropped.
- The "value sets" section of `naming.md` duplicated `named-domain-values.md`
  and now links to it.
- Project-specific examples were replaced with neutral ones.
