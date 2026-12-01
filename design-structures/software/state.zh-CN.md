# 状态

<!-- id: design-state | tags: design-pattern, software, behavioral -->

[English](state.en.md) · [返回目录](README.md)

## 适用场景

同一个对象的合法操作和行为会随当前状态变化。

## 示例

上传任务在等待、上传和完成状态下分别响应取消。进入新状态时统一执行状态转换动作。

## 取舍

适合各状态都有独立行为的场景。只需要校验少量转换时，枚举和转换表可能就够用。

相关模式见[有限状态机](../game/finite-state-machine.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
