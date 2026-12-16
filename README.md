# Question Brief

**English** | [中文](#中文版)

A lightweight Agent Skill that turns a vague request into a clear brief before acting. It works with DSH (DeepSeek Harness), Claude Code, and Claude.ai.

## What it does

- Checks a request against six fields: goal, why now, definition of done / verification, constraints and non-goals, context and examples, and unknowns.
- Asks only the key gaps, at most five questions, each with a recommended answer.
- Asks one round and waits for your answers.
- Turns the answers into a complete six-field brief and a minimal next step.
- Does not execute the downstream task until you confirm.

It is both a "don't act yet" prompt pattern and a reusable Agent Skill.

## Install in DSH

The user-level skill directory is `~/.dsh/skills`. Clone this repo there:

```sh
git clone https://github.com/louiseeyou/question-brief.git ~/.dsh/skills/question-brief
```

Or copy this folder to `~/.dsh/skills/question-brief/`.

Then type in a session:

```text
/question-brief I want to ...
```

If the skill does not appear in the `/` menu yet, refresh the page or start a new session.

For a project-level install, use `<project>/.dsh/skills/question-brief/`.

## Use in Claude

This is a standard `SKILL.md`; it works in Claude Code and Claude.ai.

### Claude Code

Clone the repo into Claude Code's user skill directory:

```sh
git clone https://github.com/louiseeyou/question-brief.git ~/.claude/skills/question-brief
```

Then type:

```text
/question-brief I want to ...
```

`disable-model-invocation: true` in `SKILL.md` is honored by Claude Code, so the skill is invoked manually with `/question-brief` by default. The project-level path is `<project>/.claude/skills/question-brief/`.

Reference: [Claude Code skills docs](https://code.claude.com/docs/en/skills).

### Claude.ai (web / desktop / mobile app)

1. Open **Settings > Capabilities** and enable **Create and edit files** (older label: **Code execution and file creation**). Skills require this capability.
2. Download the repo as a ZIP from GitHub (**Code > Download ZIP**), unzip it, and rename the folder to `question-brief` (it must contain `SKILL.md`).
3. Zip the entire `question-brief` folder again.
4. Open [claude.ai/customize/skills](https://claude.ai/customize/skills) or go to **Plugins** in the sidebar; click **Add** (or **+** under **Customize > Skills**) and choose **Upload plugin / Upload a skill** to upload the ZIP.
5. In a chat, explicitly invoke it: **"Use the question-brief skill: ..."**. If it does not trigger, confirm the skill is enabled and name it more explicitly.

Reference: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

This is a pure Markdown instruction file with no scripts or external code. You can read `SKILL.md` before enabling it.

## Example

```text
/question-brief I want to organize my study materials with AI, but I don't know where to start.
```

It should restate the goal, ask at most five key questions (for example, "Where are your materials now?" and "What do you want to produce?"), each with a recommended answer. After you answer, it will produce the full brief and a first step.

## Triggering

By default, the skill is **invoked by the user** with `/question-brief`, because `SKILL.md` contains:

```yaml
disable-model-invocation: true
```

Delete that line if you want the model to use it automatically when it decides the goal is unclear.

## Sources & credits

- The core inspiration is **Matt Pocock**'s [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) / [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md): align on intent through rounds of questions before starting work.
- It is also inspired by **Lauren Tan (@poteto)**'s verification-first practice, trust ladder, and habit of turning repeated corrections into reusable capabilities. See the conversation [LIVE: Poteto (creator of pstack) on shipping 1,000's of PR's a month at SpaceX](https://www.youtube.com/watch?v=MN9dGgmLyso) (2026-10-03).
- Further secondary reading: [XiaoHu.AI's interview analysis](https://xiaohu.ai/article/poteto-agent-engineering/), [MaiYang's notes on Lauren's learning path](https://maiyang.me/post/2026-10-18-lauren-tan-handing-work-to-agents/), and [AHEAD #177's podcast breakdown](https://podscan.fm/podcasts/ahead-wei-lai-bu-da-yang/episodes/177-danggrill-me-yu-jian-poteto-matt-ft-lauren-33wan-ke-xing-vs-3bai-wan-dian-yue).
- **The six-field brief, the five-question limit, and the minimal next step are this repository's independent synthesis and rewrite. This is not an official skill from Matt Pocock, Lauren Tan, or any original project, and this repository does not copy their code or text.** This project is an independent implementation and is not affiliated with or endorsed by them.

## Design notes

- Each question includes a recommended answer so you can simply reply "yes" while still having room to correct it.
- "Don't act yet" is a hard rule: no downstream execution before the brief is confirmed.

## License

MIT

<a id="中文版"></a>

# 中文版

[English](#question-brief) | **中文**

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
4. 打开 [claude.ai/customize/skills](https://claude.ai/customize/skills)，或在左侧 **Plugins / Customize > Skills** 里点击 “+”/“Add”，选择 **Upload a skill / Upload plugin**，上传该 ZIP。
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

## License

MIT
