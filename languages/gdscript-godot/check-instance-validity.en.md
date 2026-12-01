# Validate objects that may have been freed

<!-- id: godot-gdscript-check-instance-validity | tags: gdscript, godot, object-lifetime -->

[简体中文](check-instance-validity.zh-CN.md) · [Back to index](README.md#english)

Before accessing a cached engine object in a deferred callback, in a later frame, or after `await`, use `is_instance_valid()` if the object could have been freed. If the instance is invalid, skip the optional action or report an error according to the function's contract.

```gdscript
func hide_if_available(target: CanvasItem) -> void:
    if not is_instance_valid(target):
        return

    target.hide()
```

Hiding is optional here, so the function returns when the target is unavailable. The example targets Godot 4. Validity behavior was checked against the [Godot global-scope reference](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#class-globalscope-method-is-instance-valid).
