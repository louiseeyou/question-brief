# Question Brief

A lightweight Agent Skill for turning a vague request into a clear brief before acting. It works with DSH and Claude Code, and can be uploaded to Claude.ai as a custom skill.

一个轻量的 Agent Skill（可用于 DSH、Claude Code 和 Claude.ai）：在开始任务前，把模糊请求收敛成一页 brief。

## 它做什么

- 对照六个字段检查缺口：想达成什么、为什么是现在、怎么算完成、约束、背景、未知项
- 只问会改变方案的关键问题，最多 5 个；每个问题附推荐答案
- 一轮问完就停下，等你回答
- 回答后输出完整的六字段 brief 和“最小下一步”
- 在你确认之前，不执行下游任务

它既是“先别动手”的提示词，也是一个可复用的 Agent Skill（DSH / Claude）。

## 安装到 DSH

用户级技能目录是 `~/.dsh/skills`。把本仓库放到：

```sh
git clone https://github.com/louiseeyou/question-brief.git ~/.dsh/skills/question-brief
```

或者直接复制本文件夹到 `~/.dsh/skills/question-brief/`。

然后在会话里输入：

```text
/question-brief 我想在两周内做出……
```

如果 `/` 菜单里暂时看不到它，刷新页面或新开一个会话。

项目级安装可以放到 `<project>/.dsh/skills/question-brief/`。

## 在 Claude 中使用

这个 skill 是标准的 `SKILL.md`，Claude Code 和 Claude.ai 都可以使用。

### Claude Code

把仓库放到 Claude Code 的用户技能目录：

```sh
git clone https://github.com/louiseeyou/question-brief.git ~/.claude/skills/question-brief
```

然后在 Claude Code 里输入：

```text
/question-brief 我想在两周内做出……
```

`SKILL.md` 里的 `disable-model-invocation: true` 在 Claude Code 中也生效，所以默认需要手动输入 `/question-brief`。项目级目录是 `<project>/.claude/skills/question-brief/`。

参考：[Claude Code skills 文档](https://code.claude.com/docs/en/skills)。

### Claude.ai（网页 / 桌面 / 手机 App）

1. 打开 **Settings > Capabilities**，启用 **Create and edit files**（旧版界面叫 **Code execution and file creation**）；Skills 需要这个能力。
2. 从 GitHub 页面下载 ZIP（**Code > Download ZIP**），解压后把文件夹改名为 `question-brief`（文件夹里要有 `SKILL.md`）。
3. 把整个 `question-brief` 文件夹重新压缩成 ZIP。
4. 打开 [claude.ai/customize/skills](https://claude.ai/customize/skills)，或在左侧 **Plugins / Customize > Skills** 里点击 “+”，选择 **Upload a skill / Upload plugin**，上传该 ZIP。
5. 在对话里明确点名：**“使用 question-brief 技能，我想……”**。如果它没有触发，先确认技能已启用，再更明确地指定它。

参考：[在 Claude 中使用技能](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

这是纯 Markdown 的指令文件，没有脚本或外部代码；启用前可以先查看 `SKILL.md`。

## 示例

```text
/question-brief 我想用 AI 整理我的学习资料，但不知道从哪开始。
```

它应该先复述你的目标，再问你最多 5 个关键问题（比如“你的学习资料现在在哪里？”“你最终要产出什么？”），每个问题附一个推荐答案。你回答后，它才会给出完整的 brief 和第一步。

## 触发方式

默认是**用户手动调用**（`/question-brief`），因为 `SKILL.md` 里有：

```yaml
disable-model-invocation: true
```

如果你希望模型在发现目标不清时自动使用它，删除这一行即可。

## 理念来源与致谢

- 核心灵感来自 **Matt Pocock** 的 [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) / [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)：通过一轮轮问题先对齐意图，再开始做。
- 也受到 **Lauren Tan（@poteto）** 的 verification-first、信任阶梯，以及“把重复纠正沉淀成可复用能力”的实践启发；相关对谈见 Matt Pocock 的 [LIVE: Poteto (creator of pstack) on shipping 1,000's of PR's a month at SpaceX](https://www.youtube.com/watch?v=MN9dGgmLyso)（2026-10-03）。
- 进一步的二手整理：[XiaoHu.AI 的访谈解读](https://xiaohu.ai/article/poteto-agent-engineering/)、[MaiYang 对 Lauren 学习路径的整理](https://maiyang.me/post/2026-10-18-lauren-tan-handing-work-to-agents/)、[AHEAD #177 的播客拆解](https://podscan.fm/podcasts/ahead-wei-lai-bu-da-yang/episodes/177-danggrill-me-yu-jian-poteto-matt-ft-lauren-33wan-ke-xing-vs-3bai-wan-dian-yue)。
- **六字段 brief、最多 5 问和最小下一步是本仓库作者的独立综合与改写，不是 Matt Pocock、Lauren Tan 或任何原项目的官方 skill；本仓库未复制他们的代码或文本。** 本项目是独立实现，与原作者及其项目无隶属或背书关系。

## 设计说明

- “每个问题附推荐答案”是为了让你可以直接回“是”，同时保留纠正的空间。
- “先别动手”是硬规则：没有确认 brief 之前，不应开始执行。

## English

Question Brief is a small pre-work Agent Skill for DSH, Claude Code, and Claude.ai. It inspects a vague request against six fields, asks at most five high-leverage questions (each with a recommended answer), waits for your reply, and then produces a complete brief plus a minimal next step. It will not execute the downstream task until you confirm.

For DSH, clone this repo into `~/.dsh/skills/question-brief`, then run `/question-brief <your goal>`.

For Claude Code, clone this repo into `~/.claude/skills/question-brief`, then run `/question-brief <your goal>`. Remove `disable-model-invocation` from `SKILL.md` if you want the model to invoke it automatically.

For Claude.ai, enable the code execution / file creation option in Settings > Capabilities (the label may be "Create and edit files" or the older "Code execution and file creation"), upload a ZIP of the `question-brief` folder from Customize > Skills, then explicitly ask Claude to use the question-brief skill.

Credits: inspired by Matt Pocock's grilling / grill-me skills and Lauren Tan's verification-first work. The six-field brief and five-question limit are this repo's independent synthesis. This project is not an official skill and is not affiliated with or endorsed by them. See the Chinese section above for source links.

## License

MIT
