# 字典查找与默认值

<!-- id: python-dictionary-lookup | tags: python, dict, defaults -->

[English](dictionary-lookup.en.md) · [返回目录](README.md)

当配置项可以省略时，用 `dict.get(key, default)` 给缺失的键提供默认值。键已存在时，返回它存储的值，包括 `0` 或 `None`。

```python
def retry_limit(settings):
    return settings.get("retry_limit", 3)
```

`retry_limit({})` 返回 `3`，`retry_limit({"retry_limit": 0})` 返回 `0`。如果显式配置的 `None` 也要使用默认值，可按[显式检查 None](check-none-explicitly.zh-CN.md)处理。行为已对照 [Python 内置类型文档](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)。
