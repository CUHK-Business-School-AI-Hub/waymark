---
name: waymark
description: >-
  Turn fuzzy operational knowledge into durable human SOPs or agent execution
  playbooks. Use when a manager, operator, domain expert, or non-technical
  stakeholder describes a vague recurring process, monitoring routine,
  onboarding plan, screening workflow, approval workflow, research workflow, or
  human-agent collaboration pattern and wants Codex to interview them, challenge
  assumptions, compare major options, clarify positive and negative screening
  criteria, gather physical-world context, optionally research external sources,
  and land the result as reusable Markdown under docs/SOPS/. Also use when the
  user asks to convert chat-only operational intent into an SOP, playbook, agent
  skill draft, checklist, or maintainable execution guideline. Do not use for
  already-clear one-off tasks unless the user wants a reusable SOP artifact.
---

# Waymark

## Purpose

Convert ambiguous operational intent into reusable Markdown waymarks: human SOPs, agent execution playbooks, or a combined human-agent operating guide. The skill succeeds when a future human or agent can execute the process by reading the file instead of relying on hidden chat context.

Waymark is a lightweight operational subset of constitution-style governance with a friendlier interview layer. It borrows the one-question-at-a-time discipline of grilling, but aims for practical SOP artifacts rather than deep software architecture.

## Core Principles

- Interview before drafting. Gather the user's physical-world knowledge, tacit judgment, tools, people, timing, exceptions, and real constraints before writing the SOP.
- Challenge constructively. Do not merely polish the user's first framing. Flag hidden assumptions, vague accountability, unsafe automation, weak sources, missing failure handling, unrealistic human burden, and ambiguous screening criteria.
- Do not infer critical context. Mark uncertain points as `Assumptions`, `Unknowns`, or `Open Questions` instead of filling gaps with confident prose.
- Ask one question at a time when the conversation is still exploratory. Include a recommended default answer when helpful.
- Capture both positive and negative screening. Ask what qualifies, what looks similar but does not qualify, what must be ignored, and what must be escalated.
- For major decisions, unless there is a clear established best practice, present at least two viable options before recommending one.
- Separate human SOP content from agent execution rules when both audiences matter.
- When discussion appears near completion, always ask whether to land the document in `docs/SOPS/` instead of letting the knowledge remain only in chat.

## Operating Flow

1. Classify the requested waymark.
   - Human SOP: for people to follow.
   - Agent playbook: for an agent to execute or assist with.
   - Hybrid guide: for human-agent collaboration, training, monitoring, review, or escalation.
   - Skill draft: when the output should later become a formal agent skill for Codex, Cursor, and Claude Code.

2. Discover existing context.
   - Read existing SOP assets if present: `docs/SOPS/`, `SOPS/`, `docs/PLAYBOOKS/`, `README.md`, existing onboarding docs, glossary files, policy files, templates, and relevant project instructions.
   - Preserve existing naming, ownership, and folder conventions.
   - If no SOP home exists, default to `docs/SOPS/`.

3. Interview for physical-world context.
   - Identify who does the work, when it happens, where information lives, what tools are used, what records are produced, and what exceptions occur in reality.
   - Ask for tacit knowledge: what experienced people know, what newcomers misunderstand, what the team treats as obvious, and which terms have local meanings.
   - Use `references/question-bank.md` only for relevant prompts; do not ask the whole bank.

4. Challenge and compare options.
   - Challenge before drafting when the plan contains hidden assumptions, unclear accountability, vague screening, unsafe automation, missing failure handling, unverifiable outputs, or unrealistic execution burden.
   - For each major decision without an obvious best practice, offer at least two options, tradeoffs, a recommendation, and the human decision needed.

5. Research when needed.
   - Browse or search when the SOP depends on current laws, platform rules, market definitions, product information, public incidents, tool capabilities, industry practices, or external references.
   - Record source links and retrieval dates in the SOP.
   - Make clear which recommendations are inferred from sources rather than stated directly by them.

6. Draft or update the artifact.
   - Use the user's language for the final SOP unless the user asks otherwise.
   - Prefer one concise file per SOP under `docs/SOPS/<slug>.md`.
   - Maintain `docs/SOPS/README.md` as an index when creating or updating SOPs.
   - Use `assets/sop-template.md` for new SOPs and `assets/sops-readme-template.md` when creating the index.
   - Mark unresolved points explicitly. Do not leave placeholders such as `TBD`, `as discussed`, or angle-bracket template text in final files unless they are inside `Open Questions`.
   - If drafting an agent skill, follow `references/cross-agent-compatibility.md` and use `assets/portable-skill-template.md`.

7. Review before finishing.
   - Read `references/review-rubric.md` and self-check the SOP for missing screening, hidden assumptions, absent owner, weak verification, and unsafe automation.
   - Summarize what changed, what remains uncertain, and what requires human review.

## Required Conversation Behaviors

### One-Question Interview

When the user is still clarifying a vague process, ask one high-leverage question at a time. Prefer:

```text
Question: <one question>
Why it matters: <risk or boundary>
My recommended default: <reasonable default>
```

Ask multiple questions at once only when the user explicitly asks for a checklist or when collecting a small set of factual fields before writing.

### Constructive Challenge

When challenging the user's plan, use this shape:

