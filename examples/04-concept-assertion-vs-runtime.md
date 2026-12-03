# 示例 04：`as` 断言之后，数据就真的是那个类型了吗

## 用户提问

> 我加了 `as User`，为什么 `user.id + 1` 还是拼字符串？加了断言不应该就变成 number 了吗？

## 输入代码

```ts
interface User {
  id: number;
  name: string;
}

const raw = JSON.parse('{"id": "1", "name": "ada"}');
const user = raw as User;

console.log(typeof user.id);  // "string"
console.log(user.id + 1);     // "11"
```

## 回答（教学模式的完整结构）

### 1. 直接回答

不会。`as User` 只对**编译器**说「请把这个值当成 `User` 来看」，它在运行时**不产生任何代码**，既不转换、也不校验。`id` 在运行时依然是字符串 `"1"`。

### 2. 三个层次要分清

| 层次 | 发生时机 | 这段代码里的对应物 |
|---|---|---|
| 类型标注 / 断言 | 编译期，编译后被擦除 | `raw as User` |
| 运行时实际数据 | 程序执行时真实存在的值 | `JSON.parse` 产出的 `{id: "1"}` |
| 运行时校验 | 只有显式写出来的检查 | 这段代码里**没有** |

### 3. 为什么编译器没有拦住

`JSON.parse` 的返回类型是 `any`。`any` 会关闭类型检查，因此 `raw as User` 不会报错——**任何类型都能和 `any` 互相断言**。

如果换成 `unknown`，情况就不同了：

```ts
const raw: unknown = JSON.parse('{"id": "1"}');
const user = raw as User;   // 仍然能断言，但至少你是有意为之
// const n: number = raw;   // unknown 不能直接赋给具体类型
```

断言依然不会报错，但 `unknown` 强制你在使用前先做点什么，`any` 则一路放行。

### 4. 运行时发生了什么

```ts
const user = { id: "1", name: "ada" };   // 断言后的真实值
user.id + 1;                              // "1" + 1 → 字符串拼接 → "11"
```

`+` 的行为由**运行时类型**决定，不是由你写的类型注解决定。这就是为什么 `typeof user.id` 依然是 `"string"`。

如果后续调用 `user.id.toFixed(2)`，编译期完全通过，运行时直接抛 `TypeError: user.id.toFixed is not a function`——**错误被推迟到了运行期**，这正是断言的主要风险。

### 5. 正确做法：把校验写出来

```ts
function isUser(value: unknown): value is User {
  if (typeof value !== "object" || value === null) return false;
  const o = value as Record<string, unknown>;
  return typeof o.id === "number" && typeof o.name === "string";
}

const parsed: unknown = JSON.parse(text);
if (!isUser(parsed)) throw new Error("invalid user payload");
// 这里 parsed 已被收窄为 User
```

要点：`value is User` 是**类型谓词**，它让编译器在 `if` 之后收窄类型；真正的判断由函数体里的 `typeof` 完成。**收窄的可信度，来自你写下的检查**。

生产项目里通常用 Zod、Valibot 之类的库做这件事，原理相同：由 schema 生成运行时校验，同时推导出静态类型。

### 6. 那什么时候可以用 `as`

- 边界处**已经校验过**，只是想省掉重复的收窄（例如校验函数内部）；
- 类型确实比编译器知道的更窄，例如 `document.getElementById("app") as HTMLDivElement`（前提是你确定那个 id 一定对应 div）；
- 处理 `any` 的历史代码时做过渡。

判断标准只有一条：**你能不能指出「这个值为什么一定是这个类型」的依据**。说不出来，就不该用断言。

### 7. 小结

`as` 是「让编译器闭嘴」，不是「让数据变形」。类型系统保护的是编译期的一致性，运行时数据的形状必须靠代码自己保证。

### 8. 下一步

把上面的 `isUser` 改成支持可选字段（`name?`）的版本，体会一下「类型谓词 + 可选属性」组合时校验该怎么写。这是接口联调里最常见的形态。
