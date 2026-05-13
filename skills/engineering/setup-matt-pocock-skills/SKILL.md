---
name: setup-matt-pocock-skills
description: 在AGENTS.md/CLAUDE.md中设置`## Agent skills`块和`docs/agents/`，使工程skills了解此仓库的issue跟踪器（GitHub或本地markdown）、分类标签词汇表和领域文档布局。在首次使用`to-issues`、`to-prd`、`triage`、`diagnose`、`tdd`、`improve-codebase-architecture`或`zoom-out`之前运行——或者如果这些skills似乎缺少关于issue跟踪器、分类标签或领域文档的上下文时运行。
disable-model-invocation: true
---

# 设置Matt Pocock的Skills

为工程skills假设的每个仓库配置搭建脚手架：

- **Issue跟踪器** — issue存放的位置（默认GitHub；也支持本地markdown）
- **分类标签** — 五个规范分类角色使用的字符串
- **领域文档** — `CONTEXT.md`和ADR的位置，以及读取它们的消费者规则

这是一个提示驱动的skill，而不是确定性脚本。探索、呈现你发现的内容、与用户确认，然后写入。

## 流程

### 1. 探索

查看当前仓库以了解其起始状态。阅读存在的内容；不要假设：

- `git remote -v`和`.git/config` — 这是GitHub仓库吗？哪个？
- 仓库根目录的`AGENTS.md`和`CLAUDE.md` — 两者存在吗？其中是否已有`## Agent skills`部分？
- 根目录的`CONTEXT.md`和`CONTEXT-MAP.md`
- `docs/adr/`和任何`src/*/docs/adr/`目录
- `docs/agents/` — 此skill的先前输出是否已存在？
- `.scratch/` — 表明本地markdown issue跟踪器约定已在使用中的标志

### 2. 呈现发现并询问

总结存在的和缺失的内容。然后**逐一**引导用户完成三个决策——呈现一个部分，获得用户的答案，然后继续下一个。不要一次性抛出所有三个。

假设用户不知道这些术语的含义。每个部分以简短的解释开始（它是什么，为什么这些skills需要它，如果他们选择不同会有什么变化）。然后显示选项和默认值。

**A部分 — Issue跟踪器。**

> 解释：issue跟踪器是此仓库issue存放的地方。`to-issues`、`triage`、`to-prd`和`qa`等skills从中读取和写入——它们需要知道是调用`gh issue create`、在`.scratch/`下写markdown文件，还是遵循你描述的其他工作流。选择你实际为此仓库跟踪工作的地方。

默认姿态：这些skills是为GitHub设计的。如果`git remote`指向GitHub，建议那个。如果`git remote`指向GitLab（`gitlab.com`或自托管主机），建议GitLab。否则（或如果用户偏好），提供：

- **GitHub** — issue存在于仓库的GitHub Issues中（使用`gh` CLI）
- **GitLab** — issue存在于仓库的GitLab Issues中（使用[`glab`](https://gitlab.com/gitlab-org/cli) CLI）
- **本地markdown** — issue作为文件存在于此仓库的`.scratch/<feature>/`下（适合个人项目或没有远程的仓库）
- **其他**（Jira、Linear等）— 请用户用一段话描述工作流；skill将其记录为自由散文

**B部分 — 分类标签词汇表。**

> 解释：当`triage` skill处理传入issue时，它通过状态机移动它——需要评估、等待报告者、准备好供AFK agent处理、准备好供人工处理，或不会修复。为此，它需要应用与你_实际配置_的字符串匹配的标签（或issue跟踪器中的等效物）。如果你的仓库已经使用不同的标签名称（例如`bug:triage`而不是`needs-triage`），在这里映射它们，这样skill就会应用正确的标签而不是创建重复项。

五个规范角色：

- `needs-triage` — 维护者需要评估
- `needs-info` — 等待报告者
- `ready-for-agent` — 完全指定，AFK就绪（agent可以在没有人工上下文的情况下处理它）
- `ready-for-human` — 需要人工实现
- `wontfix` — 不会处理

默认：每个角色的字符串等于其名称。询问用户是否想覆盖任何一个。如果他们的issue跟踪器没有现有标签，默认值就可以了。

**C部分 — 领域文档。**

> 解释：一些skills（`improve-codebase-architecture`、`diagnose`、`tdd`）读取`CONTEXT.md`文件来学习项目的领域语言，以及`docs/adr/`中的过去架构决策。它们需要知道仓库是有一个全局上下文还是多个（例如，有独立前端/后端上下文的monorepo），这样它们就能在正确的地方查找。

确认布局：

- **单一上下文** — 仓库根目录有一个`CONTEXT.md` + `docs/adr/`。大多数仓库是这样的。
- **多上下文** — 根目录有`CONTEXT-MAP.md`，指向每个上下文的`CONTEXT.md`文件（通常是monorepo）。

### 3. 确认并编辑

向用户展示草稿：

- 要添加到正在编辑的`CLAUDE.md` / `AGENTS.md`中的`## Agent skills`块（选择规则见步骤4）
- `docs/agents/issue-tracker.md`、`docs/agents/triage-labels.md`、`docs/agents/domain.md`的内容

在写入之前让他们编辑。

### 4. 写入

**选择要编辑的文件：**

- 如果`CLAUDE.md`存在，编辑它。
- 否则如果`AGENTS.md`存在，编辑它。
- 如果两者都不存在，询问用户要创建哪个——不要替他们选择。

当`CLAUDE.md`已存在时永远不要创建`AGENTS.md`（反之亦然）——始终编辑已存在的那个。

如果所选文件中已存在`## Agent skills`块，就地更新其内容而不是追加重复项。不要覆盖用户对周围部分的编辑。

该块：

```markdown
## Agent skills

### Issue跟踪器

[issue跟踪位置的单行摘要]。见`docs/agents/issue-tracker.md`。

### 分类标签

[标签词汇表的单行摘要]。见`docs/agents/triage-labels.md`。

### 领域文档

[布局的单行摘要——"单一上下文"或"多上下文"]。见`docs/agents/domain.md`。
```

然后使用此skill文件夹中的种子模板作为起点写入三个文档文件：

- [issue-tracker-github.md](./issue-tracker-github.md) — GitHub issue跟踪器
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md) — GitLab issue跟踪器
- [issue-tracker-local.md](./issue-tracker-local.md) — 本地markdown issue跟踪器
- [triage-labels.md](./triage-labels.md) — 标签映射
- [domain.md](./domain.md) — 领域文档消费者规则 + 布局

对于"其他"issue跟踪器，使用用户的描述从头写`docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户设置已完成，哪些工程skills现在将从这些文件读取。提到他们可以直接编辑`docs/agents/*.md`——只有在想切换issue跟踪器或从头开始时才需要重新运行此skill。