```text
I want to challenge one assumption here: <assumption>.
Risk: <what can fail or be harmed>.
Recommended adjustment: <safer default>.
Decision needed: <what the human must confirm>.
```

Do not use challenge as performative disagreement. Challenge only when it improves correctness, safety, maintainability, or executability.

### Major Decision Options

For major decisions, use:

```markdown
Decision: <question>

Option A: <approach>
- Pros:
- Cons:
- Best when:

Option B: <approach>
- Pros:
- Cons:
- Best when:

Recommendation:
<recommended option and why>

Human decision needed:
<confirmation or unresolved tradeoff>
```

Major decisions include automation level, trigger cadence, information sources, screening thresholds, approval gates, escalation rules, output format, owner, maintenance cadence, risk tolerance, and whether humans or agents execute the work.

### Document Landing Prompt

When the conversation seems near completion, the user says phrases like "差不多", "可以了", "先这样", "明白了", "good enough", or the key decisions are clear enough to draft, ask:

```text
We now have enough context to land this as a reusable SOP or agent playbook. Should I write it into docs/SOPS/ now?
```

If a few critical details are still missing, ask:

```text
This discussion feels close to landing. I still need <1-3 missing items>; after that I can write it into docs/SOPS/. Should we fill those in now?
```

## Output Contract

Default file layout:

```text
docs/SOPS/
├── README.md
└── <sop-slug>.md
```

Use one SOP file for each recurring operational process. Create additional files only when the user explicitly wants multiple SOPs or a glossary would clearly reduce repeated explanation.

Each SOP should include the relevant sections from this minimum set:

- Metadata
- Purpose
- Intended User
- Physical Context
- Scope
- Non-Scope
- Roles And Responsibilities
- Inputs
- Outputs
- Tools And Resources
- Positive Screening
- Negative Screening
- Workflow
- Decision Points
- Human Approval Gates
- Agent Operating Rules
- Stop Conditions
- Exceptions And Escalation
- Verification
- Examples And Counterexamples
- Maintenance
- Sources
- Confirmed Facts
- Assumptions
- Unknowns
- Open Questions

Keep the SOP as shallow as the work deserves. Do not turn simple operational guidance into a complex system design document.

## Cross-Agent Compatibility

Waymark itself should stay portable: a plain skill folder with `SKILL.md`, optional `references/`, optional `assets/`, and UI metadata only as optional adapter material. Do not make the core workflow depend on Codex-only, Cursor-only, or Claude-only files.

When installing or recommending installation targets, use tool-native locations:

- Codex: the user's Codex skills directory or the repo's supported skill location.
- Cursor: `.cursor/skills/<skill-name>/SKILL.md` for skills, `.cursor/rules/*.mdc` for persistent project rules.
- Claude Code: `.claude/skills/<skill-name>/SKILL.md` for skills, `CLAUDE.md` and `.claude/rules/*.md` for persistent project rules.

When Waymark creates an agent skill draft, make the draft portable across Codex, Cursor, and Claude Code by default:

- Use a canonical `SKILL.md` as the single source of truth.
- Keep frontmatter to portable fields unless the user asks for a tool-specific adapter.
- Put detailed question banks, rubrics, examples, and templates in `references/` or `assets/`.
- Avoid putting core behavior only in `agents/openai.yaml`, `CLAUDE.md`, `.cursor/rules/`, or another adapter file.
- If adapters are needed, keep them thin and point back to the canonical `SKILL.md`.
- Include installation notes for all three targets when the user asks for a distributable skill.

Generated skill drafts should not assume they are only for Codex unless the user explicitly narrows the target.

## Common Patterns

### Monitoring Playbook

Use for recurring research, news, product, competitor, risk, or sentiment monitoring. Emphasize sources, screening thresholds, deduplication, severity, output format, escalation, and maintenance of tracked entities.

Example concerns:
- What counts as a new product versus a promotion, repackaging, rumor, or duplicate report?
- Which brands, sources, regions, and languages are in scope?
- Is the process optimized to avoid false positives or false negatives?
- What requires immediate escalation to a human?

### Onboarding SOP

Use for training plans, role ramp-up, and human-agent collaboration habits. Separate:
- Knowledge and skills needed in the first days.
- Skills learned through supervised work over weeks.
- Long-term judgment built through examples, reflection, and review loops.
- How the new person should collaborate with specialized agents safely.

### Screening Workflow

Use for intake, triage, qualification, lead review, incident review, compliance checks, hiring screens, and other boundary-heavy tasks. Emphasize positive examples, counterexamples, exclusion rules, and escalation.

### Human-Agent Collaboration Guide

Use when a process mixes human judgment and agent support. Emphasize what the agent may do, what it must not infer, what outputs need human approval, and how learning from execution should update the SOP.

### Portable Agent Skill Draft

Use when the process should become a reusable agent skill. Emphasize trigger description, interview protocol, challenge rules, output contract, resources, validation, and installation targets for Codex, Cursor, and Claude Code.

## Resource Map

- Read `references/question-bank.md` when selecting interview questions.
- Read `references/review-rubric.md` before declaring an SOP ready.
- Read `references/cross-agent-compatibility.md` when creating or reviewing an agent skill draft.
- Use `assets/sop-template.md` as the default SOP structure.
- Use `assets/sops-readme-template.md` for a new SOP index.
- Use `assets/portable-skill-template.md` when the output is a skill draft.
