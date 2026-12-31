# Adaptive Tutor

[English](README.md) · 简体中文

一个面向各学科和实践技能的 AI 学习助手。你可以问证明里卡住的一步，也可以用手机做一个摄影项目。告诉它你想学会什么、手边有什么、希望得到多少帮助。它会跟随你指定的语言，结合你的材料教学，也能根据你带来的进度记录继续上次的练习。

> **你**　我把 x² = x 两边同时除以 x，得到 1。只给一个提示。
>
> **助手**　这一步除法成立，x 得满足什么条件？

想看完整解法时再问。[后续对话](examples/mathematics.md)展示了怎样补全推理，再换一道题检验能否独立运用。

## 从一句话开始

安装后直接说出需求，学到一半也可以改变方式。

- “用法语陪我练习在咖啡馆点餐。你当服务员，等我说停，再用中文纠正。”
- “只用这一章的材料，分三步画出原理。等我复述后，帮我对照原文检查。”
- “我有 20 分钟。给我一份满分 5 分的模拟卷，交卷前允许改答案，先别批改。”
- “我读完了第二章，第四题看提示后做对，第五题跳过了。给我一段能贴进新对话的续学记录。”

如果你只有普通文字对话，可以复制下面这段简短提示词，把最后一句换成自己的目标。

```text
请用我的语言教学，从我问的问题开始。需要时举一个具体例子。
按我要求的程度给提示或答案。逐题测验时，每次只出一题，等我作答。
分清我看过的内容、借助提示做出的题和独立完成的任务。
只使用你能看到的材料。除非我要求保存，否则把进度留在对话里。
我想学会判断，为什么对同一件事的两种不同描述可能都成立。
```

## 安装与构建

在项目中使用时，把**完整 Skill 发布包**解压到下表的父目录。安装后的路径应以 `adaptive-tutor/SKILL.md` 结尾。如果下载的是仓库源码，在父目录中创建 `adaptive-tutor` 文件夹，把 `SKILL.md`、`LICENSE` 以及 `agents`、`references`、`assets`、`scripts` 五个目录一起复制进去。

| 客户端 | 项目内父目录 | 显式调用 | 本次实测范围 |
| --- | --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `$adaptive-tutor` | CLI 0.171.0 项目识别与代表性对话抽测 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `/adaptive-tutor` | 2.1.179 的技能列表和斜杠命令均可识别。客户端未登录，未测试模型对话 |
| 其他 [Agent Skills](https://agentskills.io/specification) 客户端 | 按客户端说明安装 | 由客户端决定 | 尚未实测 |

在项目里打开新会话，输入调用名称并附上问题即可试用。更新时用新版本替换已安装的文件夹。卸载时移除这个文件夹。个人笔记请另存到其他位置。

如需从源码构建，用 Python 3.10 或更高版本运行以下命令。构建只使用标准库。

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

- `dist/adaptive-tutor.zip` 是完整安装包，包含运行所需文件与许可证。
- `dist/adaptive-tutor-portable.md` 是便携版。把全文粘贴到普通 AI 对话中，再写下学习请求。它包含核心教学规则、教学模式和学习表现判断方法。模板、脚本及其他详细指南保留在完整版中。

日常文字教学无需 Python、浏览器或本地服务器。能否读文件、联网、执行代码、听音频或提供交互控件，取决于客户端。工具不可用时，可以粘贴文字或改用分步讲解。

## 同一圈围栏，能围出多大的花园？

用同样长的 24 米围栏围成长方形，面积会变吗？下载[离线互动课](assets/interactive-lesson.html)，用浏览器在本地打开。先猜一猜，宽度从 5 米变成 6 米时，面积会怎样变化？再拖动滑块或使用方向键，对照方格和算式。关闭 JavaScript 时，页面会显示纸笔练习，做完后可以展开答案自查。

[![花园宽 5 米、长 7 米，绿色方格共占 35 平方米。](docs/lesson-preview.png)](assets/interactive-lesson.html)

切换到 **Practice** 可以逐题作答、标记复习、展开提示。页面打开期间，每道题的状态独立保留。答案写在 HTML 源码中，适合自测。正式模拟考试可以要求单独生成一份只含题目的试卷。

## 它会怎样调整教法

助手根据你的目标选择 [18 种教学模式](references/teaching-modes.md)，需要时再查阅 [22 份专题指南](SKILL.md#further-guidance)。可以直接要结果，也可以要求逐步引导、点评作品或设计一门完整课程。

| 你想做什么 | 示例对话 |
| --- | --- |
| 快速答疑或深入理解 | [print 返回什么](examples/quick-explanation.md) · [两个 Python 列表为何一起变化](examples/programming.md) |
| 复述并检查自己的理解 | [画出杯壁水珠的来源](examples/natural-sciences.md) · [找回遗漏的解](examples/mathematics.md) |
| 对照不同说法 | [日记与报纸](examples/humanities.md) · [讲义和课堂数据为何不同](examples/research-reading.md) |
| 练习实际操作 | [法语点餐](examples/language-learning.md) · [折叠小册子](examples/practical-skills.md) |
| 动手创作与修改 | [摄影构图点评](examples/creative-skills.md) · [用三张照片讲故事](examples/project-learning.md) |
| 测验和续学 | [交卷前修改答案](examples/exam-preparation.md) · [换个对话继续第八题](examples/continuous-learning.md) |

以上是为说明用法编写的示例。遇到陌生领域，助手会先看[你需要完成什么任务](references/domain-adaptation.md)。能解释原理、看提示后做对、独立应用，分别代表不同的学习表现。助手据此调整[下一次练习](references/adaptive-learning.md)和[后续复习](references/review-and-retention.md)。

## 带走学习成果

可以要求生成[学习计划](assets/study-plan.md)、[康奈尔笔记](assets/cornell-notes.md)、[知识卡](assets/knowledge-card.md)、[错题本](assets/mistake-notebook.md)或[评分表](assets/assessment-rubric.md)。可选的 [Anki 导出工具](references/learning-outputs.md#optional-anki-export)能把纯文本 JSON 笔记转成 UTF-8 导入文件，支持普通、双向和填空卡。

换会话时，复制一份[续学记录](assets/learning-progress.md)，写清未完成的题目、已经得到的帮助和下一步。默认把进度留在对话里。对话平台有自己的历史记录策略，请把私人笔记保存在安装目录之外，分享材料前检查敏感信息。只凭文字转录无法判断发音和实际动作。

## 评测与贡献

[评测标准](evals/quality-rubric.md)把 30 条触发测试与 180 个教学场景分开。自动化检查覆盖文件结构、对话重放、实际导入和浏览器交互。只对代表性用例进行了真实模型抽测，表现会受模型、客户端和任务影响。

[贡献指南](CONTRIBUTING.md)包含检查命令、对照方法，以及包含两个 Vibe Learning 项目的[设计参考](CONTRIBUTING.md#design-references)。[学习策略指南](references/learning-science.md)列出了相关教学研究来源。

[MIT 许可证](LICENSE) · © 2026 LXTimer
