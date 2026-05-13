---
name: triage
description: 通过由分类角色驱动的状态机对issue进行分类。当用户想要创建issue、分类issue、审查传入的bug或功能请求、为AFK agent准备issue，或管理issue工作流时使用。
---

# 分类

通过一组分类角色的小型状态机，在项目issue跟踪器上移动issue。

分类期间发布到issue跟踪器的每条评论或issue**必须**以此免责声明开头：

```
> *这是由AI在分类期间生成的。*
```

## 参考文档

- [AGENT-BRIEF.md](AGENT-BRIEF.md) — 如何编写持久的agent简报
- [OUT-OF-SCOPE.md](OUT-OF-SCOPE.md) — `.out-of-scope/`知识库的工作方式

## 角色

两个**类别**角色：

- `bug` — 某些东西坏了
- `enhancement` — 新功能或改进

五个**状态**角色：

- `needs-triage` — 维护者需要评估
- `needs-info` — 等待报告者提供更多信息
- `ready-for-agent` — 完全指定，AFK agent可以处理
- `ready-for-human` — 需要人工实现
- `wontfix` — 不会处理

每个已分类的issue应该恰好携带一个类别角色和一个状态角色。如果状态角色冲突，标记它并在做任何事情之前询问维护者。

这些是规范角色名称——issue跟踪器中使用的实际标签字符串可能不同。映射应该已经提供给你——如果没有，运行`/setup-matt-pocock-skills`。

状态转换：未标记的issue通常先进入`needs-triage`；从那里移动到`needs-info`、`ready-for-agent`、`ready-for-human`或`wontfix`。一旦报告者回复，`needs-info`返回到`needs-triage`。维护者可以随时覆盖——标记看起来不寻常的转换并在继续之前询问。

## 调用

维护者调用`/triage`并用自然语言描述他们想要什么。解释请求并行动。示例：

- "给我看看需要我注意的东西"
- "我们来看看#42"
- "将#42移到ready-for-agent"
- "什么已经准备好让agent处理了？"

## 显示需要注意的内容

查询issue跟踪器并按最旧优先呈现三个桶：

1. **未标记** — 从未分类。
2. **`needs-triage`** — 评估进行中。
3. **`needs-info`且自上次分类笔记以来有报告者活动** — 需要重新评估。

显示计数和每个issue的单行摘要。让维护者选择。

## 分类特定issue

1. **收集上下文。** 阅读完整issue（正文、评论、标签、报告者、日期）。解析任何先前的分类笔记，这样你就不会重新询问已解决的问题。使用项目的领域词汇表探索代码库，尊重该区域的ADR。阅读`.out-of-scope/*.md`并找出任何类似此issue的先前拒绝。

2. **推荐。** 告诉维护者你的类别和状态建议及理由，加上与issue相关的简短代码库摘要。等待指示。

3. **复现（仅限bug）。** 在任何追问之前，尝试复现：阅读报告者的步骤，追踪相关代码，运行测试或命令。报告发生了什么——成功复现并附代码路径、复现失败，或细节不足（强烈的`needs-info`信号）。确认的复现使agent简报更有力。

4. **追问（如需要）。** 如果issue需要充实，运行`/grill-with-docs`会话。

5. **应用结果：**
   - `ready-for-agent` — 发布agent简报评论（[AGENT-BRIEF.md](AGENT-BRIEF.md)）。
   - `ready-for-human` — 与agent简报相同的结构，但注明为什么不能委托（判断调用、外部访问、设计决策、手动测试）。
   - `needs-info` — 发布分类笔记（下面的模板）。
   - `wontfix`（bug）— 礼貌解释，然后关闭。
   - `wontfix`（enhancement）— 写入`.out-of-scope/`，从评论链接到它，然后关闭（[OUT-OF-SCOPE.md](OUT-OF-SCOPE.md)）。
   - `needs-triage` — 应用角色。如果有部分进展，可选评论。

## 快速状态覆盖

如果维护者说"将#42移到ready-for-agent"，信任他们并直接应用角色。确认你将要做什么（角色变更、评论、关闭），然后行动。跳过追问。如果在没有追问会话的情况下移到`ready-for-agent`，询问他们是否想写agent简报。

## 需要信息模板

```markdown
## 分类笔记

**我们目前已确认的：**

- 要点1
- 要点2

**我们仍需要你提供的（@reporter）：**

- 问题1
- 问题2
```

将追问期间解决的所有内容捕获在"已确认"下，这样工作就不会丢失。问题必须具体且可操作，而不是"请提供更多信息"。

## 恢复之前的会话

如果issue上存在先前的分类笔记，阅读它们，检查报告者是否回答了任何未解决的问题，并在继续之前呈现更新的情况。不要重新询问已解决的问题。
