<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 真正工程师的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

我每天用来做真实工程的 agent skills——不是氛围编程。

开发真实应用很难。GSD、BMAD、Spec-Kit 等方案试图通过接管流程来帮忙，但这样做会剥夺你的控制权，让流程中的 bug 难以排查。

这些 skills 设计得小巧、易于适配、可组合。兼容任何模型。基于数十年工程经验。随意改造，据为己用。享受吧。

如果你想跟进这些 skills 的更新和新 skill，可以加入我的 newsletter（约 6 万开发者）：

[订阅 Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 快速开始（30 秒安装）

1. 运行 skills.sh 安装器：

```bash
npx skills@latest add mattpocock/skills
```

2. 选择你想要的 skills，以及要安装到哪些编程 agent 上。**务必选择 `/setup-matt-pocock-skills`**。

3. 在你的 agent 中运行 `/setup-matt-pocock-skills`，它会：
   - 询问你使用哪个 issue 跟踪器（GitHub、Linear 或本地文件）
   - 询问你分类 issue 时使用的标签
   - 询问你想把生成的文档保存在哪里

4. 完成，可以开始使用了。

## 为什么要用这些 Skills

我构建这些 skills 是为了修复我在 Claude Code、Codex 和其他编程 agent 中看到的常见失败模式。

### #1：Agent 没有做我想要的事

> "没有人确切知道自己想要什么"
>
> David Thomas & Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：软件开发中最常见的失败模式是对齐偏差。你以为 agent 理解了你的意图，结果它做出来的东西完全不是你想要的。

**解决方案**：使用**追问会话**——让 agent 在开始之前向你提出详细问题：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) — 非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) — 代码场景，额外维护领域词汇表和 ADR

这是我最受欢迎的 skills。每次想做改动时都用它们。

### #2：Agent 输出太啰嗦

> 有了统一语言，开发者之间的对话和代码中的表达都来自同一个领域模型。
>
> Eric Evans，[《领域驱动设计》](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：Agent 被丢进一个项目，边做边猜术语，结果用 20 个词说一件 1 个词就能说清的事。

**解决方案**：建立共享语言。[`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 会帮你维护一个 `CONTEXT.md`，让 agent 用项目自己的术语说话。

<details>
<summary>示例</summary>

来自我的 `course-video-manager` 仓库的 [`CONTEXT.md`](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)，哪个更易读？

- **之前**："当课程某章节中的一节课被'实体化'（即在文件系统中分配位置）时出现了问题"
- **之后**："物化级联出现了问题"

这种简洁性在每次会话中都会带来回报。

</details>

> [!TIP]
> 共享语言还有很多其他好处：
>
> - **变量、函数和文件命名一致**，使用共享语言
> - 因此，**代码库对 agent 更易导航**
> - Agent **思考时消耗的 token 更少**，因为它有更简洁的语言可用

### #3：代码跑不起来

> "永远采取小而刻意的步骤。反馈速率是你的速度上限。永远不要承担太大的任务。"
>
> David Thomas & Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：即使对齐了，agent 产出的代码质量仍然参差不齐。没有反馈循环，agent 就是在盲飞。

**解决方案**：建立反馈循环。[`/tdd`](./skills/engineering/tdd/SKILL.md) 强制红绿重构循环，[`/diagnose`](./skills/engineering/diagnose/SKILL.md) 把最佳调试实践封装成一个简单的诊断流程。

### #4：代码变成了一团乱麻

> "每天都要投资于系统设计。"
>
> Kent Beck，[《极限编程》](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "最好的模块是深的。它们允许通过简单的接口访问大量功能。"
>
> John Ousterhout，[《软件设计哲学》](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：Agent 加速了编码，也加速了软件熵增。代码库以前所未有的速度变得复杂难改。

**解决方案**：关注代码设计。[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 帮你找到深化机会，建议每隔几天跑一次。

### 总结

软件工程基础比以往任何时候都更重要。这些 skills 是我将这些基础凝练为可重复实践的最佳尝试，帮助你交付职业生涯中最好的应用。享受吧。

## 参考

### 工程类

日常代码工作使用的 skills。

- **[diagnose](./skills/engineering/diagnose/SKILL.md)** — 疑难 bug 和性能回归的纪律性诊断循环：复现→最小化→假设→检测→修复→回归测试。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** — 针对现有领域模型追问你的计划，锐化术语，内联更新 `CONTEXT.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)** — 通过分类角色状态机对 issue 进行分类。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** — 在代码库中寻找深化机会，以 `CONTEXT.md` 的领域语言和 `docs/adr/` 的决策为参考。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** — 为每个仓库搭建配置脚手架（issue 跟踪器、分类标签词汇表、领域文档布局），其他工程 skills 依赖此配置。在首次使用 `to-issues`、`to-prd`、`triage`、`diagnose`、`tdd`、`improve-codebase-architecture` 或 `zoom-out` 之前运行一次。
- **[tdd](./skills/engineering/tdd/SKILL.md)** — 测试驱动开发，红绿重构循环，每次一个垂直切片地构建功能或修复 bug。
- **[to-issues](./skills/engineering/to-issues/SKILL.md)** — 将任何计划、规范或 PRD 分解为可独立获取的 issue，使用垂直切片。
- **[to-prd](./skills/engineering/to-prd/SKILL.md)** — 将当前对话上下文转换为 PRD 并提交为 issue，无需采访——直接综合已讨论的内容。
- **[zoom-out](./skills/engineering/zoom-out/SKILL.md)** — 让 agent 放大视野，对不熟悉的代码区域给出更高层次的视角。
- **[prototype](./skills/engineering/prototype/SKILL.md)** — 构建一次性原型来充实设计——可运行的终端应用（逻辑/状态问题）或多个可切换的 UI 变体。

### 效率类

通用工作流工具，不限于代码。

- **[caveman](./skills/productivity/caveman/SKILL.md)** — 超压缩通信模式，去掉填充词，token 使用量减少约 75%，技术准确性不变。
- **[grill-me](./skills/productivity/grill-me/SKILL.md)** — 对计划或设计进行无情追问，直到决策树的每个分支都解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)** — 将当前对话压缩为交接文档，供另一个 agent 继续工作。
- **[write-a-skill](./skills/productivity/write-a-skill/SKILL.md)** — 创建具有适当结构、渐进式披露和捆绑资源的新 skill。

### 杂项

偶尔用到的工具。

- **[git-guardrails-claude-code](./skills/misc/git-guardrails-claude-code/SKILL.md)** — 设置 Claude Code hooks，在执行前阻止危险的 git 命令（push、reset --hard、clean 等）。
- **[migrate-to-shoehorn](./skills/misc/migrate-to-shoehorn/SKILL.md)** — 将测试文件从 `as` 类型断言迁移到 @total-typescript/shoehorn。
- **[scaffold-exercises](./skills/misc/scaffold-exercises/SKILL.md)** — 创建包含章节、题目、解答和讲解的练习目录结构。
- **[setup-pre-commit](./skills/misc/setup-pre-commit/SKILL.md)** — 设置带有 lint-staged、Prettier、类型检查和测试的 Husky pre-commit hooks。
