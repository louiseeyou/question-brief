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

## 设计说明

- 它受 Matt Pocock 的 grilling / grill-me 和 Lauren Tan 的 verification-first 实践启发，但只保留了轻量的“最多 5 个问题”入口，不替代完整的 grilling。
- 它是独立实现，与 Matt Pocock、Lauren Tan 及其项目无关联。
- “每个问题附推荐答案”是为了让你可以直接回“是”，同时保留纠正的空间。
- “先别动手”是硬规则：没有确认 brief 之前，不应开始执行。

## English

Question Brief is a small pre-work skill for DSH. It inspects a vague request against six fields, asks at most five high-leverage questions (each with a recommended answer), waits for your reply, and then produces a complete brief plus a minimal next step. It will not execute the downstream task until you confirm.

Install by cloning this repo into `~/.dsh/skills/question-brief`, then run `/question-brief <your goal>`. Remove `disable-model-invocation` from `SKILL.md` if you want the model to invoke it automatically.

## License

MIT
