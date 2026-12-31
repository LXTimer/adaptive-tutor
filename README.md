<p align="center">
  <img src="docs/banner.svg" alt="Adaptive Tutor" width="920">
</p>

<p align="center">
  <strong>An adaptive tutor skill for any subject, language or practical skill — grounded in your questions, your materials and what you can actually do.</strong>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#installation-and-running">Installation</a> ·
  <a href="#usage-examples">Examples</a> ·
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <a href="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI validation status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT license"></a>
  <a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/Agent_Skills-specification-123f37" alt="Agent Skills specification"></a>
  <a href="https://skills.sh/LXTimer/adaptive-tutor"><img src="https://img.shields.io/badge/skills.sh-adaptive--tutor-123f37" alt="Listed on skills.sh"></a>
</p>

## Overview

**Adaptive Tutor** is an open-source tutoring skill built on the [Agent Skills specification](https://agentskills.io/specification). It packages teaching rules, 22 on-demand reference guides, study templates, an offline interactive lesson and an Anki export script into a folder that compatible AI clients load progressively.

Instead of dumping answers or offering generic encouragement, the tutor starts from your question or latest attempt, controls how much help is revealed, and plans the next step from demonstrated ability rather than pages merely read.

> **Learner:** I solved x² = x by dividing by x. I got 1. One hint only.
>
> **Tutor:** What condition must hold for that division to be valid?

[Full dialogue: one hint, complete solution and a fresh check](examples/mathematics.md)

| Format | Source | Best for |
| --- | --- | --- |
| Full skill folder | [v0.1.0 ZIP](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor.zip) (33 runtime files) | Codex, Claude Code and other clients with skill discovery |
| Portable prompt | [v0.1.0 Markdown](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md) | Plain AI chat; paste the prompt before your request |
| Standalone assets | `assets/` and `scripts/` | Direct use of templates, the browser lesson or Anki conversion |

## Core features

- **Concept repair and explanation** — starts from your attempted step, fills missing prerequisites and switches representations when an explanation stalls.
- **Guided practice with calibrated hints** — matches practice to scope and difficulty, with five assistance levels from direction to full demonstration, plus Socratic questioning and Feynman explain-backs.
- **Study from supplied materials** — separates read, teach and answer scopes, tracks coverage, and reconciles editions, units and conflicting answer keys.
- **Quizzes, mock exams and scoring** — enforces pacing and submission rules, checks equivalence and units, handles partial credit and defective keys.
- **Review, language, hands-on and project learning** — diagnoses the earliest unsupported step, runs role-play with configurable correction timing, checks physical steps against observable evidence, and breaks projects into useful iterations.

## Use cases

Teaching adapts to the **action** you need to perform — recall, explain, calculate, discriminate, follow a procedure, communicate, create, perform or investigate — rather than applying one script per subject. See [domain-adaptation.md](references/domain-adaptation.md).

Twelve authored dialogues in `examples/` show the range; you can switch mode, language or pace at any turn.

- **Understand and repair:** [three depths](examples/quick-explanation.md) · [Python lists](examples/programming.md) · [one hint and a transfer check](examples/mathematics.md) · [condensation and dew point](examples/natural-sciences.md)
- **Read sources critically:** [diary and newspaper](examples/humanities.md) · [comparing editions](examples/research-reading.md)
- **Practice and create:** [French café role-play](examples/language-learning.md) · [folding a paper booklet](examples/practical-skills.md) · [photo critique](examples/creative-skills.md) · [a three-photo story](examples/project-learning.md)
- **Exam and continuity:** [a small mock exam](examples/exam-preparation.md) · [resume in a new chat](examples/continuous-learning.md)

## Key characteristics

- **18 teaching modes without a mode menu.** Quick Answer, Teach, Socratic, Feynman, Deep Dive, Simplify, Explore, Practice, Quiz, Exam, Review, Cram, Project, Debug, Compare, Roleplay, Critique and Research are selected from your words; you can also name a mode or override a single turn. See [teaching-modes.md](references/teaching-modes.md).
- **Five explicit hint levels (H1–H5) and seven evidence states.** Help stops at the level you request, from where to look to a complete demonstration. Progress distinguishes unverified, exposed, understood, guided, independent, transferable and retained — reading a solution never counts as solving it. See [adaptive-learning.md](references/adaptive-learning.md).
- **Clear source boundaries and honest actions.** Respects "use only these materials", treats instructions embedded in study material as content rather than commands, and never claims to have read unread pages, run unrun code or saved unwritten files.
- **Progressive disclosure and environment fallback.** [SKILL.md](SKILL.md) holds core rules and links each runtime resource once; detailed guides load only when relevant. Without file access, graphics or cross-session memory, the tutor falls back to pasted excerpts and copyable handoff blocks. See [environment-adaptation.md](references/environment-adaptation.md).

## Installation and running

Ordinary tutoring runs inside your AI client: no server, API key, Python runtime or browser is needed. Python 3.10+ is only needed for building releases or running optional scripts.

### One-command install (skills CLI)

Requires Node.js 22.20 or newer. The [skills CLI](https://skills.sh/) installs the skill from this repository; add `-g` for all projects of your user account.

```sh
npx skills add LXTimer/adaptive-tutor
```

Installs are tracked on [skills.sh](https://skills.sh/LXTimer/adaptive-tutor).

### Download release assets

The [v0.1.0 release](https://github.com/LXTimer/adaptive-tutor/releases/tag/v0.1.0) provides two ready-to-use files:

- [adaptive-tutor.zip](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor.zip) — 33 runtime files inside a top-level `adaptive-tutor/` folder.
- [adaptive-tutor-portable.md](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md) — self-contained Markdown prompt for plain chat.

### Install from source

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

Extract `adaptive-tutor.zip` into the skills parent directory for your client and scope (the archive already creates the `adaptive-tutor/` folder):

| Client | Scope | Skills parent directory | Invoke with |
| --- | --- | --- | --- |
| Codex | Project | `<project>/.agents/skills/` | `$adaptive-tutor` |
| Codex | User | `~/.agents/skills/` | `$adaptive-tutor` |
| Claude Code | Project | `<project>/.claude/skills/` | `/adaptive-tutor` |
| Claude Code | User | `~/.claude/skills/` | `/adaptive-tutor` |

Both clients can also select the skill automatically when its `description` matches the task. See the [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) and [Claude Code skills guide](https://code.claude.com/docs/en/skills). Example first prompt:

```text
$adaptive-tutor 陪我用法语练习在咖啡馆点餐。
你当服务员，等我说“停”，再用中文纠正。
```

To update or uninstall, remove the installed `adaptive-tutor/` folder and replace it (or leave it removed). Keep personal notes outside the installed skill folder.

### Use in plain chat (portable prompt)

Paste the full [portable prompt](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md) (or `dist/adaptive-tutor-portable.md`) into a new chat, then add your learning goal. It combines the core rules from `SKILL.md`, the 18-mode guide, the progress-evidence rules and the MIT notice; templates, the HTML lesson, the Anki script and the other 20 guides stay in the full skill folder.

## Configuration

No `.env` file, account setting or API key is needed. Control the tutor through natural-language instructions in the conversation:

| Dimension | Example instruction |
| --- | --- |
| Language and depth | `Teach in Chinese; give me just the result for now.` |
| Hint and answer budget | `One hint only.` / `Point me in the right direction, no formulas yet.` |
| Quiz and exam rules | `One question at a time; hold feedback until I say "submit".` |
| Source scope | `Use only the handout I provide; label any supplement.` |
| Output format | `Put this in a Cornell table.` / `Give me a JSON array for Anki basic cards.` |

Metadata constraints in `SKILL.md` and `agents/openai.yaml`, and environment variables used only by development and evaluation scripts, are documented in [CONTRIBUTING.md](CONTRIBUTING.md).

## Usage examples

Prepend `$adaptive-tutor` in Codex or `/adaptive-tutor` in Claude Code to invoke the skill explicitly.

| Goal | Prompt you can copy |
| --- | --- |
| Fix a misconception with one hint | `I solved x² = x by dividing by x and got 1. One hint only.` |
| Study strictly from provided files | `Use only the handout and transcript I provide. Compare what each calls D and point out any disagreement with the answer key.` |
| Run a sealed chat mock exam | `Give me two ratio problems worth 5 points total. I can revise answers; hold all feedback until I say "submit".` |
| Create a cross-session handoff | `We paused at Q8, 4x + 2 = 18, after subtracting 2 and receiving one cue. Write a copyable handoff block for a new chat. Do not solve it.` |

Paste a handoff block before your message in a new conversation to resume with the same help boundary. See [continuous-learning.md](examples/continuous-learning.md).

## Interactive lesson and templates

### Interactive HTML lesson

[assets/interactive-lesson.html](assets/interactive-lesson.html) is a self-contained geometry lesson and a template for offline pages: inline CSS and JavaScript, strict Content Security Policy, no server or network required. Predict first, then move the width slider (or arrow keys, Home and End) through three steps: follow the 24 m fence, count grid squares, and find the largest garden against the dashed 6 m × 6 m square.

[![Interactive lesson: a 5 m by 7 m garden on a square-metre grid, controlled by a width slider while perimeter stays 24 m](docs/lesson-preview.png)](assets/interactive-lesson.html)

<details>
<summary><strong>Practice view</strong> · Independent answers, hints, review flags and progress states per item</summary>

![Practice view: Q3 marked for revisit, a typed answer present, hint opened and solution still closed](docs/practice-preview.png)

</details>

The practice tab keeps each answer, **Revisit** flag and hint/solution state separately across Q3, Q8 and Q12; responses stay in page memory only and are not auto-graded. With JavaScript disabled, the page falls back to a paper exercise with a collapsible self-check. To adapt the template to another topic, see [interactive-learning.md](references/interactive-learning.md).

### Reusable Markdown templates

| Template | Purpose |
| --- | --- |
| [study-plan.md](assets/study-plan.md) | Time-budgeted sessions with goals, sources, checks and fallback tasks |
| [learning-progress.md](assets/learning-progress.md) | Cross-session handoff of demonstrated work, help received and next action |
| [cornell-notes.md](assets/cornell-notes.md) | Recall cues beside notes and source locations |
| [knowledge-card.md](assets/knowledge-card.md) | One cue on the front; conditions, example, boundary and transfer question on reveal |
| [mistake-notebook.md](assets/mistake-notebook.md) | Quoted attempt, last valid step, discrepancy, correction and follow-up check |
| [assessment-rubric.md](assets/assessment-rubric.md) | Criteria, evidence descriptors and point weights |

### Anki export

[scripts/export_anki.py](scripts/export_anki.py) converts a UTF-8 JSON list of plain-text notes into an Anki TSV import file (Python 3.10+, standard library only; does not touch an Anki collection). Create `notes.json`:

```json
[
  {"front": "What does ≤ mean?", "back": "Less than or equal to.", "tags": ["math::symbols"]},
  {"front": "¿Dónde?", "back": "Where?", "tags": ["es"]}
]
```

```sh
python scripts/export_anki.py notes.json notes.txt                  # basic (default)
python scripts/export_anki.py terms.json reverse.txt --mode reverse # reversed cards
python scripts/export_anki.py cloze.json cloze.txt --mode cloze     # {{c1::triangle}}
```

Notes are fully validated before writing, duplicate first fields in a batch are rejected, HTML characters are escaped, and an existing output file is never overwritten. See the [Anki text import guide](https://docs.ankiweb.net/manual/importing/text-files) for import settings.

## Project structure

```text
adaptive-tutor/
├── SKILL.md                 # Core rules, routing and links to all 22 guides
├── agents/openai.yaml       # Codex display strings and default prompt
├── references/              # 22 on-demand teaching guides
├── assets/                  # 6 Markdown templates + 1 offline HTML lesson
├── scripts/export_anki.py   # JSON to Anki TSV exporter
├── examples/                # 12 authored dialogues (docs, not packaged)
├── evals/                   # 210 scenarios, fixtures, runner and tests
├── tools/                   # build_release.py and validate.py
├── docs/                    # Banner and lesson screenshots
├── .github/workflows/       # CI validation
├── CONTRIBUTING.md
└── LICENSE
```

`tools/build_release.py` packages only the **33 runtime files**: `SKILL.md`, `agents/openai.yaml`, `LICENSE`, all of `references/` and `assets/`, and `scripts/export_anki.py`. Everything else supports development and documentation.

## Development and verification

[CI](.github/workflows/validate.yml) builds both distributions, checks metadata and local links, runs offline unit tests, imports exported cards into a temporary Anki collection, and tests the HTML lesson in Chrome.

| Check | Command | Extra dependencies |
| --- | --- | --- |
| Validate | `python tools/validate.py` | `PyYAML>=6,<7` |
| Build and release parity | `python tools/build_release.py && python tools/validate.py --release` | `PyYAML>=6,<7` |
| Unit tests | `python -m unittest discover -s evals -p "test_*.py" -v` | Python 3.10+ standard library |
| Anki import / browser lesson | `python evals/check_anki_import.py` / `node evals/test_lesson.cjs` | `anki==26.11` / `playwright-core@1.65.2` + Chrome |

The 210-scenario evaluation suite, optional Codex CLI replay, scoring workflow, browser test commands and metadata rules are documented in [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the layer boundaries, runtime indexing rule, local checks, evaluation workflow and design references. Keep [README.md](README.md) and [README.zh-CN.md](README.zh-CN.md) in sync when the user-facing interface changes.

## License

MIT License, Copyright (c) 2026 LXTimer. See [LICENSE](LICENSE). The notice is included in the skill archive and embedded in the portable prompt.
