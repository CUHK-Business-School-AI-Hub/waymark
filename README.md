# Waymark

**Turn “let me explain how we do this” into a guide your team can actually use.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文（香港）](README.zh-HK.md)

You know how the work gets done. Writing it down is often the hard part: the exceptions, the judgment calls, the things an experienced colleague just knows.

Waymark helps you talk through that knowledge, one useful question at a time, and turn it into a reusable standard operating procedure (SOP) or AI agent playbook. Bring a rough idea, an existing process, or a few messy notes. You don't need a finished brief to get started.

It is an Agent Skill for **Codex, Cursor, and Claude Code**: a folder of instructions and templates that your agent can read.

## Start with something familiar

- “Help our new colleague learn the job without asking the same questions every day.”
- “We track competitors, but everyone has a different idea of what counts as news.”
- “Let's agree on what AI can handle and when a person should step in.”
- “This process works when I'm here. Help me make it easier to hand over.”

Waymark is a good fit for recurring work: monitoring, onboarding, screening, approvals, and human–AI collaboration. For a simple one-off task, use your agent directly unless you also want a reusable guide.

## What working with Waymark feels like

1. **Start with your situation.** Waymark uses relevant existing documents, then asks about people, tools, timing, and practical constraints where important details are missing.
2. **Work through the tricky parts.** It asks one question at a time during exploration, offers a suggested answer when useful, and gently challenges assumptions that could cause problems. For unresolved choices with meaningful tradeoffs, it compares viable options. It uses information you have already supplied and skips unnecessary questions.
3. **Make the boundaries clear.** Together, you identify what belongs, what should be excluded, and what needs human judgment. Uncertain details stay visible.
4. **Save something useful.** If you have asked for a guide, Waymark writes it once there is enough information, without asking you to authorize saving again. If you only want to talk, it keeps the result in the conversation. The default home is `docs/SOPS/`, with an index to help you find it again.

The output can be a guide for people, an agent playbook, a combined workflow, or a draft skill. Documents use your language unless you request another one. Only useful sections are included. If you request a draft before critical decisions are settled, those gaps are listed clearly and the guide is marked as a draft.

## Install

Download or clone [this repository](https://github.com/CUHK-Business-School-AI-Hub/waymark), then create a `waymark` folder in **one** of the locations below. Copy `SKILL.md`, `references/`, and `assets/` into it; optionally include `agents/` for Codex UI metadata. You don't need the presentation or generated output files.

| Tool | For this project | For your local projects |
| --- | --- | --- |
| Codex | `.agents/skills/waymark/` | `~/.agents/skills/waymark/` |
| Cursor | `.cursor/skills/waymark/` | `~/.cursor/skills/waymark/` |
| Claude Code | `.claude/skills/waymark/` | `~/.claude/skills/waymark/` |

Project paths are relative to the project where you want to use Waymark. `~` means your home folder. In every case, the final path should end in `waymark/SKILL.md`.

These paths follow the official [Codex](https://learn.chatgpt.com/docs/build-skills), [Cursor](https://cursor.com/docs/skills), and [Claude Code](https://code.claude.com/docs/en/skills) documentation, checked on 12 September 2026. Local personal installations apply to your machine; remote environments may need their own installation.

## Try it

After installation, ask your agent:

```text
Use the waymark skill to help us clarify our daily competitor monitoring process.
Interview me first, help me spot gaps, and turn the agreed process into an SOP
in docs/SOPS/. Write it in English.
```

In Codex CLI or the IDE extension, you can mention `$waymark`; in Claude Code, use `/waymark`. You can also select the skill through your tool's skill menu. If it doesn't appear, check the installation path and start a new session.

For example, a conversation might begin like this (illustrative, not a recorded run):

> **You:** We want to keep an eye on competitor launches and customer complaints.
>
> **Waymark:** What will your team do with the daily summary? I'd suggest using it to decide what deserves a closer look; that will help us choose what to include.
>
> **You:** The product manager will review it each morning and pick anything that needs follow-up.

From there, you can work out sources, exclusions, responsibilities, and escalation rules. A resulting folder might look like:

```text
docs/SOPS/
├── README.md
└── competitor-monitoring.md
```

The guide records the agreed steps, examples and counterexamples, checks, ownership, and open questions. Creating it does not set up a scheduled monitor or connect external tools; those are separate implementation tasks.

## Why Waymark?

Waymark is inspired by Matt Pocock's [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) and its habit of questioning a plan before running with it. Thank you, Matt, for sharing that approach.

Waymark brings that spirit to everyday operations, with attention to tacit knowledge, inclusion and exclusion criteria, human responsibilities, and a document someone else can follow later. It is maintained independently and doesn't require the upstream skills to be installed.

## Inside the skill

[SKILL.md](SKILL.md) defines the behavior. [references/](references/) holds the question bank, review rubric, and compatibility guidance; [assets/](assets/) contains the document templates. [agents/openai.yaml](agents/openai.yaml) provides optional Codex metadata.

## Help make it better

Have a question that worked well, an awkward interview, or a handover that exposed a gap? We'd love to learn from it. Open an [issue](https://github.com/CUHK-Business-School-AI-Hub/waymark/issues) or see [CONTRIBUTING.md](CONTRIBUTING.md). Please remove private details from examples and keep the three README versions aligned when changing shared information.

Released under the [MIT License](LICENSE).
