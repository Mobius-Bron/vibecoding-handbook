# 用信号组织节点协作

<!-- id: godot-gdscript-connect-signals | tags: gdscript, godot, signals -->

[English](connect-signals.en.md) · [返回目录](README.md)

## 适用场景

一个节点要通知另一节点发生了变化，例如按键或状态更新，且发出方无需决定后续动作。

## 示例

Godot 4 的设置面板可以在 `_ready()` 中调用 `apply_button.pressed.connect(_on_apply_pressed)`。按钮负责发信号，处理函数负责校验并保存设置。

## 要点

在已经初始化节点引用后连接信号。运行时反复绑定或更换目标时，要明确何时连接、断开和避免重复绑定。

通用协作方式见[观察者模式](../../design-structures/software/observer.zh-CN.md)。

参考 [Godot, Using signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)。
