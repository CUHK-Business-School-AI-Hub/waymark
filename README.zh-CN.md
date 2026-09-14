# Waymark

**把“这件事我来教你”，变成团队随时能用的一份指南。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文（香港）](README.zh-HK.md)

你知道工作该怎么做，但要写清楚，往往没那么容易：哪些情况要破例、什么时候靠判断、老同事觉得理所当然的细节，都可能漏掉。

Waymark 陪你一次理清一个关键问题，把这些经验整理成可复用的标准操作流程（SOP）或 AI 智能体执行指南。一个还没想完整的点子、一套现有流程、几段零散笔记，都可以作为起点。不用先写好需求书。

它是适用于 **Codex、Cursor 和 Claude Code** 的 Agent Skill：一组供智能体读取的指引和模板文件。

## 从身边的一件事开始

- “帮新同事上手，不用每天重复问同样的问题。”
- “我们在追踪竞品，但每个人对什么算重要消息，理解都不一样。”
- “一起说清楚哪些事可以交给 AI，什么时候必须由人接手。”
- “这件事我在就能做好，想让交接也顺畅一点。”

Waymark 适合需要反复执行的工作，比如日常监测、入职培训、筛选、审批和人机协作。简单的一次性任务，直接交给智能体就好；如果你也想留下可复用指南，再用 Waymark。

## 用起来是什么样？

1. **先聊你的实际情况。** Waymark 会使用相关现有文档，只有重要细节缺失时，才追问参与的人、工具、时间安排和现实限制。
2. **一起想清楚难点。** 探索阶段一次问一个问题，有帮助时会给出建议答案，也会温和地指出可能出问题的假设。遇到尚未决定、且确实存在取舍的选择，会比较可行方案。已有资料会直接使用，不会为了走流程重复提问。
3. **把边界说清楚。** 哪些情况要处理，哪些要排除，哪些需要人来判断，都一起确认。不确定的地方会明确留下。
4. **整理成用得上的文档。** 如果你已要求生成指南，资料足够后 Waymark 就会写好，不再重复询问是否保存。如果你只想讨论，结果就留在对话里。默认保存在 `docs/SOPS/`，并维护索引，方便下次查找。

成果可以是给人看的 SOP、给智能体执行的指南、人机协作流程，或一份技能草稿。文档默认使用你的语言，也可以指定其他语言。只保留用得上的章节；如果你希望在关键事项尚未确定时先保存草稿，文档会标明草稿状态，并列出待确认问题。

## 安装

下载或克隆[本仓库](https://github.com/CUHK-Business-School-AI-Hub/waymark)，在下表中选择**一个**位置创建 `waymark` 文件夹，将 `SKILL.md`、`references/` 和 `assets/` 放进去。也可以加入 `agents/`，供 Codex 显示技能信息。不需要复制演示文稿或生成的输出文件。

| 工具 | 只用于当前项目 | 用于本机各项目 |
| --- | --- | --- |
| Codex | `.agents/skills/waymark/` | `~/.agents/skills/waymark/` |
| Cursor | `.cursor/skills/waymark/` | `~/.cursor/skills/waymark/` |
| Claude Code | `.claude/skills/waymark/` | `~/.claude/skills/waymark/` |

项目路径以你准备使用 Waymark 的项目为起点，`~` 表示用户主目录。安装后，文件路径应以 `waymark/SKILL.md` 结尾。

以上路径于 2026 年 9 月 12 日核对，参考 [Codex](https://learn.chatgpt.com/docs/build-skills)、[Cursor](https://cursor.com/docs/skills) 和 [Claude Code](https://code.claude.com/docs/en/skills) 官方文档。个人目录的安装适用于本机，远程环境可能需要另外安装。

## 试着说一句

安装后，可以这样告诉智能体：

```text
请使用 waymark 技能，帮我们理清每天追踪竞品的流程。
先访谈我，帮我发现遗漏，再把商定的流程整理成 SOP，
放在 docs/SOPS/，使用简体中文。
```

在 Codex CLI 或 IDE 扩展中可以用 `$waymark`，在 Claude Code 中可以用 `/waymark`，也可以通过工具的技能菜单选择。如果没看到它，检查安装路径，再开启新会话。

例如，对话可以这样开始（以下是示意，并非实际运行记录）：

> **你：** 我们想每天看看竞品发布了什么，还有哪些客户投诉。
>
> **Waymark：** 团队拿到每日摘要后，会用它做什么决定？我建议先把用途定为“挑出值得进一步了解的事情”，这样更容易确定收录范围。
>
> **你：** 产品经理每天早上看一遍，选出需要跟进的内容。

接下来再逐步明确消息来源、排除条件、分工和上报规则。最终目录可能是：

```text
docs/SOPS/
├── README.md
└── competitor-monitoring.md
```

指南会记录商定的步骤、正反例、检查方法、负责人和待确认问题。写好指南后，如需定时监测或连接外部工具，还需要另外实施。

## 为什么做 Waymark？

Waymark 的灵感来自 Matt Pocock 的 [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)：在执行计划之前，先通过追问把它想清楚。感谢 Matt 分享这个方法。

Waymark 把这种做法带到日常业务中，特别关注隐性经验、纳入与排除标准、人的职责，以及能让下一位同事照着做的文档。项目独立维护，使用时无需安装上游技能。

## 文件里有什么？

[SKILL.md](SKILL.md) 定义技能行为。[references/](references/) 包含问题库、检查标准和兼容性说明；[assets/](assets/) 提供文档模板。[agents/openai.yaml](agents/openai.yaml) 是可选的 Codex 界面信息。

## 一起把它用得更好

有没有一句特别管用的追问、一段不太顺畅的访谈，或一次暴露出遗漏的交接？欢迎通过 [Issue](https://github.com/CUHK-Business-School-AI-Hub/waymark/issues) 分享，也可以参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。分享例子前请去掉私人信息；修改共通内容时，也请同步三种语言的 README。

采用 [MIT 许可证](LICENSE)。
