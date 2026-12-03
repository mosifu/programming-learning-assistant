# 示例 02：Java 二叉树层序遍历

## 用户提问

> 这段层序遍历我背下来了，但换个题就写不对。帮我讲透，特别是 `int size = queue.size()` 这一句为什么不能省。

## 输入代码

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;

    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        res.add(level);
    }
    return res;
}
```

## 回答（教学模式的完整结构）

### 1. 代码定位

这是「按层收集」的标准 BFS。上游是树的根节点引用，下游是 `TreeNode` 的 `left` / `right` 字段。它不修改树结构，只读取并返回一个二维列表。

### 2. 关键观察

层序遍历的本质不是「遍历所有节点」，而是**在遍历过程中知道「当前层还剩几个节点没处理」**。这句话就是 `size` 的全部意义。

### 3. 用具体数据模拟

树：`[3, 9, 20, null, null, 15, 7]`

| 轮次 | 进入 while 时队列 | size | 内层循环取出 | level | 轮末队列 |
|---|---|---|---|---|---|
| 1 | `[3]` | 1 | 3 | `[3]` | `[9, 20]` |
| 2 | `[9, 20]` | 2 | 9, 20 | `[9, 20]` | `[15, 7]` |
| 3 | `[15, 7]` | 2 | 15, 7 | `[15, 7]` | `[]` |

第 2 轮是关键：内层循环跑 2 次，正好把这一层吃完，而新入队的 `15`、`7` 留到下一轮——因为 `size` 在进入内层前就已经固定。

### 4. 逐段讲解

**`if (root == null) return res;`**
空树提前返回。若省略，`queue.offer(null)` 在 `ArrayDeque` 上会直接抛 `NullPointerException`。

**`Queue<TreeNode> queue = new ArrayDeque<>();`**
左侧是**变量声明类型**（接口），右侧是**实际对象类型**（实现类）。变量能调用哪些方法由左侧决定，运行时执行哪个实现由右侧决定。

**`while (!queue.isEmpty())`**
队列空表示所有层处理完毕，这是外层循环唯一的终止条件。

**`int size = queue.size();`**
把「当前层节点数」快照下来。它**必须在进入内层循环之前求值**，因为循环体里会往队列追加下一层节点。

**`for (int i = 0; i < size; i++)`**
用 `size` 而不是 `queue.size()` 作为上界——这就是「层」的边界。

**`if (node.left != null) queue.offer(node.left);`**
判空后再入队，而不是先入队再判空。

### 5. 如果写成 `for (int i = 0; i < queue.size(); i++)` 会怎样

队列在循环中持续变长，`queue.size()` 每次判断都不同，内层循环会一直跑到队列被清空——**层边界消失**，最终得到的是一个扁平的 `List<Integer>`（前提是结构上还编译得过）。

这不是性能问题，是语义问题：`size` 表达「这一层有多少个」，`queue.size()` 表达「此刻队列里有多少个」。两者在循环开始后就不再相等。

### 6. 集合与接口

| 写法 | 失败时的行为 |
|---|---|
| `offer` / `poll` / `peek` | 返回 `false` / `null`，不抛异常 |
| `add` / `remove` / `element` | 失败时抛异常 |

BFS 里用 `offer` / `poll` 更自然：队列空是我们的正常控制条件，不该用异常表达。

`ArrayDeque` 实现了 `Deque`，`Deque` 又扩展了 `Queue`，因此可以赋给 `Queue` 类型变量。它的底层是循环数组，**不允许 `null` 元素**；`LinkedList` 允许 `null`，但这里用不上这个特性。

### 7. 复杂度

- 时间：`O(n)`，每个节点恰好入队一次、出队一次。
- 空间：`O(w)`，`w` 为树的最大层宽；最坏情况（完全二叉树最后一层）退化为 `O(n)`。

### 8. 易错点

1. 把 `size` 写进内层循环条件（本节第 5 点）。
2. 忘记 `root == null`，在 `ArrayDeque` 上触发 NPE。
3. 在 `node.val` 之前没有判空——注意这里判空的是**子节点**，`poll()` 出来的节点本身一定非空。
4. 把 `res.add(level)` 写进内层循环，会得到逐节点的列表而不是逐层的列表。

### 9. 小结

层序遍历的模板只有三件事：**队列存待处理节点、`size` 冻结当前层、内层循环只处理 `size` 个**。记住「谁在变、谁不变」，比背代码可靠。

### 10. 下一步

把这道题改成「之字形层序遍历」（偶数层反转），只改一处即可。改完再回头看 `size` 的作用，会更清楚它为什么是这套模板的支点。
