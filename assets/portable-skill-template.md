---
name: <skill-name>
description: >-
  <Brief capability and precise trigger. Add an exclusion only to prevent likely
  misrouting; keep workflow details in the body.>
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

## Scope And Authorization

<User instructions override skill defaults within host permissions. Preserve
existing authorization, and distinguish creating a guide from executing it.>

- Agent may:
- Agent must ask before:
- Agent must not:

## Completion

<Observable deliverable and checks. Distinguish an execution-ready result from
a requested draft with critical gaps; avoid repeated confirmation.>

## Resource Map

- Read `references/<file>.md` when <condition>.
- Use `assets/<file>` when <condition>.

## Cross-Agent Installation Notes

- Codex: install this folder in the user's Codex skills directory or supported repo skill location.
- Cursor: install as `.cursor/skills/<skill-name>/SKILL.md`.
- Claude Code: install as `.claude/skills/<skill-name>/SKILL.md`.

Keep `SKILL.md` as the canonical source of truth. Any tool-specific adapter should be thin and point back to this file.
