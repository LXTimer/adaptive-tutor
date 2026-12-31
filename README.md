# ![Adaptive Tutor](docs/banner.svg)

<p align="center">
  <strong>Learn any subject in your language, one question, project or practice session at a time.</strong>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#quick-start">Quick&nbsp;start</a> ·
  <a href="#interactive-lesson">Demo</a> ·
  <a href="#examples">Examples</a>
</p>

<p align="center">
  <a href="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validation on main"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT license"></a>
</p>

**[v1.0.0 release notes](https://github.com/LXTimer/adaptive-tutor/releases/tag/v1.0.0)** · [Download skill ZIP](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor.zip) · [Download portable prompt](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor-portable.md)

> **You** · I divided both sides of x² = x by x and got 1. One hint only.
>
> **Tutor** · What condition must hold for that division to be valid?

Ask for the full solution when you're ready, then try a fresh problem. [Follow the conversation →](examples/mathematics.md)

## Quick start

**Using Codex or Claude Code?** Extract the [skill ZIP](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor.zip) into the directory below for your client. It already contains the `adaptive-tutor` folder. No build or renaming is required.

- [Codex](https://learn.chatgpt.com/docs/build-skills) uses `.agents/skills/`. Invoke with `$adaptive-tutor`.
- [Claude Code](https://code.claude.com/docs/en/skills) uses `.claude/skills/`. Invoke with `/adaptive-tutor`.

Open a new session in your project. Try this in Codex, or replace the leading `$` with `/` in Claude Code.

```text
$adaptive-tutor Help me order lunch in French.
Play the server. Save corrections until I say stop.
```

<details>
<summary><strong>Using a plain chat?</strong> Copy this starter and change the last line.</summary>

```text
Teach in my language and start with the question I ask. Use one concrete example
when it helps. Respect my limits on hints and answers. In a live quiz, ask one
question and wait. Distinguish what I saw, did with help and did independently.
Use only materials you can access. Keep progress in this chat unless asked.
I want to learn how two descriptions of the same event can both be true.
```

Or [download the portable prompt](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor-portable.md), paste the Markdown into a new chat and add your learning goal.

</details>

<details>
<summary>Check the installation, update or uninstall</summary>

Look for `.agents/skills/adaptive-tutor/SKILL.md` in Codex or `.claude/skills/adaptive-tutor/SKILL.md` in Claude Code. Avoid an extra folder between the skill name and `SKILL.md`.

Keep personal work outside the installed folder. To update, replace that folder with a fresh copy. To uninstall, remove it and start a new session.

</details>

## Interactive lesson

**Can the same fence enclose more space?** In this example, 24 metres of fencing make a 5 × 7 metre garden. Predict the area when you increase the width to 6 metres, then try the slider or arrow keys.

[![A 5 m by 7 m garden covers 35 grid squares. The slider changes its width while the perimeter stays fixed.](docs/lesson-preview.png)](assets/interactive-lesson.html)

Open [the lesson file](assets/interactive-lesson.html) on GitHub, choose **Download raw file** and open the saved HTML file in your browser. With scripts disabled, you'll get a paper exercise and a self-check.

<details>
<summary><strong>See the practice view</strong> · Write an answer, reveal a hint and mark a question for review</summary>

![Question 3 is marked for review. A learner has typed a response and opened the hint. The solution is still closed.](docs/practice-preview.png)

Each question keeps its own answer and review flag until you reload or close the page. The HTML contains the solutions. For a mock exam, ask for a separate question sheet without a key.

</details>

## Examples

The tutor chooses among [18 teaching modes](references/teaching-modes.md) using [what you want to do](references/domain-adaptation.md). You can change direction at any point. These 12 example dialogues were written to show how that works.

| What you need | Example |
| --- | --- |
| A short answer or a deeper explanation | [What does print return?](examples/quick-explanation.md) · [Why two Python lists change together](examples/programming.md) |
| Check your mental model | [Draw condensation twice](examples/natural-sciences.md) · [Find the lost solution](examples/mathematics.md) |
| Weigh competing claims | [A diary and a newspaper](examples/humanities.md) · [A handout and a lecture disagree](examples/research-reading.md) |
| Practice a skill | [Order lunch in French](examples/language-learning.md) · [Fold a booklet](examples/practical-skills.md) |
| Make and revise something | [Critique a composition](examples/creative-skills.md) · [Tell a story in three photos](examples/project-learning.md) |
| Assess and continue | [Revise answers before submission](examples/exam-preparation.md) · [Resume Q8 in a new conversation](examples/continuous-learning.md) |

## Pick up where you left off

> I read chapter 2, solved Q4 with a hint and skipped Q5. Give me a note for my next session.

| What happened | What to do next |
| --- | --- |
| Read chapter 2 | Check whether you can explain the main idea. |
| Solved Q4 with help | Try a similar question without the hint. |
| Skipped Q5 | Resume at Q5 before deciding what needs review. |

Copy a [handoff](assets/learning-progress.md) into the next chat. The tutor uses [demonstrated skills](references/adaptive-learning.md) to plan [later review](references/review-and-retention.md). By default progress stays in the conversation. Your provider controls chat history. Check for sensitive details before sharing notes.

**Reusable templates** · [Study plan](assets/study-plan.md) · [Cornell notes](assets/cornell-notes.md) · [Knowledge card](assets/knowledge-card.md) · [Mistake notebook](assets/mistake-notebook.md) · [Rubric](assets/assessment-rubric.md)

The optional [Anki exporter](references/learning-outputs.md#optional-anki-export) converts JSON notes to UTF-8 import files for basic, reversed and cloze cards.

## Build from source

Use Python 3.10+ to build both formats with the standard library. Ordinary tutoring needs no Python, browser or local server.

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

- `dist/adaptive-tutor.zip` contains the complete runtime and license.
- `dist/adaptive-tutor-portable.md` is a standalone prompt for plain chat. Paste its contents before the learning request. It includes the core rules, teaching modes and evidence guidance. Templates, scripts and the other detailed guides stay outside the prompt.

## Compatibility and testing

- **Codex CLI 0.171.0** discovered the skill and ran sample conversations. **Claude Code 2.1.179** listed the skill and slash command. Authenticated Claude conversations and other [Agent Skills](https://agentskills.io/specification) clients remain untested.
- The host determines access to files, search, code, audio and interactive controls. You can paste excerpts or request text steps. A transcript alone cannot establish pronunciation or physical technique.
- The [evaluation suite](evals/quality-rubric.md) covers 30 discovery queries and 180 teaching scenarios. Real model spot checks covered 14 cases across 12 categories. CI checks the package, replay tools, Anki import and browser interactions.

[22 teaching guides](SKILL.md#further-guidance) · [Learning research](references/learning-science.md) · [Design references](CONTRIBUTING.md#design-references) · [Contributing](CONTRIBUTING.md) · [MIT © LXTimer](LICENSE)
