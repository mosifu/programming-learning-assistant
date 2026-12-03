# 示例 03：Python 默认参数为什么会「记住」上一次的值

## 用户提问

> 这个函数第二次调用返回 `['a', 'b']`，不是应该返回 `['b']` 吗？我没有用全局变量啊。

## 输入代码

```python
def collect(item, bucket=[]):
    bucket.append(item)
    return bucket

print(collect("a"))   # ['a']
print(collect("b"))   # ['a', 'b']
```

## 回答（教学模式的完整结构）

### 1. 先给结论

`bucket=[]` 里的 `[]` **只在 `def` 执行的那一刻创建一次**，之后每次调用都复用同一个列表对象。它不是「每次调用都新建一个空列表」。

### 2. 执行时机

Python 执行到 `def collect(...)` 这一行时，会做两件事：

1. 创建一个函数对象；
2. 把默认值 `[]` 求值并**存进函数对象的 `__defaults__` 属性**。

此后每次调用 `collect(x)` 且没有传第二个参数，`bucket` 都直接指向 `__defaults__` 里那个列表——同一个对象。

可以自己验证：

```python
print(collect.__defaults__)   # (['a', 'b'],)
```

### 3. 名字、对象与身份

```python
def collect(item, bucket=[]):
    bucket.append(item)
    return bucket

a = collect("a")
b = collect("b")
print(a is b)   # True
print(id(a), id(b))  # 同一个数字
```

`a` 和 `b` 是两个名字，绑定到**同一个列表对象**。`append` 是原地修改，不产生新对象，所以两个名字看到的都是修改后的结果。

这与「重新赋值」有本质区别：

```python
bucket = bucket + [item]   # 创建新列表，原对象不变
bucket.append(item)        # 原地修改，原对象改变
```

### 4. 最小修正

```python
def collect(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

改动只有两处：默认值换成 `None`（不可变、无状态），在函数体内判断后新建列表。

### 5. 为什么不用 `if not bucket`

因为空列表和 `None` 不是一回事：

```python
shared = []
collect("a", shared)      # 传入了列表，想让它被修改
# 若写 if not bucket: bucket = []，这里会新建列表，
# shared 依然是空的 —— 调用方的列表没有被修改
```

`if bucket is None` 只处理「没传」这一种情况，语义精确；`if not bucket` 会把「传了空列表」也误判成「没传」。

### 6. 什么时候可变默认值是对的

可变默认值不总是错误。当**有意共享**时它是特性，例如缓存：

```python
def fib(n, memo={}):
    if n in memo:
        return memo[n]
    memo[n] = n if n < 2 else fib(n - 1) + fib(n - 2)
    return memo[n]
```

这里的 `memo` 就是要跨调用累积。判断标准不是「用了可变默认值」，而是「这个共享是不是你想要的」。

### 7. 小结

- 默认值在**函数定义时**求值一次，不是调用时。
- `append` 修改对象，`=` 重新绑定名字——前者影响所有引用，后者只影响当前名字。
- 想「每次都是新的」，用 `None` 哨兵；想「跨调用累积」，才用可变默认值。

### 8. 下一步

把 `collect` 改成「返回新列表、不修改传入列表」的版本（`return [*bucket, item]`），再对比两种设计对调用方的影响。这一步能顺带厘清「函数是否应该修改入参」这个更普遍的问题。
