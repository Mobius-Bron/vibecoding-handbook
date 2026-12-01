# 显式检查 None

<!-- id: python-check-none-explicitly | tags: python, none, defaults -->

[English](check-none-explicitly.en.md) · [返回目录](README.md)

当 `None` 表示缺失且 `0`、`False` 或空集合可能有业务含义时，用 `is None` 判断。例子把缺失的重试上限设为三次，同时保留调用者传入的零次重试。

```python
def effective_retry_limit(limit):
    if limit is None:
        return 3
    return limit
```

`effective_retry_limit(None)` 返回 `3`，`effective_retry_limit(0)` 返回 `0`。如果业务上必须传值，应在这个分支报告明确的参数错误。规则已对照 [PEP 8](https://peps.python.org/pep-0008/#programming-recommendations)。
