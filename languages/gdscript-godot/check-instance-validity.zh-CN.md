# 访问可能已释放的对象前检查有效性

<!-- id: godot-gdscript-check-instance-validity | tags: gdscript, godot, object-lifetime -->

[English](check-instance-validity.en.md) · [返回目录](README.md)

在延迟回调、跨帧处理或 `await` 后访问缓存的引擎对象时，如果对象可能已被释放，应在访问处用 `is_instance_valid()` 检查有效性。实例失效时，根据函数约定跳过可选动作或报告错误。

```gdscript
func hide_if_available(target: CanvasItem) -> void:
    if not is_instance_valid(target):
        return

    target.hide()
```

隐藏操作是可选的，因此目标不可用时直接返回。示例面向 Godot 4，有效性语义已对照 [Godot 全局函数文档](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#class-globalscope-method-is-instance-valid)。
