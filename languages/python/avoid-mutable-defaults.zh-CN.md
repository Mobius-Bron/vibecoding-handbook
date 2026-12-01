# 避免可变的参数默认值

<!-- id: python-avoid-mutable-defaults | tags: python, defaults, mutability -->

[English](avoid-mutable-defaults.en.md) · [返回目录](README.md)

## 适用场景

默认参数在函数定义时求值。函数如果会修改列表、字典或集合，就为每次缺省调用创建新对象。

## 示例

此函数用 `None` 表示缺省输入。传入已有列表时也创建一个副本，避免修改调用方的数据。

```python
def with_tag(tag, tags=None):
    result = [] if tags is None else list(tags)
    result.append(tag)
    return result
```

## 要点

连续调用 `with_tag("a")` 和 `with_tag("b")` 应分别得到 `["a"]` 和 `["b"]`。如果 `None` 本身有业务含义，可以定义专用的缺省标记。

参考 [Python tutorial, Default Argument Values](https://docs.python.org/3/tutorial/controlflow.html#default-argument-values)。
