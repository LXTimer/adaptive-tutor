# Adaptive Tutor

English · [简体中文](README.zh-CN.md)

A tutor for any subject, from a question about a proof to a photography project on your phone. Tell it what you want to do, how much help you want and what you have available. It can teach in your language, work from your materials and pick up from a saved stopping point.

> **You** · I divided both sides of x² = x by x and got 1. One hint only.
>
> **Tutor** · What condition must hold for that division to be valid?

When you want the solution, ask. The [rest of this conversation](examples/mathematics.md) shows the reasoning and a fresh problem that tests the same idea.

## Try it

With the skill installed, start in ordinary language. You can switch approaches mid-conversation.

- “Teach me French café orders. Play the server. Save corrections until I say stop.”
- “Use only this chapter. Draw the mechanism in three steps, then check my explanation against it.”
- “I have 20 minutes. Give me a five-point mock exam. I may revise answers before I submit.”
- “I read chapter 2, solved Q4 with a clue and skipped Q5. Give me a handoff I can paste into a new chat.”

In a text-only chat, paste this short starter and replace the last line.

```text
Teach in my language and start with the question I ask. Use one concrete example
when it helps. Respect my limits on hints and answers. In a live quiz, ask one
question and wait. Distinguish what I saw, did with help and did independently.
Use only materials you can access. Keep progress in this chat unless asked.
I want to learn how two descriptions of the same event can both be true.
```

## Install or build

For a project install, extract the **skill ZIP** into the parent directory in the table. The resulting path ends in `adaptive-tutor/SKILL.md`. If you downloaded the repository source instead, copy `SKILL.md`, `LICENSE` and the `agents`, `references`, `assets` and `scripts` directories together into that folder.

| Client | Parent directory | Explicit invocation | Checked here |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `$adaptive-tutor` | Project discovery and sampled conversations in CLI 0.171.0 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `/adaptive-tutor` | Skill and slash command listed in 2.1.179. No authenticated model test |
| Other [Agent Skills](https://agentskills.io/specification) clients | Follow the host's instructions | Host dependent | Untested |

Start a new session in the project and try an invocation followed by a request. To update, replace just the installed folder with a fresh copy. To uninstall, remove that folder. Keep your own work elsewhere.

To build both distributions from source, run these commands with Python 3.10 or later. The build uses the standard library.

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

- `dist/adaptive-tutor.zip` contains the complete runtime and license.
- `dist/adaptive-tutor-portable.md` is a standalone prompt for plain chat. Paste its contents before the learning request. It includes the core rules, teaching modes and evidence guidance. Templates, scripts and the other detailed guides stay outside the prompt.

Ordinary tutoring needs no Python, browser or local server. Access to files, web search, code execution, audio and interactive controls depends on the host. The tutor can work with pasted text or numbered steps when tools are unavailable.

## One fence, many gardens

Can two rectangular gardens use the same 24 metres of fence and cover different areas? Download [the HTML lesson](assets/interactive-lesson.html) and open it locally. Use the arrow keys on the slider or drag it. Predict what happens when the width goes from 5 to 6 metres, then compare the diagram and calculation. With JavaScript disabled, the page opens a paper exercise with a self-check.

[![The garden is five metres wide and seven metres long. The shaded grid covers 35 square metres.](docs/lesson-preview.png)](assets/interactive-lesson.html)

**Practice** keeps each answer, review flag and hint separate while the page is open. Solutions live in the HTML source, so use this page for self-study. For an exam, request a separate, questions-only copy.

## How the teaching changes

The skill chooses among [18 teaching modes](references/teaching-modes.md) by intent. It draws on [22 short guides](SKILL.md#further-guidance) as needed. You can ask for a direct answer, a guided question, a critique or a full course without learning commands.

| What you need | Example |
| --- | --- |
| A short answer or a deeper explanation | [What does print return?](examples/quick-explanation.md) · [Why two Python lists change together](examples/programming.md) |
| Check your mental model | [Draw condensation twice](examples/natural-sciences.md) · [Find the lost solution](examples/mathematics.md) |
| Weigh competing claims | [A diary and a newspaper](examples/humanities.md) · [A handout and a lecture disagree](examples/research-reading.md) |
| Practice a skill | [Order lunch in French](examples/language-learning.md) · [Fold a booklet](examples/practical-skills.md) |
| Make and revise something | [Critique a composition](examples/creative-skills.md) · [Tell a story in three photos](examples/project-learning.md) |
| Assess and continue | [Revise answers before submission](examples/exam-preparation.md) · [Resume Q8 in a new conversation](examples/continuous-learning.md) |

These examples are authored walkthroughs. For an unfamiliar subject, the tutor starts with [what you want to be able to do](references/domain-adaptation.md). A learner who explains a method, uses a hint or applies it independently has shown three different things. This distinction guides [the next exercise](references/adaptive-learning.md) and [later review](references/review-and-retention.md).

## Keep your work

Ask for a [study plan](assets/study-plan.md), [Cornell notes](assets/cornell-notes.md), a [knowledge card](assets/knowledge-card.md), a [mistake notebook](assets/mistake-notebook.md) or an [assessment rubric](assets/assessment-rubric.md). The [optional Anki exporter](references/learning-outputs.md#optional-anki-export) converts plain-text JSON notes into UTF-8 import files for basic, reversed and cloze cards.

For a new session, copy a [learning handoff](assets/learning-progress.md) including the pending item, help received and next action. By default the tutor keeps progress in the conversation. Your chat provider controls its own history. Keep personal notes outside the installation and review sensitive material before sharing it. A text transcript alone cannot establish pronunciation or physical technique.

## Evaluation and contribution

The [evaluation rubric](evals/quality-rubric.md) separates 30 discovery queries from 180 teaching scenarios. Automated checks cover structure, replay mechanics, real file import and browser interactions. Only selected cases have been run with a model. Results depend on the model, the client and the task.

See [Contributing](CONTRIBUTING.md) for checks, controlled comparisons and the [projects that informed this design](CONTRIBUTING.md#design-references), including both Vibe Learning projects. The [learning strategies guide](references/learning-science.md) links to the teaching research behind the exercises.

[MIT License](LICENSE) · © 2026 LXTimer
