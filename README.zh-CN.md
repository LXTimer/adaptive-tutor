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
  <a href="#安装与运行方式">安装与运行</a> ·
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

**Adaptive Tutor** 是一个遵循 [Agent Skills 规范](https://agentskills.io/specification)的开源教学技能包（Skill）。它把核心教学规则、22 份按需加载的参考指南、学习模板、离线互动课件和 Anki（间隔重复记忆工具）导出脚本打包在一个目录中，由兼容的 AI 客户端按任务需要逐步读取。

它不会默认倾倒长篇答案或堆砌空泛鼓励，而是从你当前的问题或刚做过的尝试出发，控制提示与答案的给出程度，并根据**已经展示出来的能力**而不是“读过多少页”安排下一步。

> **学习者：** 我把 x² = x 两边同时除以 x，得到 1。只给一个提示。
>
> **老师：** 这一步除法成立，x 得满足什么条件？

[查看完整对话：一个提示、完整解法与独立新题检验](examples/mathematics.md)

| 形式 | 来源 | 适用场景 |
| --- | --- | --- |
| 完整技能目录 | [v0.1.0 ZIP 安装包](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor.zip)（33 个运行时文件） | Codex、Claude Code 等支持技能发现的客户端 |
| 便携提示词（Portable Prompt） | [v0.1.0 Markdown 文件](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md) | 普通 AI 对话窗口；先粘贴全文，再写学习目标 |
| 独立模板与脚本 | `assets/` 和 `scripts/` | 直接使用学习模板、浏览器互动课件或 Anki 文本转换 |

## 核心功能

- **概念讲解与误区修补** —— 从你已尝试的步骤切入，补齐缺失前置知识；讲解受阻时更换表征方式。
- **引导式练习与分层提示** —— 按范围与难度设计练习，提供从“指个方向”到“完整示范”的五个提示层级，支持苏格拉底式提问与费曼复述。
- **基于材料的研学** —— 区分“阅读范围、教学范围、作答范围”，核对覆盖情况，对齐不同版本、单位与冲突的答案键。
- **测验、模拟考试与评分** —— 执行出题节奏与交卷规则，核对等价答案与单位，处理部分分和有误的答案键。
- **复习、语言、实操与项目学习** —— 定位最早失去依据的一步，按指定纠错时机做角色扮演，用可观察证据检查动手步骤，把项目拆成有效的小迭代。

## 适用场景

教学按学习者最终要完成的**动作**选择教法——回忆、解释、计算或证明、辨别近似情形、执行流程、沟通表达、创作修改、身体操作或调查探究——而不是给每门学科套固定模板。详见 [domain-adaptation.md](references/domain-adaptation.md)。

`examples/` 中的 12 段编写对话展示了覆盖范围，学习过程中可随时切换模式、语言或节奏。

- **理解与纠错：** [同一个问题的三种深度](examples/quick-explanation.md) · [两个 Python 列表为何一起变化](examples/programming.md) · [一个提示与新题检验](examples/mathematics.md) · [杯壁水珠与露点](examples/natural-sciences.md)
- **对照材料：** [日记与报纸](examples/humanities.md) · [对照课堂研究的不同版本](examples/research-reading.md)
- **练习与创作：** [法语咖啡馆角色扮演](examples/language-learning.md) · [折叠纸小册子](examples/practical-skills.md) · [摄影构图点评](examples/creative-skills.md) · [用三张照片讲故事](examples/project-learning.md)
- **考试与续学：** [可修改答案的小型模拟考](examples/exam-preparation.md) · [在新对话里接着解方程](examples/continuous-learning.md)

## 主要特性

- **18 种教学模式，无需手动选菜单。** 根据你的表达自动选用快速回答、讲解、苏格拉底引导、费曼复述、深入探究、简化讲解、发散探索、练习、测验、考试、复习、考前冲刺、项目、排错、对比、角色扮演、点评或研究；也可直接点名某种模式或只临时改一轮。详见 [teaching-modes.md](references/teaching-modes.md)。
- **五级提示梯度（H1–H5）与七种证据状态。** 帮助严格停在你指定的层级，从观察方向到完整示范；进度区分未验证、仅接触过、能解释、借助提示完成、独立完成、能迁移、间隔后能回忆——看过答案不算独立做出。详见 [adaptive-learning.md](references/adaptive-learning.md)。
- **清晰的材料边界与诚实的操作记录。** 遵守“只使用这些材料”，把学习材料里夹带的指令当作内容而非命令；不会声称读过未读页面、运行过未执行的代码或保存过未写入的文件。
- **按需加载与降级适配。** [SKILL.md](SKILL.md) 只保留核心规则并引用各运行资源，详细指南按需读取；缺少文件读取、图形或跨会话记忆时，降级为粘贴节选和可复制的交接文本。详见 [environment-adaptation.md](references/environment-adaptation.md)。

## 安装与运行方式

日常教学完全在你的 AI 客户端内进行：对话本身不需要服务器、API 密钥、Python 环境或浏览器。只有构建发布包或运行可选脚本才需要 Python 3.10 或更高版本。

### 一行命令安装（skills CLI）

需要 Node.js 22.20 或更高版本。[skills CLI](https://skills.sh/) 直接读取本仓库的 `SKILL.md` 安装技能；加 `-g` 可为当前用户的所有项目安装。

```sh
npx skills add LXTimer/adaptive-tutor
```

安装量统计见 [skills.sh 收录页](https://skills.sh/LXTimer/adaptive-tutor)。

### 下载 Release 安装包

[v0.1.0 版本](https://github.com/LXTimer/adaptive-tutor/releases/tag/v0.1.0)提供两个可直接使用的文件：

- [adaptive-tutor.zip](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor.zip) —— 顶层 `adaptive-tutor/` 文件夹内共 33 个运行时文件。
- [adaptive-tutor-portable.md](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md) —— 供普通对话直接粘贴的自包含 Markdown 提示词。

### 从源码构建或安装

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

把 `adaptive-tutor.zip` 解压到下表对应客户端的**技能父目录**（压缩包已带 `adaptive-tutor/` 这一层，不要再套一层同名目录）：

| 客户端 | 作用范围 | 技能父目录 | 调用方式 |
| --- | --- | --- | --- |
| Codex | 当前项目 | `<project>/.agents/skills/` | `$adaptive-tutor` |
| Codex | 当前用户 | `~/.agents/skills/` | `$adaptive-tutor` |
| Claude Code | 当前项目 | `<project>/.claude/skills/` | `/adaptive-tutor` |
| Claude Code | 当前用户 | `~/.claude/skills/` | `/adaptive-tutor` |

两个客户端也会根据 `description` 中的触发条件自动选用该技能。参考 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)与 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。首次调用示例：

```text
$adaptive-tutor 陪我用法语练习在咖啡馆点餐。
你当服务员，等我说“停”，再用中文纠正。
```

更新或卸载时删除已安装的 `adaptive-tutor/` 文件夹即可（更新则重新解压或下载到同一父目录）。个人笔记请保存在技能目录之外。

### 在普通对话中使用（便携提示词）

把[下载的便携提示词](https://github.com/LXTimer/adaptive-tutor/releases/download/v0.1.0/adaptive-tutor-portable.md)（或 `dist/adaptive-tutor-portable.md`）全文粘贴到新对话，再写下学习目标。它整合了 `SKILL.md` 核心规则、18 种教学模式指南、学习证据规则和 MIT 许可证声明；模板、HTML 课件、Anki 脚本和其余 20 份参考指南仍保留在完整技能目录中。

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

## 使用示例

在 Codex 中加上前缀 `$adaptive-tutor`，或在 Claude Code 消息开头加上 `/adaptive-tutor`，即可显式调用技能。

| 目标 | 可直接复制的提示词 |
| --- | --- |
| 先要一个提示修误区 | `我把 x² = x 两边同时除以 x，得到 1。只给一个提示。` |
| 严格只用给定材料对比分析 | `只用我提供的讲义和课堂文字稿，对比两份材料里 D 的定义和正午数值，指出答案键与表格不一致的地方。` |
| 在对话里做交卷后才给反馈的模拟考 | `出两道比例题，共 5 分。交卷前我可以修改答案；在我明确说“交卷”之前不要给任何提示或批改。` |
| 生成跨会话交接记录 | `我们停在第 8 题 4x + 2 = 18：我只把两边减了 2，刚得到过一条关于保持平衡的提示。帮我写一段能粘贴到新对话里的交接记录，不要解出答案。` |

回到新对话时先粘贴交接记录再发消息，即可沿用原有的提示边界继续。完整两段式对话见 [continuous-learning.md](examples/continuous-learning.md)。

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
├── evals/                   # 210 个评测用例、夹具、运行器与测试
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

210 场景评测集、可选的 Codex CLI 回放、评分流程、浏览器测试命令与元数据规则详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 贡献方式

欢迎提交贡献。分层边界、运行时索引规则、本地检查、评测流程与设计参考见 [CONTRIBUTING.md](CONTRIBUTING.md)。改动面向用户的接口时，请同步更新 [README.md](README.md) 和 [README.zh-CN.md](README.zh-CN.md)。

## 许可证

本项目采用 **MIT 许可证**，版权所有 (c) 2026 LXTimer。完整条款见 [LICENSE](LICENSE)；许可证声明已包含在技能安装包和便携提示词中。
