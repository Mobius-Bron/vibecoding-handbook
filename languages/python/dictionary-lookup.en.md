# Dictionary lookups and defaults

<!-- id: python-dictionary-lookup | tags: python, dict, defaults -->

[简体中文](dictionary-lookup.zh-CN.md) · [Back to index](README.md#english)

Use `dict.get(key, default)` when an optional configuration key needs a default. If the key exists, its stored value is returned, including `0` or `None`.

```python
def retry_limit(settings):
    return settings.get("retry_limit", 3)
```

`retry_limit({})` returns `3`, and `retry_limit({"retry_limit": 0})` returns `0`. If an explicit `None` should also use the default, [check for None explicitly](check-none-explicitly.en.md). Behavior was checked against the [Python built-in types reference](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict).
