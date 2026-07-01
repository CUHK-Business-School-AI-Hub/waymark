---
name: <skill-name>
description: >-
  <What the skill does. Include specific triggers, contexts, and when not to use
  it. This description is the main cross-agent activation surface.>
---

# <Display Name>

## Purpose

<One short paragraph describing the durable job this skill performs.>

## Core Principles

- <Principle 1>
- <Principle 2>
- <Principle 3>

## Workflow

1. <Step>
2. <Step>
3. <Step>

## Output Contract

<Files, sections, formats, or response shape the agent must produce.>

## Safety And Approval Rules

- Agent may:
- Agent must ask before:
- Agent must not:

## Resource Map

- Read `references/<file>.md` when <condition>.
- Use `assets/<file>` when <condition>.

## Cross-Agent Installation Notes

- Codex: install this folder in the user's Codex skills directory or supported repo skill location.
- Cursor: install as `.cursor/skills/<skill-name>/SKILL.md`.
- Claude Code: install as `.claude/skills/<skill-name>/SKILL.md`.

Keep `SKILL.md` as the canonical source of truth. Any tool-specific adapter should be thin and point back to this file.
