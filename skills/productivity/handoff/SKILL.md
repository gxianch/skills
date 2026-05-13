---
name: handoff
description: 将当前对话压缩为交接文档，供另一个agent接手。
argument-hint: "下一个会话将用于什么？"
---

写一份交接文档，总结当前对话，让新的agent可以继续工作。保存到由`mktemp -t handoff-XXXXXX.md`生成的路径（写入前先读取文件）。

建议下一个会话要使用的skills（如果有）。

不要重复已在其他工件中捕获的内容（PRD、计划、ADR、issue、commit、diff）。改为通过路径或URL引用它们。

如果用户传递了参数，将其视为下一个会话将关注内容的描述，并相应地定制文档。
