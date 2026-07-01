# Waymark

Waymark turns fuzzy operational knowledge into durable human SOPs and agent execution playbooks.

中文一句话：Waymark 帮管理者把模糊的业务流程、筛选标准、培训方案或人机协作经验，通过访谈、质疑和边界澄清，落成可复用的 Markdown SOP。

## What It Does

Waymark is a portable Agent Skill for Codex, Cursor, and Claude Code. It helps an agent:

- interview managers and domain experts before drafting;
- challenge hidden assumptions instead of merely agreeing;
- collect physical-world context, tacit knowledge, tools, roles, timing, and exceptions;
- clarify positive and negative screening criteria;
- compare at least two options for major decisions unless a clear best practice exists;
- create human SOPs, agent playbooks, hybrid human-agent guides, or portable skill drafts;
- land reusable artifacts under `docs/SOPS/` instead of leaving knowledge trapped in chat.

## When To Use It

Use Waymark for recurring operational processes such as:

- daily monitoring routines for products, competitors, news, or negative sentiment;
- onboarding and training plans;
- screening, intake, triage, or approval workflows;
- human-agent collaboration procedures;
- early drafts of reusable agent skills.

Do not use it for simple one-off tasks unless the user wants a reusable SOP or playbook.

## Skill Structure

```text
waymark/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── portable-skill-template.md
│   ├── sop-template.md
│   └── sops-readme-template.md
└── references/
    ├── cross-agent-compatibility.md
    ├── question-bank.md
    └── review-rubric.md
```

`SKILL.md` is the canonical source of truth. Adapter files and UI metadata should stay thin and point back to the canonical skill instructions.

## Installation

### Codex

Copy the `waymark` folder into your Codex skills directory or another Codex-supported skill location.

### Cursor

Copy the folder to:

```text
.cursor/skills/waymark/
```

The canonical file should be:

```text
.cursor/skills/waymark/SKILL.md
```

### Claude Code

Copy the folder to:

```text
.claude/skills/waymark/
```

The canonical file should be:

```text
.claude/skills/waymark/SKILL.md
```

## Example Prompt

```text
Use $waymark to clarify our daily competitor product and negative sentiment monitoring process. Interview me first, challenge unclear assumptions, and once we are ready, land the SOP in docs/SOPS/.
```

## Design Principles

- Do not rush to draft.
- Do not silently infer critical context.
- Do not merely agree with the user's framing.
- Always capture both what qualifies and what must be excluded.
- Always ask whether to land the document when the conversation is ready to close.

## License

MIT License. See [LICENSE](LICENSE).
