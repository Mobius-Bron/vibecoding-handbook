# 静态类型与类型推断

<!-- id: godot-gdscript-static-typing | tags: gdscript, godot, types -->

[English](static-typing.en.md) · [返回目录](README.md)

在函数参数后用 `: 类型` 标明输入类型，用 `-> 类型` 标明返回类型。局部变量用 `:=` 从初始表达式推断类型。例子中的 `remaining` 会被推断为 `int`。

```gdscript
func damage_after_armor(damage: int, armor: int) -> int:
    var remaining := damage - armor
    return maxi(remaining, 0)
```

`damage_after_armor(8, 3)` 返回 `5`，`damage_after_armor(3, 8)` 返回 `0`。示例面向 Godot 4，类型行为已对照 [Godot GDScript 静态类型文档](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html)。
