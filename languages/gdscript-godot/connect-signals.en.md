# Connect nodes with signals

<!-- id: godot-gdscript-connect-signals | tags: gdscript, godot, signals -->

[简体中文](connect-signals.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use a signal when one node reports a change, such as a button press, and does not need to own what happens next.

## Example

In a Godot 4 settings panel, call `apply_button.pressed.connect(_on_apply_pressed)` in `_ready()`. The button emits the signal and the handler validates and saves settings.

## Details

Connect once node references are initialized. If runtime setup rebinds or replaces targets, define connection and disconnection timing and prevent duplicate bindings.

See the [Observer pattern](../../design-structures/software/observer.en.md) for the general collaboration structure.

Reference [Godot, Using signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html).
