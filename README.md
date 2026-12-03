# programming-learning-assistant

> 一个面向「学编程」而不是「写代码」的 Agent Skill。
>
> *An Agent Skill that switches your AI assistant into **teaching mode**: explain the code, don't just write it.*

---

## 它解决什么问题

大模型非常擅长直接给出能跑的代码，但这也意味着学习往往没有真正发生：拿到答案，跳过推理，下一次遇到同样的结构依然看不懂。

这个 Skill 把 AI 的回答方式从「交付结果」切换为「讲清过程」：

- 代码为什么这样写，而不是换一种写法；
- 它在什么时机执行，执行顺序是什么；
- 数据从哪里来，经过哪些函数和变量，最后流向哪里；
- 哪些属于编译期约束，哪些属于运行时行为；
- 你怎样把这套理解迁移到相似的代码或新问题上。

它是一套**独立的学习模式**，只在你明确要学习、要讲解、要分析源码时生效，不会持续干扰日常的功能开发。

## 何时启用

| 应该启用 | 不应主动启用 |
|---|---|
| 阅读项目源码，理解调用链与架构 | 直接实现一个功能、生成一段代码 |
| 分析函数执行流程、设计原因、边界条件 | 常规 Bug 修复，只要补丁 |
| 学习语言语法、类型系统、运行时机制 | 只要简短事实、命令或 API 用法 |
| 算法刷题：思路、模拟、复杂度、易错点 | 与编程学习无关的写作、规划、问答 |
| 要求整理学习笔记、生成学习材料 | 用户明确要求「直接给代码」 |

意图不明确时，按当前请求最直接的目标回答；只有学习意图明显时才启用完整教学结构。

## 快速开始

### 方式一：放进 Agent Skills 目录（推荐）

```bash
# 直接克隆成与 SKILL.md 中 name 一致的目录名
git clone https://github.com/mosifu/programming-learning-assistant.git \
  ~/.claude/skills/programming-learning-assistant
```

其他平台同理，把仓库内容放到该平台的 skills / 自定义技能目录，目录名使用 `programming-learning-assistant`。

### 方式二：在平台里导入

下载仓库 ZIP，通过平台的「导入 Skill / 自定义技能」入口上传即可。ZIP 内保持 `SKILL.md` 在根目录、`references/` 作为同级目录。

### 方式三：当作提示词使用

`SKILL.md` 本身就是一份完整的教学规范，可以直接粘贴到自定义 Agent 的系统提示或 `AGENTS.md` 中；`references/` 下的文件按需追加。

## 使用方式

导入后，在开始学习时明确说明即可：

```text
启用编程学习助手模式，讲解 src/kernel/loop.ts 里 runAgent 的执行流程。
```

```text
用学习模式分析这道题：为什么这里要用单调栈，而不是暴力枚举？
```

```text
按 Skill 中的教学规范，讲解这段 Java 代码里 Queue<TreeNode> queue = new ArrayDeque<>() 的含义。
```

支持自动调用的平台会依据 `SKILL.md` 的描述判断是否启用；不确定时，直接在句子里加上「学习模式 / 讲解 / 分析源码」即可触发。

## 示例

`examples/` 是一组完整对照：同一个问题，教学模式下的回答长什么样，以及什么时候**不该**套教学结构。

| 示例 | 场景 | 看点 |
|---|---|---|
| [01 阅读 TS Agent 主循环](examples/01-read-typescript-agent-loop.md) | 源码阅读 | 先定位再拆解、按执行顺序讲、不猜测未提供的实现 |
| [02 Java 二叉树层序遍历](examples/02-java-binary-tree-bfs.md) | 算法刷题 | 接口与实现类、层边界的取法、复杂度与易错点 |
| [03 Python 默认参数](examples/03-python-mutable-default.md) | 语言陷阱 | 名字绑定与对象身份、最小修正 |
| [04 `as` 断言与运行时](examples/04-concept-assertion-vs-runtime.md) | 概念澄清 | 编译期约束与运行时行为的边界 |
| [05 普通交付不启用](examples/05-boundary-not-triggered.md) | 触发边界 | 该简短时简短，才是 Skill 能长期开着的原因 |

## 目录结构

```text
programming-learning-assistant/
├── SKILL.md                      # 核心：触发条件、教学原则、回答结构、准确性要求
├── examples/                     # 5 个示例对话：四类回答模板 + 一个触发边界案例
├── references/
│   ├── teaching-method.md        # 源码分层阅读法、复杂函数分析模板、流程图与知识收束
│   ├── typescript-guide.md       # 类型系统、泛型、条件类型、异步机制
│   ├── java-guide.md             # 面向对象、集合框架、泛型与类型擦除、二叉树题解
│   └── python-guide.md           # 类型注解、可变对象、迭代器与生成器、刷题规范
├── README.md
└── LICENSE
```

`SKILL.md` 是入口，`references/` 只在需要更细致的讲解方法时才被读取，避免一次性塞满上下文；`examples/` 不进入上下文，仅供人和模型对照校准。

## 设计原则

1. **先整体，后局部**：先说清代码在项目中的位置和职责，再按执行顺序拆解。
2. **先目的，后语法**：先讲这一段解决什么问题，再拆语法细节。
3. **解释为什么**：给出设计动机、替代方案与取舍，而不是逐行翻译代码。
4. **沿真实执行顺序**：区分声明时、调用时、`await` 之后、回调触发时。
5. **区分静态与动态**：编译期类型约束、运行时行为、框架约定、注释里的业务规则，四者不混为一谈。
6. **不猜测缺失实现**：只看到调用点时，明确说明「能确认什么、还需要看什么」。
7. **引导而非代劳**：先给思路与检查点；用户已有实现时先分析其代码，指出最小修正，而不是整段重写。
8. **一次只讲一件事**：不为了凑结构而堆砌无关内容。

## 语言覆盖

| 语言 | 重点内容 |
|---|---|
| TypeScript | `interface` / `type` 的取舍、判别联合、条件类型分发、泛型推导、`Promise` 与 `async/await`、`AbortSignal`、`timer.unref()` 等 Node.js 细节 |
| Java | 面向接口编程、集合框架的接口与实现类、泛型擦除与通配符、JVM 运行时概念、二叉树与递归 |
| Python | 类型注解与实际运行时校验的边界、可变对象与引用语义、切片规则、迭代器与生成器、算法刷题 |

## 兼容性说明

本项目采用通用的 Agent Skill 结构：YAML frontmatter（`name` + `description`）+ Markdown 正文 + `references/` 按需加载。

不同平台对 Skill 的导入入口、自动调用机制、frontmatter 字段的支持程度并不一致，不能保证所有自定义智能体都能直接导入。若平台不支持自动调用，把 `SKILL.md` 作为系统提示的一部分使用即可。

## 贡献

欢迎提交 Issue 或 Pull Request：补充新的语言专项、修正讲解规范中的偏差、或提供更好的示例。请保持两条底线——**不虚构未提供的实现**、**不把类型约束说成运行时校验**。

## License

[MIT](LICENSE)
