# 按首次出现顺序去重

<!-- id: recipe-stable-deduplication | tags: python, collections, deduplication -->

[English](stable-deduplication.en.md) · [返回目录](README.md)

## 适用场景

从数据源读取一串可哈希值，输出只包含每个值的第一次出现，顺序依照输入。

## 示例

```python
def unique_in_order(items):
    seen = set()
    result = []
    for item in items:
        if item in seen:
            continue
        seen.add(item)
        result.append(item)
    return result
```

`unique_in_order(["b", "a", "b", "c"])` 返回 `["b", "a", "c"]`。空输入返回空列表。

## 要点

集合和输出列表的空间随不同值的数量增长。字典等不可哈希对象可以先选择一个可哈希的业务键，再按该键去重。
