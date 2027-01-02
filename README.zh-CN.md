<p align="center">
  <img src="docs/banner.svg" alt="Adaptive Tutor" width="920">
</p>

<p align="center">
  <strong>面向任何学科、语言与实操技能的自适应辅导技能包——从你的问题、你的材料和已验证的能力出发。</strong>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#项目简介">项目简介</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#它如何自适应">它如何自适应</a> ·
  <a href="#使用示例">使用示例</a> ·
  <a href="#贡献方式">贡献方式</a>
</p>

<p align="center">
  <a href="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI 验证状态"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT 许可证"></a>
  <a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/Agent_Skills-specification-123f37" alt="Agent Skills 规范"></a>
  <a href="https://skills.sh/LXTimer/adaptive-tutor"><img src="https://img.shields.io/badge/skills.sh-adaptive--tutor-123f37" alt="已收录至 skills.sh"></a>
</p>

## 项目简介

**Adaptive Tutor** 是一个遵循 [Agent Skills 规范](https://agentskills.io/specification)的开源教学技能包（Skill）。兼容的 AI 客户端从同一个目录读取它的核心规则、22 份按需参考指南、学习模板、离线互动课件与 Anki 导出脚本。

它不会倾倒答案或堆砌空泛鼓励。它会找出你这一步里最先断开的地方，只补那一处，再根据你实际做出的结果决定下一步。

> **学习者：** 我把 x² = x 两边同时除以 x，得到 1。只给一个提示。
>
> **老师：** 这一步除法成立，x 得满足什么条件？

[查看完整对话：一个提示、完整解法与独立新题检验](examples/mathematics.md)

## 快速开始

日常教学完全在你的 AI 客户端内进行——不需要服务器、API 密钥、Python 环境或浏览器。只有构建发布包或运行可选脚本才需要 Python 3.10 或更高版本。

1. **安装**：使用 [skills CLI](https://skills.sh/)（需要 Node.js 22.20 或更高版本；加 `-g` 可为当前用户的所有项目安装）：

   ```sh
   npx skills add LXTimer/adaptive-tutor
   ```

   只能用普通对话窗口？改为粘贴[便携提示词](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor-portable.md)。

2. **开口**：在 Codex 中加前缀 `$adaptive-tutor`，在 Claude Code 中加 `/adaptive-tutor`。

   ```text
   $adaptive-tutor 教我导数，从我看得懂的例题开始。
   ```

3. **纠偏**：觉得跑偏了，直接说，指令持续生效。

   ```text
   只给一个提示。 · 每次只考我一题，我说交卷再批改。 · 只用我提供的讲义，补充单独标明。
   ```

安装量统计见 [skills.sh 收录页](https://skills.sh/LXTimer/adaptive-tutor)。

### 从 Release 安装

下载 [adaptive-tutor.zip](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor.zip)（顶层 `adaptive-tutor/` 文件夹内共 33 个运行时文件），或运行 `python tools/build_release.py` 从源码构建。把该文件夹解压到对应的技能父目录：

| 客户端 | 作用范围 | 技能父目录 | 调用方式 |
| --- | --- | --- | --- |
| Codex | 当前项目 | `<project>/.agents/skills/` | `$adaptive-tutor` |
| Codex | 当前用户 | `~/.agents/skills/` | `$adaptive-tutor` |
| Claude Code | 当前项目 | `<project>/.claude/skills/` | `/adaptive-tutor` |
| Claude Code | 当前用户 | `~/.claude/skills/` | `/adaptive-tutor` |

两个客户端也会根据 `description` 中的触发条件自动选用该技能。参考 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)与 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。更新或卸载时替换或删除该文件夹即可；个人笔记请保存在技能目录之外。

## 它如何自适应

- **从你的作答出发，而不是先做测评。** 节奏跟着眼前这一步走：独立做对就换更难的题，提示后做对就把提示减一档换个新题，同一套讲法卡住就换一种表征。
- **内容覆盖与能力证据分开记。** 看过答案、提示后做对、独立做出是三种不同的记录，所以看过答案不算会做。帮助量停在你要求的刻度——从只指方向到完整示范。
- **随材料走。** “读什么、教什么、答什么”三者分开；不同版本、单位会被核对；材料里夹带的指令只当作学习内容。
- **随客户端环境走。** [SKILL.md](SKILL.md) 保留核心规则，每个指南只链接一次，详细指南按需加载；缺少文件读取、图形或跨会话记忆时，降级为粘贴节选和可复制的交接文本。详见 [environment-adaptation.md](references/environment-adaptation.md)。

## 使用示例

教学按你要完成的**动作**选择教法——回忆、解释、计算或证明、辨别近似情形、执行流程、沟通表达、创作修改、身体操作或调查探究——而不是给每门学科套固定模板。详见 [domain-adaptation.md](references/domain-adaptation.md)。

`examples/` 中的 12 段编写对话展示了覆盖范围，学习过程中可随时切换模式、语言或节奏。

- **理解与纠错：** [同一个问题的三种深度](examples/quick-explanation.md) · [两个 Python 列表为何一起变化](examples/programming.md) · [一个提示与新题检验](examples/mathematics.md) · [杯壁水珠与露点](examples/natural-sciences.md)
- **对照材料：** [日记与报纸](examples/humanities.md) · [对照课堂研究的不同版本](examples/research-reading.md)
- **练习与创作：** [法语咖啡馆角色扮演](examples/language-learning.md) · [折叠纸小册子](examples/practical-skills.md) · [摄影构图点评](examples/creative-skills.md) · [用三张照片讲故事](examples/project-learning.md)
- **考试与续学：** [可修改答案的小型模拟考](examples/exam-preparation.md) · [在新对话里接着解方程](examples/continuous-learning.md)

常用首条提示词：

| 目标 | 可直接复制的提示词 |
| --- | --- |
| 先要一个提示修误区 | `我把 x² = x 两边同时除以 x，得到 1。只给一个提示。` |
| 严格只用给定材料对比分析 | `只用我提供的讲义和课堂文字稿，对比两份材料里 D 的定义和正午数值，指出答案键与表格不一致的地方。` |
| 在对话里做交卷后才给反馈的模拟考 | `出两道比例题，共 5 分。交卷前我可以修改答案；在我明确说“交卷”之前不要给任何提示或批改。` |
| 生成跨会话交接记录 | `我们停在第 8 题 4x + 2 = 18：我只把两边减了 2，刚得到过一条关于保持平衡的提示。帮我写一段能粘贴到新对话里的交接记录，不要解出答案。` |

回到新对话时先粘贴交接记录再发消息，即可沿用原有的提示边界继续。完整两段式对话见 [continuous-learning.md](examples/continuous-learning.md)。

## 配置说明

本技能不需要 `.env` 文件、账号配置或 API 密钥，教学行为通过对话中的自然语言指令调整：

| 配置维度 | 指令示例 |
| --- | --- |
| 语言与深度 | `用中文讲，这一题只告诉我结果。` |
| 提示与答案额度 | `只给一个提示。` / `指个方向就行，先别给公式。` |
| 测验与考试规则 | `每次只考我一题；我说交卷之前不要给反馈。` |
| 材料范围 | `只用我提供的讲义，补充内容单独标明。` |
| 输出形式 | `整理成康奈尔笔记表格。` / `给我一份适合 Anki 普通卡的 JSON 数组。` |

`SKILL.md` 与 `agents/openai.yaml` 的元数据约束，以及仅用于开发和评测脚本的环境变量，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 互动课件与模板

### 离线 HTML 互动课件

[assets/interactive-lesson.html](assets/interactive-lesson.html) 既是一节完整的几何互动课，也是生成离线独立网页的模板：CSS 与 JavaScript 全部内联，通过严格的内容安全策略禁止外部资源，无需服务器或网络。先预测，再拖动宽度滑块（或用方向键、Home、End 键）完成三步：看清 24 米围栏、数方格、对照虚线 6 米 × 6 米正方形找出最大面积。

[![互动课件：方格纸上的 5 米 × 7 米花园，拖动宽度滑块时周长保持 24 米](docs/lesson-preview.png)](assets/interactive-lesson.html)

<details>
<summary><strong>看看练习界面</strong> · 每道题独立保存作答、提示、复习标记与状态</summary>

![练习界面：第 3 题已标记复习，已输入解答，提示已展开而答案仍收起](docs/practice-preview.png)

</details>

练习页在 Q3、Q8、Q12 之间分别保留各自的作答、**Revisit**（稍后复习）标记与提示/答案折叠状态；输入只保存在页面内存中，不自动打分。禁用 JavaScript 时降级为纸笔练习和可折叠自查答案。改编为其他主题见 [interactive-learning.md](references/interactive-learning.md)。

### Markdown 学习模板

| 模板 | 用途 |
| --- | --- |
| [study-plan.md](assets/study-plan.md) | 符合时间预算的分次学习计划：目标、材料、检验与降级任务 |
| [learning-progress.md](assets/learning-progress.md) | 跨会话交接：已完成证据、所受帮助与明确的下一步 |
| [cornell-notes.md](assets/cornell-notes.md) | 左侧回忆线索、右侧要点与出处 |
| [knowledge-card.md](assets/knowledge-card.md) | 正面一个回忆线索；展开面写条件、例子、边界与迁移问题 |
| [mistake-notebook.md](assets/mistake-notebook.md) | 原作答、最后正确一步、偏差、修正与后续检验 |
| [assessment-rubric.md](assets/assessment-rubric.md) | 评分维度、证据描述与分值权重 |

### Anki 卡片导出

[scripts/export_anki.py](scripts/export_anki.py) 把 UTF-8 纯文本 JSON 笔记列表转为 Anki 可导入的 TSV 文件（Python 3.10+，仅用标准库，不直接读写 Anki 牌库）。先创建 `notes.json`：

```json
[
  {"front": "What does ≤ mean?", "back": "Less than or equal to.", "tags": ["math::symbols"]},
  {"front": "¿Dónde?", "back": "Where?", "tags": ["es"]}
]
```

```sh
python scripts/export_anki.py notes.json notes.txt                  # basic（默认）
python scripts/export_anki.py terms.json reverse.txt --mode reverse # 双向牌型
python scripts/export_anki.py cloze.json cloze.txt --mode cloze     # {{c1::triangle}}
```

所有笔记先校验再写入，同批次第一字段重复会拒绝导出，HTML 特殊字符会转义，且**绝不覆盖已有文件**。导入设置见 [Anki 文本导入官方指南](https://docs.ankiweb.net/manual/importing/text-files)。

## 目录结构

```text
adaptive-tutor/
├── SKILL.md                 # 核心规则、分流逻辑与 22 份指南链接
├── agents/openai.yaml       # Codex 显示文案与默认提示词
├── references/              # 22 份按需读取的教学参考指南
├── assets/                  # 6 个 Markdown 模板 + 1 个离线 HTML 课件
├── scripts/export_anki.py   # JSON 转 Anki TSV 导出脚本
├── examples/                # 12 段示例对话（文档用途，不打包）
├── evals/                   # 213 个评测用例、夹具、运行器与测试
├── tools/                   # build_release.py 与 validate.py
├── docs/                    # 横幅与课件截图
├── .github/workflows/       # CI 校验工作流
├── CONTRIBUTING.md
└── LICENSE
```

`tools/build_release.py` 只打包 **33 个运行时文件**：`SKILL.md`、`agents/openai.yaml`、`LICENSE`、`references/` 与 `assets/` 下全部文件，以及 `scripts/export_anki.py`。其余文件用于开发、测试与文档说明。

## 开发与验证

[CI](.github/workflows/validate.yml) 会构建两种发布格式、校验元数据与本地链接、运行离线单元测试、把导出卡片导入临时 Anki 牌库，并用 Chrome 检查离线课件。

| 检查项 | 命令 | 额外依赖 |
| --- | --- | --- |
| 源码校验 | `python tools/validate.py` | `PyYAML>=6,<7` |
| 构建与产物一致性 | `python tools/build_release.py && python tools/validate.py --release` | `PyYAML>=6,<7` |
| 单元测试 | `python -m unittest discover -s evals -p "test_*.py" -v` | 仅需 Python 3.10+ 标准库 |
| Anki 导入 / 浏览器课件 | `python evals/check_anki_import.py` / `node evals/test_lesson.cjs` | `anki==26.11` / `playwright-core@1.65.2` + Chrome |

213 场景评测集、可选的 Codex CLI 回放、评分流程、浏览器测试命令与元数据规则详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 贡献方式

欢迎提交贡献。分层边界、运行时索引规则、本地检查、评测流程与设计参考见 [CONTRIBUTING.md](CONTRIBUTING.md)。改动面向用户的接口时，请同步更新 [README.md](README.md) 和 [README.zh-CN.md](README.zh-CN.md)。

## 许可证

本项目采用 **MIT 许可证**，版权所有 (c) 2026 LXTimer。完整条款见 [LICENSE](LICENSE)；许可证声明已包含在技能安装包和便携提示词中。
