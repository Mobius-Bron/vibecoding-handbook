# Static typing and type inference

<!-- id: godot-gdscript-static-typing | tags: gdscript, godot, types -->

[简体中文](static-typing.zh-CN.md) · [Back to index](README.md#english)

Annotate function parameters with `: Type` and return values with `-> Type`. Use `:=` to infer a local variable's type from its initializer. Here, `remaining` is inferred as an `int`.

```gdscript
func damage_after_armor(damage: int, armor: int) -> int:
    var remaining := damage - armor
    return maxi(remaining, 0)
```

`damage_after_armor(8, 3)` returns `5`, and `damage_after_armor(3, 8)` returns `0`. The example targets Godot 4. Typing behavior was checked against the [Godot GDScript static typing guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html).
