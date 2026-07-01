# Cross-Agent Compatibility

Use this when Waymark creates or reviews an agent-facing playbook or skill draft.

## Principle

Keep one canonical source of truth and keep adapters thin. For a skill, the canonical source is `SKILL.md`. For project governance, the canonical source is usually `AGENTS.md` plus durable docs under `docs/`.

Avoid copying long rules into multiple tool-specific files. Duplicated rules drift.

## Portable Skill Shape

For a reusable skill, prefer:

```text
<skill-name>/
├── SKILL.md
├── references/
│   └── <optional-guides>.md
├── assets/
│   └── <optional-templates>
└── agents/
    └── openai.yaml   # optional UI metadata, not the source of truth
```

`SKILL.md` should contain:

- YAML frontmatter with `name` and `description`.
- A concise purpose.
- Trigger and non-trigger behavior inside the description.
- The workflow the agent must follow.
- Output contract.
- Safety and approval rules.
- Pointers to references and assets.

## Installation Targets

When giving installation instructions, include the relevant targets:

- Codex: copy the skill folder into the user's Codex skills directory or repo-supported skill location.
- Cursor: copy to `.cursor/skills/<skill-name>/SKILL.md`.
- Claude Code: copy to `.claude/skills/<skill-name>/SKILL.md`.

For open-source distribution, keep the package itself as a plain skill folder. Let users or installers copy it into the right tool directory.

## Cursor Notes

Use `.cursor/skills/<skill-name>/SKILL.md` for task-specific skills. Use `.cursor/rules/*.mdc` only for persistent project rules or review constraints. Do not place core skill behavior only in Cursor rules.

## Claude Code Notes

Use `.claude/skills/<skill-name>/SKILL.md` for task-specific skills. Use `CLAUDE.md` and `.claude/rules/*.md` only for persistent project behavior. If `AGENTS.md` exists, `CLAUDE.md` should usually import or point to it rather than duplicating it.

## Codex Notes

Use the standard skill folder shape. `agents/openai.yaml` may contain UI metadata, but the skill must remain understandable from `SKILL.md` and bundled resources.

## Generated Skill Draft Requirements

When Waymark outputs a skill draft, include:

- Skill name in lowercase hyphen-case.
- `SKILL.md` frontmatter with only `name` and `description` unless the user explicitly asks for tool-specific fields.
- A resources map.
- Validation suggestions.
- Installation notes for Codex, Cursor, and Claude Code.
- Clear statement of what is portable core versus optional adapter.
