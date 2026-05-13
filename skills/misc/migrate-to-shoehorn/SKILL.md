---
name: migrate-to-shoehorn
description: 将测试文件从`as`类型断言迁移到@total-typescript/shoehorn。当用户提到shoehorn、想要替换测试中的`as`，或需要部分测试数据时使用。
---

# 迁移到Shoehorn

## 为什么用shoehorn？

`shoehorn`让你在测试中传递部分数据，同时保持TypeScript满意。它用类型安全的替代方案替换`as`断言。

**仅用于测试代码。** 永远不要在生产代码中使用shoehorn。

`as`在测试中的问题：

- 被训练不要使用它
- 必须手动指定目标类型
- 双重as（`as unknown as Type`）用于故意错误的数据

## 安装

```bash
npm i @total-typescript/shoehorn
```

## 迁移模式

### 只需要少数属性的大对象

之前：

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20个以上属性
};

it("通过id获取用户", () => {
  // 只关心body.id但必须伪造整个Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...伪造所有20个属性
  });
});
```

之后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("通过id获取用户", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

之前：

```ts
getUser({ body: { id: "123" } } as Request);
```

之后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

之前：

```ts
getUser({ body: { id: 123 } } as unknown as Request); // 故意错误的类型
```

之后：

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 何时使用哪个

| 函数            | 用例                                           |
| --------------- | ---------------------------------------------- |
| `fromPartial()` | 传递仍然类型检查的部分数据                     |
| `fromAny()`     | 传递故意错误的数据（保留自动完成）             |
| `fromExact()`   | 强制完整对象（之后可以换成fromPartial）        |

## 工作流

1. **收集需求** - 询问用户：
   - 哪些测试文件有导致问题的`as`断言？
   - 他们是否在处理只有部分属性重要的大对象？
   - 他们是否需要传递故意错误的数据进行错误测试？

2. **安装并迁移**：
   - [ ] 安装：`npm i @total-typescript/shoehorn`
   - [ ] 查找有`as`断言的测试文件：`grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] 将`as Type`替换为`fromPartial()`
   - [ ] 将`as unknown as Type`替换为`fromAny()`
   - [ ] 从`@total-typescript/shoehorn`添加导入
   - [ ] 运行类型检查以验证
