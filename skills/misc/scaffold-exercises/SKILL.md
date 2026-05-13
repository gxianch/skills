---
name: scaffold-exercises
description: 创建通过lint检查的练习目录结构，包含章节、题目、解答和讲解。当用户想要搭建练习脚手架、创建练习存根，或设置新课程章节时使用。
---

# 搭建练习脚手架

创建通过`pnpm ai-hero-cli internal lint`的练习目录结构，然后用`git commit`提交。

## 目录命名

- **章节**：`exercises/`内的`XX-section-name/`（例如`01-retrieval-skill-building`）
- **练习**：章节内的`XX.YY-exercise-name/`（例如`01.03-retrieval-with-bm25`）
- 章节编号 = `XX`，练习编号 = `XX.YY`
- 名称使用短横线命名法（小写，连字符）

## 练习变体

每个练习至少需要以下子文件夹之一：

- `problem/` - 带TODO的学生工作区
- `solution/` - 参考实现
- `explainer/` - 概念材料，无TODO

存根时，除非计划另有说明，默认使用`explainer/`。

## 必需文件

每个子文件夹（`problem/`、`solution/`、`explainer/`）需要一个`readme.md`：

- **不能为空**（必须有真实内容，即使只有一行标题也可以）
- 没有损坏的链接

存根时，创建带有标题和描述的最小readme：

```md
# 练习标题

描述在这里
```

如果子文件夹有代码，还需要一个`main.ts`（>1行）。但对于存根，只有readme的练习也可以。

## 工作流

1. **解析计划** - 提取章节名称、练习名称和变体类型
2. **创建目录** - 对每个路径使用`mkdir -p`
3. **创建存根readme** - 每个变体文件夹一个`readme.md`，带有标题
4. **运行lint** - `pnpm ai-hero-cli internal lint`进行验证
5. **修复任何错误** - 迭代直到lint通过

## Lint规则摘要

linter（`pnpm ai-hero-cli internal lint`）检查：

- 每个练习有子文件夹（`problem/`、`solution/`、`explainer/`）
- 至少存在`problem/`、`explainer/`或`explainer.1/`之一
- 主子文件夹中存在`readme.md`且非空
- 没有`.gitkeep`文件
- 没有`speaker-notes.md`文件
- readme中没有损坏的链接
- readme中没有`pnpm run exercise`命令
- 每个子文件夹需要`main.ts`，除非只有readme

## 移动/重命名练习

重新编号或移动练习时：

1. 使用`git mv`（不用`mv`）重命名目录——保留git历史
2. 更新数字前缀以维持顺序
3. 移动后重新运行lint

示例：

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 示例：从计划存根

给定如下计划：

```
第05章：记忆技能构建
- 05.01 记忆简介
- 05.02 短期记忆（讲解 + 题目 + 解答）
- 05.03 长期记忆
```

创建：

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

然后创建readme存根：

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# 记忆简介"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# 长期记忆"
```
