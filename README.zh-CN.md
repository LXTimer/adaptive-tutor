# ![Adaptive Tutor](docs/banner.svg)

<p align="center">
  <strong>用你熟悉的语言学任何学科。从一个问题、一件作品或一次练习开始。</strong>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#互动课程">互动课</a> ·
  <a href="#示例对话">示例</a>
</p>

<p align="center">
  <a href="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml"><img src="https://github.com/LXTimer/adaptive-tutor/actions/workflows/validate.yml/badge.svg?branch=main" alt="main 分支验证状态"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-24634f" alt="MIT 许可证"></a>
</p>

**[v1.0.0 发布说明](https://github.com/LXTimer/adaptive-tutor/releases/tag/v1.0.0)** · [完整 Skill 安装包（ZIP）](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor.zip) · [便携版 Prompt（Markdown）](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor-portable.md)

> **你**　我把 x² = x 两边同时除以 x，得到 1。只给一个提示。
>
> **助手**　这一步除法成立，x 得满足什么条件？

等你想看完整解法时，可以接着问，再换一道题试试能否独立解决。[看看后续对话 →](examples/mathematics.md)

## 快速开始

**使用 Codex 或 Claude Code？** 下载[完整安装包](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor.zip)，解压到下方对应的项目目录。压缩包已包含 `adaptive-tutor` 文件夹，无需改名或构建。

- [Codex](https://learn.chatgpt.com/docs/build-skills) 用 `.agents/skills/`，输入 `$adaptive-tutor` 调用。
- [Claude Code](https://code.claude.com/docs/en/skills) 用 `.claude/skills/`，输入 `/adaptive-tutor` 调用。

在项目里打开新会话。在 Codex 中可以直接试试下面这段，使用 Claude Code 时把开头的 `$` 换成 `/`。

```text
$adaptive-tutor 陪我用法语练习在咖啡馆点餐。
你当服务员，等我说停，再用中文纠正。
```

<details>
<summary><strong>只有普通 AI 对话？</strong> 复制这段提示词，换掉最后一句即可</summary>

```text
请用我的语言教学，从我问的问题开始。需要时举一个具体例子。
按我要求的程度给提示或答案。逐题测验时，每次只出一题，等我作答。
分清我看过的内容、借助提示做出的题和独立完成的任务。
只使用你能看到的材料。除非我要求保存，否则把进度留在对话里。
我想学会判断，为什么对同一件事的两种不同描述可能都成立。
```

也可以[下载便携版 Prompt](https://github.com/LXTimer/adaptive-tutor/releases/download/v1.0.0/adaptive-tutor-portable.md)，将 Markdown 全文粘贴到新对话中，再写下你的学习目标。

</details>

<details>
<summary>检查安装路径、更新和卸载</summary>

Codex 的入口是 `.agents/skills/adaptive-tutor/SKILL.md`，Claude Code 的入口是 `.claude/skills/adaptive-tutor/SKILL.md`。确认技能名称与 `SKILL.md` 之间没有多套一层目录。

私人笔记请另存到其他位置。更新时用新版本替换已安装的文件夹。卸载时移除这个文件夹，再打开新会话。

</details>

## 互动课程

**同样长的围栏，能围出更大的花园吗？** 图中用 24 米围栏围出了一个宽 5 米、长 7 米的花园。把宽度改为 6 米，面积会怎样变化？先猜一猜，再拖动滑块或用方向键验证。

[![宽 5 米、长 7 米的花园占 35 个方格。移动滑块时，宽度变化，周长保持不变。](docs/lesson-preview.png)](assets/interactive-lesson.html)

在 GitHub 上打开[课程文件](assets/interactive-lesson.html)，点击 **Download raw file**，用浏览器打开保存的 HTML 文件。关闭 JavaScript 时，页面会显示纸笔练习，做完后可以展开答案自查。

<details>
<summary><strong>看看练习界面</strong> · 逐题作答、展开提示、标记复习</summary>

![第三题已标记复习，答题框中有解题过程，提示已展开，答案仍然收起。](docs/practice-preview.png)

每道题的答案和复习标记独立保留，直到刷新或关闭页面。HTML 源码中包含答案，适合自测。模拟考试时，可以要求单独生成一份只含题目的试卷。

</details>

## 示例对话

助手会根据[你想完成的任务](references/domain-adaptation.md)选择合适的教法，支持 [18 种教学模式](references/teaching-modes.md)。你可以随时改变节奏。下面 12 段对话是为展示用法编写的示例。

| 你想做什么 | 示例对话 |
| --- | --- |
| 快速答疑或深入理解 | [print 返回什么](examples/quick-explanation.md) · [两个 Python 列表为何一起变化](examples/programming.md) |
| 复述并检查自己的理解 | [画出杯壁水珠的来源](examples/natural-sciences.md) · [找回遗漏的解](examples/mathematics.md) |
| 对照不同说法 | [日记与报纸](examples/humanities.md) · [讲义和课堂数据为何不同](examples/research-reading.md) |
| 练习实际操作 | [法语点餐](examples/language-learning.md) · [折叠小册子](examples/practical-skills.md) |
| 动手创作与修改 | [摄影构图点评](examples/creative-skills.md) · [用三张照片讲故事](examples/project-learning.md) |
| 测验和续学 | [交卷前修改答案](examples/exam-preparation.md) · [换个对话继续第八题](examples/continuous-learning.md) |

## 接着上次学

> 我读完了第二章，第四题看提示后做对，第五题跳过了。帮我写一份续学记录。

| 上次进度 | 下次怎么练 |
| --- | --- |
| 读完第二章 | 试着用自己的话讲出核心观点。 |
| 第四题在提示下做对 | 换一道类似的题，不看提示再试一次。 |
| 第五题还没做 | 从第五题继续，做完再判断哪些地方需要复习。 |

把[续学记录](assets/learning-progress.md)复制到下次对话里，助手就能根据[已经展示的能力](references/adaptive-learning.md)安排[后续复习](references/review-and-retention.md)。默认把进度留在对话里。对话平台有自己的历史记录策略，分享笔记前请检查敏感信息。

**可复用模板** · [学习计划](assets/study-plan.md) · [康奈尔笔记](assets/cornell-notes.md) · [知识卡](assets/knowledge-card.md) · [错题本](assets/mistake-notebook.md) · [评分表](assets/assessment-rubric.md)

可选的 [Anki 导出工具](references/learning-outputs.md#optional-anki-export)能把 JSON 笔记转成 UTF-8 导入文件，支持普通、双向和填空卡。

## 从源码构建

使用 Python 3.10 或更高版本，通过标准库一次生成两种格式。日常文字教学无需 Python、浏览器或本地服务器。

```sh
git clone https://github.com/LXTimer/adaptive-tutor.git
cd adaptive-tutor
python tools/build_release.py
```

- `dist/adaptive-tutor.zip` 是完整安装包，包含运行所需文件与许可证。
- `dist/adaptive-tutor-portable.md` 是便携版。把全文粘贴到普通 AI 对话中，再写下学习请求。它包含核心教学规则、教学模式和学习表现判断方法。模板、脚本及其他详细指南保留在完整版中。

## 兼容性与测试

- **Codex CLI 0.171.0** 已验证技能识别，并完成代表性对话抽测。**Claude Code 2.1.179** 已验证技能列表和斜杠命令，未测试登录后的模型对话。其他 [Agent Skills](https://agentskills.io/specification) 客户端尚未实测。
- 读取文件、联网搜索、执行代码、听取音频和显示交互控件的能力取决于客户端。工具不可用时，可以粘贴原文或要求分步文字讲解。只凭文字转录无法判断发音或实际动作。
- [评测集](evals/quality-rubric.md)包含 30 条触发测试和 180 个教学场景。真实模型抽测覆盖 12 类中的 14 个用例。CI 检查发布包、对话重放工具、Anki 导入和浏览器交互。

[22 份教学指南](SKILL.md#further-guidance) · [学习科学依据](references/learning-science.md) · [设计参考](CONTRIBUTING.md#design-references) · [贡献指南](CONTRIBUTING.md) · [MIT © LXTimer](LICENSE)
