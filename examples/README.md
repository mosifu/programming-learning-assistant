# 示例对话集

这里的 5 个示例用来展示：**同一个问题，教学模式下的回答长什么样**，以及**什么情况下不该启用教学结构**。

示例中的代码为教学用的最小可读版本，`callModel`、`TreeNode` 等外部实现标注为「未提供」，回答中不会臆测其内部逻辑——这正是 `SKILL.md` 第 8 条的要求。

| 文件 | 场景 | 展示的重点 |
|---|---|---|
| [01-read-typescript-agent-loop.md](01-read-typescript-agent-loop.md) | 阅读 TypeScript Agent 主循环 | 先定位再拆解、按执行顺序讲、不猜测未提供的 `callModel` |
| [02-java-binary-tree-bfs.md](02-java-binary-tree-bfs.md) | Java 二叉树层序遍历 | 接口与实现类的区分、层边界的取法、复杂度与易错点 |
| [03-python-mutable-default.md](03-python-mutable-default.md) | Python 默认参数陷阱 | 名字绑定与对象身份、最小修正、不用 `if not bucket` 的原因 |
| [04-concept-assertion-vs-runtime.md](04-concept-assertion-vs-runtime.md) | `as` 断言是否真的校验数据 | 编译期约束与运行时行为的边界 |
| [05-boundary-not-triggered.md](05-boundary-not-triggered.md) | 只说「给我写个防抖函数」 | 触发边界：普通交付不套教学结构 |

## 怎么用

- **对比学习**：先自己回答一遍，再对照示例看结构差异，比直接读规范更容易内化。
- **校准触发**：如果你发现 AI 在日常开发任务里也长篇大论，对照第 5 个示例，检查是不是描述里的触发条件写得太宽。
- **二次开发**：示例回答的结构对应 `SKILL.md` 第 4 节的四类模板（源码 / 刷题 / 概念 / 材料），可以按自己的习惯调整顺序，但不要删掉「边界与风险」和「下一步」两节——它们决定了回答是「讲完」还是「讲透」。
