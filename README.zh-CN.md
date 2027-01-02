<p align="center">
  <img src="docs/banner.svg" alt="Adaptive Tutor" width="920">
</p>

<p align="center">
  <strong>给 Codex、Claude Code 或普通聊天窗口用的家教。你卡在哪一步，它从哪一步接着讲。</strong>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/geo-lx/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/geo-lx/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI 验证状态"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT 许可证"></a>
  <a href="https://skills.sh/geo-lx/adaptive-tutor"><img src="https://img.shields.io/badge/skills.sh-adaptive--tutor-123f37" alt="已收录至 skills.sh"></a>
</p>

## 这是什么

平时问 AI 题，它常常直接交出一份完整解答，或者先来一句「好问题！完全正确！」。Adaptive Tutor 是一套写给 AI 的教学 Skill，装进客户端之后，AI 会按家教的方式来带你。

它会研究你的过程，找到不合理的地方，再针对那一点进行教学。哪一步错了就直接点出来，不会糊弄你。你让它停，它就停；让它只给一个提示，它也不会顺手把后面的解法讲完。想从头学一门知识时（比如发一句「教我导数」），它会讲完概念、推导和例题，把容易出错的情况和常见错法说清楚，最后留几道自测题，答案单独放在末尾。

它遵循 [Agent Skills 规范](https://agentskills.io/specification)。

## 安装和开口

最简单的方式是用 [skills CLI](https://skills.sh/) 安装（需要 Node.js 22.20+；加 `-g` 则对你所有项目生效）：

```sh
npx skills add geo-lx/adaptive-tutor
```

装好后在对话开头带上技能名：

- Codex：`$adaptive-tutor 教我导数，先讲一道例题`
- Claude Code：`/adaptive-tutor 教我导数，先讲一道例题`

觉得它讲偏了，直接用平时说话的口气纠正，它会照做：

```text
只给一个提示。
每次只考我一题，我说交卷再批改。
只用我给的讲义，补充的内容单独标出来。
```

普通聊天窗口（网页版 ChatGPT、Kimi 等）没法装技能文件夹时，把[便携提示词](https://github.com/geo-lx/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor-portable.md)整个复制粘贴到对话框开头也能用，只是不能读它自带的模板和脚本。

### 手动下载安装

不想用命令行的话，下载 [adaptive-tutor.zip](https://github.com/geo-lx/adaptive-tutor/releases/download/v0.1.1/adaptive-tutor.zip)，解压出一个 `adaptive-tutor` 文件夹，放进下面对应的位置：

| 客户端 | 只对当前项目生效 | 对所有项目生效 | 怎么叫它 |
| --- | --- | --- | --- |
| Codex | `<项目>/.agents/skills/` | `~/.agents/skills/` | `$adaptive-tutor` |
| Claude Code | `<项目>/.claude/skills/` | `~/.claude/skills/` | `/adaptive-tutor` |

放进去之后，匹配到相关请求时客户端也会自动用它（见 [Codex 文档](https://learn.chatgpt.com/docs/build-skills)与 [Claude Code 文档](https://code.claude.com/docs/en/skills)）。以后更新就换掉这个文件夹，卸载就直接删掉；你自己的笔记不要存进里面。想自己打包最新源码，可以运行 `python tools/build_release.py` 在 `dist/` 里生成。

## 特点

它看你实际做出来的东西决定下一步，不先给你做一套摸底卷，也不按固定的课表硬推。

- 你自己独立做对一道题，下一道会难一点，或者换个没见过的情境让你自己认出来。
- 靠提示才做对的话，它会换一道相近的新题，这次少给点帮助。刚看过答案不算你自己会了，这点它分得很清。
- 老卡在同一处，它会换讲法：画个图、举个反例，或者回头补前面漏掉的那块，不把原话再念一遍。

材料也由你说了算。你说「只用这份讲义」，它就不往讲义外乱扯；两份资料说法不一致时，它会把两边摆出来给你看；讲义里夹带的奇怪指令只当课文内容，不会照着执行。没验证过的东西它也不会当成「会了」：跳过的自测题、只看了一眼的解析，都不算独立做出来过。

换了新聊天窗口也不怕断档。让它生成一段交接记录，写清停在哪一题、给过哪些提示，粘到新对话开头就能接着来。

规则细节写在 [adaptive-learning.md](references/adaptive-learning.md) 和 [environment-adaptation.md](references/environment-adaptation.md) 里。

## 你可以直接这样说

`examples/` 里放着 12 段完整对话，看看它实际怎么说话：

- 讲解与纠错：[同一个问题讲三种深度](examples/quick-explanation.md)、[两个 Python 列表为何一起变](examples/programming.md)、[一个提示加一道新题](examples/mathematics.md)、[杯壁水珠与露点](examples/natural-sciences.md)
- 读材料与核对：[日记和报纸对读](examples/humanities.md)、[两份资料版本不一致](examples/research-reading.md)
- 动手与表达：[法语咖啡馆角色扮演](examples/language-learning.md)、[折纸小册子](examples/practical-skills.md)、[点评一张照片](examples/creative-skills.md)、[用三张照片讲故事](examples/project-learning.md)
- 考试与续学：[交卷才批改的小考](examples/exam-preparation.md)、[新窗口接着解方程](examples/continuous-learning.md)

## Anki 卡片导出

[scripts/export_anki.py](scripts/export_anki.py) 把一份 JSON 笔记列表转成 Anki 能导入的 TSV 文件（只用 Python 标准库，不会碰你本地的 Anki 牌库）。列表里每条笔记写正面、背面和可选标签，比如 `[{"front": "≤ 是什么意思？", "back": "小于或等于", "tags": ["math"]}]`。导出前会检查格式、转义特殊字符，并且绝不覆盖已经存在的输出文件。

```sh
python scripts/export_anki.py notes.json notes.txt
python scripts/export_anki.py terms.json reverse.txt --mode reverse  # 正反问双向卡
python scripts/export_anki.py cloze.json cloze.txt --mode cloze       # {{c1::...}} 填空卡
```

导入步骤看 [Anki 官方文本导入说明](https://docs.ankiweb.net/manual/importing/text-files)。

## 项目结构与构建产物

```text
adaptive-tutor/
├── SKILL.md                  # 核心规则入口 + Further guidance 资源路由表
├── agents/openai.yaml        # Codex 界面显示名称、简介与默认提示词
├── references/               # 按需加载的教学与领域参考指南（23 份 Markdown）
├── assets/                   # 6 个 Markdown 学习模板 + 1 个自包含离线 HTML 课件
├── scripts/export_anki.py    # JSON 转 Anki TSV 的导出脚本（仅用标准库）
├── examples/                 # 12 段完整示例对话（仅供阅读，不进入发布包）
├── evals/                    # 评测集、运行器与离线单元测试
├── tools/                    # build_release.py（打包）与 validate.py（校验）
└── docs/                     # 横幅与课件截图
```

**按需加载与运行时清单。** 采用渐进式披露（progressive disclosure）：客户端默认只把 `SKILL.md` 注入模型上下文，复杂场景才通过文末 `Further guidance` 的路由表去读对应的 `references/` 指南或模板，避免一次性把全部细则塞进对话。`tools/build_release.py` 直接解析 `SKILL.md` 中指向 `references/`、`assets/`、`scripts/` 的链接来生成运行时文件清单，并要求每个运行时资源在文中恰好被链接一次。加上 `SKILL.md`、`agents/openai.yaml` 和 `LICENSE`，当前清单共 34 个文件，全部放在 ZIP 顶层的 `adaptive-tutor/` 目录下；`examples/`、`evals/`、`docs/` 不会被打包。

**构建与产物一致性。** 便携提示词由同一脚本拼装：`SKILL.md` 在 `Further guidance` 之前的核心规则，内联 `teaching-modes.md` 与 `adaptive-learning.md` 两份高频指南（标题层级下调一级），末尾附 MIT 许可证，因此没有任何本地相对路径依赖。ZIP 内文件使用固定权限与零时间戳元数据写入，保证相同源码产出字节级一致的压缩包；`tools/validate.py --release` 会逐字节比对归档内文件与源码、核对便携提示词与重新生成的文本是否一致。

## 开发与测试

提交改动前跑这几条就够覆盖大部分问题：

```sh
python tools/validate.py --release
python -m unittest discover -s evals -p "test_*.py" -v
```

第一条会检查元数据、链接、评测集结构，并确认 `dist/` 里的 ZIP 和便携提示词跟源码一字不差（需要 `pip install "PyYAML>=6,<7"`，改源码后先跑 `python tools/build_release.py` 重建）。第二条跑离线单元测试，不需要额外依赖。

把卡片导进真实 Anki 后端、用 Chrome 跑网页课件测试，以及回放整套评测集的方法，都写在 [CONTRIBUTING.md](CONTRIBUTING.md) 里。[CI](.github/workflows/validate.yml) 每次推送会自动跑一遍。

## 贡献

欢迎提 Issue 和 PR。改代码或规则前先看一眼 [CONTRIBUTING.md](CONTRIBUTING.md) 里的目录分工和本地检查；如果改了用户能看到的功能或用法，记得把 [README.md](README.md) 和 [README.zh-CN.md](README.zh-CN.md) 一起改掉。

## 许可证

[MIT](LICENSE)，Copyright (c) 2026 geo-lx。
