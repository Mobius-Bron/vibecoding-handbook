# Deduplicate in first-seen order

<!-- id: recipe-stable-deduplication | tags: python, collections, deduplication -->

[简体中文](stable-deduplication.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Read an iterable of hashable values and keep each value's first occurrence in input order.

## Example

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

`unique_in_order(["b", "a", "b", "c"])` returns `["b", "a", "c"]`. Empty input returns an empty list.

## Details

The set and output list grow with the number of distinct values. For unhashable objects such as dictionaries, choose a hashable business key and deduplicate by that key.
