# Question Brief

A lightweight DSH (DeepSeek Harness) skill for turning a vague request into a clear brief before acting.

一个用于 DSH（DeepSeek Harness）的 skill：在开始任务前，把模糊请求收敛成一页 brief。

## 它做什么

- 对照六个字段检查缺口：想达成什么、为什么是现在、怎么算完成、约束、背景、未知项
- 只问会改变方案的关键问题，最多 5 个；每个问题附推荐答案
- 一轮问完就停下，等你回答
- 回答后输出完整的六字段 brief 和“最小下一步”
- 在你确认之前，不执行下游任务

它既是 ChatGPT/Claude 式的“先别动手”提示词，也是一个可复用的 DSH skill。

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

Question Brief is a small pre-work skill for DSH. It inspects a vague request against six fields, asks at most five high-leverage questions (each with a recommended answer), waits for your reply, and then produces a complete brief plus a minimal next step. It will not execute the downstream task until you confirm.

Install by cloning this repo into `~/.dsh/skills/question-brief`, then run `/question-brief <your goal>`. Remove `disable-model-invocation` from `SKILL.md` if you want the model to invoke it automatically.

Credits: inspired by Matt Pocock's grilling / grill-me skills and Lauren Tan's verification-first work. The six-field brief and five-question limit are this repo's independent synthesis. This project is not an official skill and is not affiliated with or endorsed by them. See the Chinese section above for source links.

## License

MIT
