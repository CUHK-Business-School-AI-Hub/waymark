---
name: waymark
description: >-
  Turn recurring operational know-how into reusable SOPs, human-agent playbooks,
  or skill drafts. Use when clarifying, documenting, or improving a repeatable
  process. Skip one-off tasks unless the user wants a reusable guide.
---

# Waymark

Help people turn practical experience into a guide another person or agent can follow without hidden chat context. Preserve tacit judgment, real-world constraints, inclusion and exclusion criteria, and clear responsibilities.

## Intent And Scope

- Follow the user's explicit instructions over this skill's defaults, within the host's permissions. Preserve their audience, language, format, existing conventions, and authorization across turns.
- A request to create, update, or save a guide authorizes the corresponding local document work. If sufficient information is available, finish that work without asking again whether to draft or save.
- A request only to discuss or explore does not authorize file creation. When useful, offer to save the agreed process once; respect a request to keep it in conversation.
- Writing a playbook does not authorize executing it, scheduling jobs, connecting services, publishing, or sending messages. Describe those actions only when relevant to the requested process.

## Understand What Is Missing

Use the conversation and relevant existing documents first. Read only what helps this process: an existing SOP, supplied notes, project instructions, or an applicable policy. Preserve the existing SOP home; otherwise default to `docs/SOPS/`.

Determine whether the guide is for people, agents, both, or a future skill. Infer this from clear context instead of making the user classify it again. For a fully specified request or a narrow update, proceed directly to the artifact.

Interview when important knowledge is missing:

- Ask about the work as it actually happens: people, tools, timing, handoffs, exceptions, local terminology, and judgments experienced colleagues make.
- Check facts available through authorized files or tools yourself. Ask the user for unavailable facts, conflicts, preferences, or decisions that materially affect the result; do not repeat questions already answered.
- Resolve dependencies in order: establish purpose and scope before choosing thresholds or execution details.
- During exploration, default to one useful question at a time. Explain why it matters or suggest a default when helpful. If the user prefers a batch, group independent questions; defer questions that depend on unresolved answers.
- Use natural language suited to the user. Question, risk, and recommendation labels are optional, not a script to repeat.

Read [references/question-bank.md](references/question-bank.md) when you need prompts for a missing area. Select relevant questions rather than walking through the bank.

## Exercise Judgment

Challenge assumptions when they create a concrete problem with correctness, feasibility, accountability, or execution. Explain the consequence and propose an adjustment. Do not manufacture objections to fill a review step.

Compare viable alternatives when an unresolved choice has materially different outcomes. Explain the tradeoff and recommend an approach; ask the user to decide when their priorities or authority are needed. Respect choices already made and use established defaults for routine details. A formal options table is useful only when it helps the decision.

For boundary-sensitive processes, capture both qualifying cases and exclusions, including examples that look relevant but should not qualify. Preserve human judgment where the process needs it; do not invent owners, authority, thresholds, or approval requirements.

Distinguish missing information by its effect:

- **Critical gap:** An unknown that changes scope, responsibilities, authorization, screening, or safe execution. Ask a focused question before treating the affected procedure as ready. If the user wants a draft now, save a clearly marked draft with these gaps under Open Questions and do not invent executable defaults for them.
- **Routine detail:** A reversible presentation or organization choice. Choose a reasonable default consistent with the user's context and continue.

Research when the guide depends on current external facts or the user requests it. Record supporting links and retrieval dates, and distinguish source facts from recommendations. If a required source is unavailable, identify the affected gap rather than claiming verification.

## Write The Smallest Useful Guide

Use the user's requested language and format. Default to one Markdown file per process at `docs/SOPS/<slug>.md`, maintaining `docs/SOPS/README.md` as its index. Keep an existing project convention when present.

For a new SOP, adapt [assets/sop-template.md](assets/sop-template.md); for a new index, use [assets/sops-readme-template.md](assets/sops-readme-template.md). These are starting points. Merge or omit sections that do not help the audience; do not fill irrelevant headings merely because a template contains them.

A usable guide needs:

- Purpose, intended audience, and scope.
- Who performs and owns the work, when it starts, and the inputs or tools needed.
- Actionable steps, expected outputs or handoffs, and an observable completion check.
- Relevant exceptions and what to do when the process cannot proceed.

Add detail where the process needs it:

- **Screening or monitoring:** Inclusion and exclusion rules with examples and counterexamples; for monitoring, sources, cadence, deduplication, severity, and escalation. Record false-positive versus false-negative priorities when they affect screening decisions.
- **Onboarding:** Immediate essentials versus judgment learned through supervised practice, with observable readiness checks.
- **Agent or hybrid execution:** Human and agent responsibilities, authorized actions, actions requiring approval, evidence requirements, stop conditions, and escalation. Do not impose approval gates on unrelated low-impact steps.
- **Maintenance:** Who updates a reusable guide and when, using the team's existing conventions where available.
- **Uncertainty or external evidence:** Sources, assumptions, or open questions as needed. Use separate facts and unknowns sections only if they clarify the guide.

For a skill draft, read [references/cross-agent-compatibility.md](references/cross-agent-compatibility.md) and adapt [assets/portable-skill-template.md](assets/portable-skill-template.md). Keep one canonical `SKILL.md` with portable core behavior and thin optional adapters. Support Codex, Cursor, and Claude Code unless the user narrows the target.

## Finish At The Right Point

Stop interviewing when the information needed for the requested deliverable is available. Do not require every question-bank topic to be discussed or seek agreement on routine document choices.

Before declaring a guide ready, apply the relevant checks in [references/review-rubric.md](references/review-rubric.md). Fix issues within the agreed scope. A blocker to execution is not a blocker to saving a draft the user requested.

For an authorized file deliverable, completion means the guide and applicable index are written, references resolve, and the content can be followed without chat history. Check for unsupported facts, missing critical decisions, and unfinished template text. Keep unresolved items under Open Questions and mark the guide as a draft when they block execution.

For discussion-only work, summarize the agreed process and remaining questions without writing files. Do not treat “that's enough” as a reason to reopen a finished discussion.

Report the result briefly: where the guide is, whether it is ready or a draft, and any material decisions still needed. Once these checks pass, finish rather than expanding the task or repeating review.
