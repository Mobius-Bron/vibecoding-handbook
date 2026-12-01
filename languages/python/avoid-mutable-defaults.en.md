# Avoid mutable parameter defaults

<!-- id: python-avoid-mutable-defaults | tags: python, defaults, mutability -->

[简体中文](avoid-mutable-defaults.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Default arguments are evaluated at function definition. If the function mutates a list, dict, or set, create a new object for each call that omits it.

## Example

This function uses `None` for an omitted input. It also copies a supplied list so the caller's data stays intact.

```python
def with_tag(tag, tags=None):
    result = [] if tags is None else list(tags)
    result.append(tag)
    return result
```

## Details

Consecutive calls to `with_tag("a")` and `with_tag("b")` should return `["a"]` and `["b"]` respectively. Use a dedicated sentinel when `None` has its own meaning.

Reference [Python tutorial, Default Argument Values](https://docs.python.org/3/tutorial/controlflow.html#default-argument-values).
