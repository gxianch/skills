---
name: setup-pre-commit
description: 在当前仓库中设置带有lint-staged（Prettier）、类型检查和测试的Husky pre-commit hooks。当用户想要添加pre-commit hooks、设置Husky、配置lint-staged，或添加提交时格式化/类型检查/测试时使用。
---

# 设置Pre-Commit Hooks

## 设置内容

- **Husky** pre-commit hook
- **lint-staged** 对所有暂存文件运行Prettier
- **Prettier** 配置（如果缺失）
- pre-commit hook中的**typecheck**和**test**脚本

## 步骤

### 1. 检测包管理器

检查`package-lock.json`（npm）、`pnpm-lock.yaml`（pnpm）、`yarn.lock`（yarn）、`bun.lockb`（bun）。使用存在的那个。不确定时默认使用npm。

### 2. 安装依赖

作为devDependencies安装：

```
husky lint-staged prettier
```

### 3. 初始化Husky

```bash
npx husky init
```

这会创建`.husky/`目录并将`prepare: "husky"`添加到package.json。

### 4. 创建`.husky/pre-commit`

写入此文件（Husky v9+不需要shebang）：

```
npx lint-staged
npm run typecheck
npm run test
```

**适配**：将`npm`替换为检测到的包管理器。如果仓库的package.json中没有`typecheck`或`test`脚本，省略这些行并告知用户。

### 5. 创建`.lintstagedrc`

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. 创建`.prettierrc`（如果缺失）

只有在不存在Prettier配置时才创建。使用这些默认值：

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 验证

- [ ] `.husky/pre-commit`存在且可执行
- [ ] `.lintstagedrc`存在
- [ ] package.json中的`prepare`脚本是`"husky"`
- [ ] `prettier`配置存在
- [ ] 运行`npx lint-staged`验证它工作

### 8. 提交

暂存所有更改/创建的文件并提交消息：`Add pre-commit hooks (husky + lint-staged + prettier)`

这将通过新的pre-commit hooks运行——这是验证一切正常的好烟雾测试。

## 注意事项

- Husky v9+不需要hook文件中的shebang
- `prettier --ignore-unknown`跳过Prettier无法解析的文件（图片等）
- pre-commit先运行lint-staged（快速，仅暂存文件），然后是完整的类型检查和测试
