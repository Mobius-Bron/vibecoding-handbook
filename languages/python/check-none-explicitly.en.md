# Check for None explicitly

<!-- id: python-check-none-explicitly | tags: python, none, defaults -->

[简体中文](check-none-explicitly.zh-CN.md) · [Back to index](README.md#english)

Use `is None` when `None` means missing and `0`, `False`, or an empty collection can carry meaning. In this example, an omitted retry limit defaults to three and an explicit zero disables retries.

```python
def effective_retry_limit(limit):
    if limit is None:
        return 3
    return limit
```

`effective_retry_limit(None)` returns `3`, and `effective_retry_limit(0)` returns `0`. If the value is required, use this branch to report a clear argument error. The rule was checked against [PEP 8](https://peps.python.org/pep-0008/#programming-recommendations).
