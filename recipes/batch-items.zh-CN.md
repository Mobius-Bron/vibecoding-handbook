# 按固定数量分批处理

<!-- id: recipe-batch-items | tags: batching, iteration, python -->

[English](batch-items.en.md) · [返回目录](README.md)

需要分批写入或逐组处理时，可以从可迭代输入按顺序取值，每次产出一个列表。传入正整数指定批大小，最后剩余的元素单独成批，空输入不会产生批次。

```python
def batches(items, size: int):
    if size < 1:
        raise ValueError("batch size must be positive")

    batch = []
    for item in items:
        batch.append(item)
        if len(batch) == size:
            yield batch
            batch = []

    if batch:
        yield batch
```

以 `list(batches(range(5), 2))` 为例，结果是 `[[0, 1], [2, 3], [4]]`。生成器会在开始迭代时校验批大小。处理大输入时，逐批消费即可将生成器内部缓冲限制在一个批次。

示例适用 Python 3。
