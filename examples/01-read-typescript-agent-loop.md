# 示例 01：阅读 TypeScript Agent 的主循环

## 用户提问

> 启用编程学习助手模式。这段 `runAgent` 是怎么跑的？为什么工具结果要 push 两次消息？

## 输入代码

```ts
type Message = { role: "user" | "assistant" | "tool"; content: string };
type Tool = { name: string; run: (input: string) => Promise<string> };
type ModelReply = { content?: string; toolCall?: { name: string; input: string } };

export async function runAgent(goal: string, tools: Tool[], maxSteps = 5) {
  const messages: Message[] = [{ role: "user", content: goal }];

  for (let step = 0; step < maxSteps; step++) {
    const reply: ModelReply = await callModel(messages);

    if (reply.toolCall) {
      const { toolCall } = reply;
      const tool = tools.find((t) => t.name === toolCall.name);
      if (!tool) throw new Error(`unknown tool: ${toolCall.name}`);

      const result = await tool.run(toolCall.input);
      messages.push({ role: "assistant", content: reply.content ?? "" });
      messages.push({ role: "tool", content: result });
      continue;
    }

    return reply.content ?? "";
  }

  throw new Error(`agent exceeded ${maxSteps} steps`);
}
```

## 回答（教学模式的完整结构）

### 1. 代码定位

这是 Agent 的**主控制循环**，位于「调用模型」与「执行工具」之间。上游是用户入口（传入 `goal` 与可用工具表），下游是模型客户端 `callModel` 和具体工具实现 `Tool.run`。它本身不做业务判断，只负责推进对话状态。

### 2. 整体作用

一句话概括：**反复问模型 → 模型要工具就执行并把结果写回消息 → 再问模型，直到模型给出最终文本或超出步数上限。**

- 输入：目标文本、工具表、最大步数
- 输出：最终回答字符串（或抛错）
- 副作用：调用外部模型与工具（网络/文件等），`messages` 随轮次增长

### 3. 执行流程

1. 把 `goal` 包装成第一条 `user` 消息；
2. 进入 `for`，`step` 从 0 到 `maxSteps - 1`；
3. `await callModel(messages)` 拿到 `reply`；
4. 有 `toolCall` → 查工具 → 执行 → 追加两条消息 → `continue` 进入下一轮；
5. 没有 `toolCall` → 返回 `reply.content`；
6. 循环自然结束（步数用尽）→ 抛错。

### 4. 逐段讲解

**`const messages: Message[] = [...]`**
初始化对话历史。注意它之后只增不减——这决定了上下文长度会随轮次线性增长。

**`for (let step = 0; step < maxSteps; step++)`**
用计数循环而不是 `while (true)`，是为了给「模型一直要工具」这种情况一个确定的终止条件。

**`if (reply.toolCall)` + `const { toolCall } = reply`**
先判断再解构。这一步不只是写法偏好：`toolCall` 在 `if` 内部被收窄为非 `undefined`，解构后传给箭头函数时类型仍然可靠。若直接在 `find` 回调里写 `reply.toolCall!.name`，就得靠非空断言兜底——因为**回调函数的执行时机编译器无法保证，外层收窄不会带进去**。

**`tools.find(...)` + `throw`**
工具名来自模型输出，属于不可信输入。查不到时直接抛错，而不是静默跳过。

**两次 `push`**
第一次写 `assistant`（模型刚才说的话），第二次写 `tool`（工具返回值）。

**`continue`**
跳过本轮剩下的代码，回到 `for` 的 `step++`。如果没有它，会直接落到 `return reply.content ?? ""`，把「还要继续调用工具」的轮次错误地当成结束。

### 5. 关键语法

| 片段 | 含义 |
|---|---|
| `role: "user" \| "assistant" \| "tool"` | 字符串字面量联合类型，编译期限定取值范围 |
| `content?: string` | 可选属性，表示该字段可以缺省 |
| `run: (input: string) => Promise<string>` | 函数类型属性：接收字符串，返回 Promise |
| `reply.content ?? ""` | 空值合并：只有 `undefined` / `null` 才回退，空字符串会保留 |

注意 `??` 与 `||` 的差别：若模型合法返回 `""`，`||` 会把它替换成默认值，`??` 不会。这里用 `??` 更贴近「字段缺失」的语义。

### 6. 设计原因

**为什么要先 push `assistant` 再 push `tool`？**
工具调用协议要求「工具结果」必须紧跟在「发起该调用的 assistant 消息」之后。只 push 工具结果，下一轮模型看到的是一条来路不明的 `tool` 消息，无法对应到具体调用，多轮之后尤其容易错位。

**为什么抛错而不是返回空串？**
让调用方能区分「Agent 正常结束但内容为空」与「Agent 失败」。两者在 UI 和重试策略上处理方式完全不同。

### 7. 边界与风险

- **单次工具异常会中断整个循环**：`tool.run` 抛错时没有 `try/catch`，错误会直接冒泡。要不要把错误当成工具结果回灌给模型重试，是产品层面的设计选择。
- **上下文无限增长**：没有裁剪或摘要，长任务会撞上下文上限。
- **全程串行**：模型一次只返回一个 `toolCall`，多工具并行需要额外改造。
- **未提供实现**：`callModel` 的内部逻辑（重试、超时、计费）本段看不到，无法判断它的失败行为，需要查看其定义。

### 8. 小结

这段代码把 Agent 的本质压缩成了 20 行：**状态在 `messages` 里累积，控制流由「模型是否要工具」决定，边界由 `maxSteps` 兜住**。真正复杂的部分不在循环，而在上下文管理与错误恢复。

### 9. 下一步

建议接着看 `callModel` 的实现，重点确认三件事：超时如何处理、返回结构是否被校验、失败是否重试。这三点决定了上面「边界与风险」里哪些是真实存在的问题。
