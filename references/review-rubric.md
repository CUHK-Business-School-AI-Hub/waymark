# Waymark Review Rubric

Use the checks relevant to the audience and process before declaring a guide ready. Review content, not heading counts. Fix issues within the requested scope; do not expand the task to satisfy inapplicable checks.

Blocking issues prevent a guide from being declared ready for execution. They do not prevent saving an explicitly requested draft: mark it Draft, put critical gaps under Open Questions, and do not invent the missing decisions.

## Blocking Issues

- The SOP depends on hidden chat context instead of written content.
- Owner, executor, or approver is missing for work that needs accountability.
- Scope is present but non-scope is missing for a boundary-sensitive process.
- Positive screening exists but negative screening is missing.
- Negative screening exists but lacks counterexamples.
- Agent autonomy is described without human approval gates for high-risk actions.
- An unresolved consequential tradeoff was silently decided without the necessary user priorities or authority.
- Sources are required but not listed, or current external facts were not verified.
- The SOP contains unresolved placeholders such as `TBD`, `TODO`, `<placeholder>`, or `as discussed` outside `Open Questions`.
- Verification is missing or cannot be observed.
- Stop conditions are missing for an agent-executed or automated process.

## Advisory Issues

- The SOP is longer than needed for the process.
- The workflow describes ideal behavior but not common exceptions.
- The output format is vague.
- The maintenance owner or review cadence is missing.
- A boundary-sensitive process has examples but lacks useful counterexamples.
- The burden on human executors has not been checked.
- Terms with local meanings are not defined.
- The SOP does not say whether it is for humans, agents, or both.

## Human SOP Checks

- The workflow can be followed by the intended person without hidden training.
- For training or onboarding, the SOP separates immediate essentials from judgment developed through practice.
- Time burden, skipped-step risk, and training needs are acknowledged.
- Records and handoffs are clear.

## Agent Playbook Checks

- The agent knows what it may do, must ask before doing, and must not infer.
- Tools, sources, inputs, and output format are explicit.
- Conflicting or insufficient evidence has a defined behavior.
- Escalation criteria are concrete.
- For screening, the SOP states false-positive versus false-negative priorities when they affect decisions.

## Agent Skill Draft Checks

- The draft has a canonical `SKILL.md` that contains the portable core behavior.
- The trigger description names when to use and when not to use the skill.
- Core behavior does not live only in Codex, Cursor, Claude, or UI-specific adapter files.
- References and assets are separated from the core instructions when they would bloat `SKILL.md`.
- Installation notes cover Codex, Cursor, and Claude Code unless the user explicitly targets one tool.
- Any tool-specific adapters are thin and point back to the canonical skill source.

## Monitoring Checks

- Tracked entities, source types, keywords, cadence, deduplication, severity, and escalation rules are explicit.
- New item, negative signal, duplicate, rumor, and non-event definitions are clear.
- Report recipients and required evidence are specified.

## Onboarding Checks

- First-day, first-week, and longer-term learning goals are separated.
- Learning-by-doing loops are explicit.
- Human-agent collaboration skills and verification habits are included.
- Readiness criteria are observable.

## Interaction And Completion Checks

- Existing facts and settled decisions were reused; only material gaps prompted questions.
- Already-authorized local drafting or saving did not require repeated confirmation.
- Discussion-only requests produced no files.
- A requested file deliverable and its applicable index exist, with valid local references.
- The final response accurately distinguishes a ready guide from a draft with execution blockers.
- Once relevant checks pass, stop; do not repeat reviews without a new issue.
