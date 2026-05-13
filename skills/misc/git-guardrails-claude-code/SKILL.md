---
name: git-guardrails-claude-code
description: 设置Claude Code hooks，在执行前阻止危险的git命令（push、reset --hard、clean、branch -D等）。当用户想要防止破坏性git操作、添加git安全hooks，或在Claude Code中阻止git push/reset时使用。
---

# 设置Git安全护栏

设置一个PreToolUse hook，在Claude执行危险git命令之前拦截并阻止它们。

## 被阻止的命令

- `git push`（所有变体，包括`--force`）
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

被阻止时，Claude会看到一条消息，告诉它没有权限访问这些命令。

## 步骤

### 1. 询问范围

询问用户：仅为**此项目**安装（`.claude/settings.json`）还是**所有项目**（`~/.claude/settings.json`）？

### 2. 复制hook脚本

捆绑的脚本位于：[scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

根据范围复制到目标位置：

- **项目**：`.claude/hooks/block-dangerous-git.sh`
- **全局**：`~/.claude/hooks/block-dangerous-git.sh`

用`chmod +x`使其可执行。

### 3. 将hook添加到设置

添加到相应的设置文件：

**项目**（`.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**全局**（`~/.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

如果设置文件已存在，将hook合并到现有的`hooks.PreToolUse`数组中——不要覆盖其他设置。

### 4. 询问自定义

询问用户是否想在被阻止列表中添加或删除任何模式。相应地编辑复制的脚本。

### 5. 验证

运行快速测试：

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

应该以代码2退出并向stderr打印BLOCKED消息。
