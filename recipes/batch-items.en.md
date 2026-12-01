# Process items in fixed-size batches

<!-- id: recipe-batch-items | tags: batching, iteration, python -->

[简体中文](batch-items.zh-CN.md) · [Back to index](README.md#english)

When writing or processing items in batches, read an iterable in order and yield one list at a time. Pass a positive integer as the batch size. The final partial batch is kept, and empty input yields no batches.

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

For example, `list(batches(range(5), 2))` returns `[[0, 1], [2, 3], [4]]`. The generator validates the size when iteration begins. Consume batches individually for large inputs to keep the generator's buffer at one batch.

The example runs on Python 3.
