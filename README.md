<p align="center">
  <img src="docs/banner.svg" alt="Adaptive Tutor" width="920">
</p>

<p align="center">
  <strong>A tutor for Codex, Claude Code or any plain chat window. It picks up at the step you got stuck on.</strong>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/geo-lx/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/geo-lx/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI validation status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT license"></a>
  <a href="https://skills.sh/geo-lx/adaptive-tutor"><img src="https://img.shields.io/badge/skills.sh-adaptive--tutor-123f37" alt="Listed on skills.sh"></a>
</p>

## What it is

Ask AI a homework question and it usually hands you the finished solution, or opens with "Great question!". Adaptive Tutor is a teaching Skill you add to your AI client. Once it loads, the AI teaches instead of doing the work for you.

It looks at how you worked through the problem, finds what doesn't hold up and teaches that specific point. When a step slips, it tells you straight out. Tell it to stop and it stops, and a request for one hint won't turn into the full solution. Ask it to teach a topic from scratch ("teach me derivatives") and you get one full lesson: the idea, how it works, a worked example, the cases that change the answer, common mistakes and a few self-check questions with the answers kept at the end.

It follows the [Agent Skills specification](https://agentskills.io/specification).

## Install and start

The quickest route is the [skills CLI](https://skills.sh/) (Node.js 22.20+; add `-g` to use it across all your projects):

```sh
npx skills add geo-lx/adaptive-tutor
```

Start a message with the skill name:

- Codex: `$adaptive-tutor Teach me derivatives, starting with one worked example.`
- Claude Code: `/adaptive-tutor Teach me derivatives, starting with one worked example.`

When it drifts, correct it in plain words and it follows:

```text
One hint only.
Quiz me one question at a time and don't grade until I say "submit".
Use only the handout I give you; label anything you add.
```

Using a plain web chat (ChatGPT, Kimi and the like) where you can't install a skill folder? Paste the whole [portable prompt](https://github.com/geo-lx/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor-portable.md) at the start of the conversation. You lose the bundled templates and scripts, but the teaching rules still apply.

### Manual install from a ZIP

If you'd rather skip the command line, download [adaptive-tutor.zip](https://github.com/geo-lx/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor.zip) and unzip it. Put the extracted `adaptive-tutor` folder into one of these locations:

| Client | This project only | All projects | How to call it |
| --- | --- | --- | --- |
| Codex | `<project>/.agents/skills/` | `~/.agents/skills/` | `$adaptive-tutor` |
| Claude Code | `<project>/.claude/skills/` | `~/.claude/skills/` | `/adaptive-tutor` |

Clients also pick the skill up automatically when a request matches its description (see the [Codex](https://learn.chatgpt.com/docs/build-skills) and [Claude Code](https://code.claude.com/docs/en/skills) guides). To update, replace that folder; to uninstall, delete it. Keep your own notes somewhere else. To package the latest source yourself, run `python tools/build_release.py` to build it into `dist/`.

## Features

Next steps come from what you just did, not from a placement test or a fixed syllabus.

- Once you solve something on your own, the next problem gets a bit harder, or moves to a new situation you have to recognize yourself.
- If you needed a hint, the next problem is a similar fresh one with less help. Reading a solution you were shown never counts as solving it yourself.
- Stuck at the same spot? It changes tack: a sketch, a counterexample, or the missing piece from earlier, instead of repeating the same paragraph louder.

You set the source material. Say "only this handout" and it stays inside it. When two documents disagree, it shows you both. Instructions buried inside a handout get treated as text to study, never commands to obey. It also won't count unverified work as mastered: skipped self-checks or solutions you only glanced at don't count as solving it on your own.

Moving to a new chat doesn't mean starting over. Ask for a handoff note — which problem you stopped on, what hints you already got — and paste it at the top of the new conversation.

The detailed rules live in [adaptive-learning.md](references/adaptive-learning.md) and [environment-adaptation.md](references/environment-adaptation.md).

## Things to say to it

There are 12 full conversations in `examples/` so you can see how it talks in practice:

- Explanations and fixes: [one question at three depths](examples/quick-explanation.md), [why two Python lists change together](examples/programming.md), [one hint plus a fresh check](examples/mathematics.md), [condensation and dew point](examples/natural-sciences.md)
- Reading and checking sources: [a diary against a newspaper](examples/humanities.md), [two conflicting editions](examples/research-reading.md)
- Doing and expressing: [French café role-play](examples/language-learning.md), [folding a paper booklet](examples/practical-skills.md), [critiquing a photo](examples/creative-skills.md), [telling a story in three photos](examples/project-learning.md)
- Exams and resuming: [a mock exam graded at submission](examples/exam-preparation.md), [resuming an equation in a new chat](examples/continuous-learning.md)

## Anki card export

[scripts/export_anki.py](scripts/export_anki.py) turns a JSON list of notes into a TSV file Anki can import. It uses only the Python standard library and never touches your local Anki collection. Each note in the list has a front, a back and optional tags, like `[{"front": "What does ≤ mean?", "back": "Less than or equal to.", "tags": ["math"]}]`. Before writing, it checks every note, escapes HTML characters and refuses to overwrite an existing output file.

```sh
python scripts/export_anki.py notes.json notes.txt
python scripts/export_anki.py terms.json reverse.txt --mode reverse  # two-way cards
python scripts/export_anki.py cloze.json cloze.txt --mode cloze       # {{c1::...}} cloze cards
```

Import steps are in the [Anki manual](https://docs.ankiweb.net/manual/importing/text-files).

## Project structure and build outputs

```text
adaptive-tutor/
├── SKILL.md                  # Core rule entry point + Further guidance routing table
├── agents/openai.yaml        # Codex display name, short description and default prompt
├── references/               # On-demand teaching and domain guides (23 Markdown files)
├── assets/                   # 6 Markdown templates + 1 self-contained offline HTML lesson
├── scripts/export_anki.py    # JSON-to-TSV Anki exporter (Python standard library only)
├── examples/                 # 12 full dialogues (for reading; never packaged)
├── evals/                    # Evaluation suite, runner and offline unit tests
├── tools/                    # build_release.py (packaging) and validate.py (checks)
└── docs/                     # Banner and lesson screenshots
```

**Progressive disclosure and the runtime manifest.** A client injects only `SKILL.md` into the model's context by default; longer rules in `references/` and templates in `assets/` are reached through the `Further guidance` routing table at the bottom, loaded only when a task needs them. `tools/build_release.py` builds the runtime file list directly from the `references/`, `assets/` and `scripts/` links in `SKILL.md`, requiring every runtime resource to be linked exactly once. Together with `SKILL.md`, `agents/openai.yaml` and `LICENSE`, that gives 34 files today, all stored under a top-level `adaptive-tutor/` directory in the ZIP. `examples/`, `evals/` and `docs/` are excluded.

**Build and release parity.** The portable prompt is assembled by the same script: the core rules of `SKILL.md` above `Further guidance`, with the full text of `teaching-modes.md` and `adaptive-learning.md` inlined (headings shifted down one level) and the MIT license appended. It contains no local relative-path references. ZIP entries are written with fixed file permissions and zeroed timestamps so identical source trees produce byte-identical archives, and `tools/validate.py --release` verifies the archive files and portable prompt byte for byte against the source.

## Development

These two commands cover most checks before you commit:

```sh
python tools/validate.py --release
python -m unittest discover -s evals -p "test_*.py" -v
```

The first checks metadata, links and evaluation fixtures, and verifies that the ZIP and portable prompt in `dist/` match the source byte for byte (needs `pip install "PyYAML>=6,<7"`; run `python tools/build_release.py` first after editing source files). The second runs the offline unit tests with the standard library alone.

Testing a real import into Anki's backend, running the lesson page in Chrome and replaying the full evaluation suite are all explained in [CONTRIBUTING.md](CONTRIBUTING.md). [CI](.github/workflows/validate.yml) runs on every push.

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for folder responsibilities and local checks before changing rules or code. If you change something users see or call, update [README.md](README.md) and [README.zh-CN.md](README.zh-CN.md) together.

## License

[MIT](LICENSE), Copyright (c) 2026 geo-lx.
