# Unreal C++

[简体中文](#简体中文) · [English](#english)

## 简体中文

[返回上一级](../README.md)

收录依赖 Unreal Engine API 和对象生命周期的 C++ 写法。

### 目录

- [访问弱对象引用前检查有效性](weak-object-validity.zh-CN.md) — 在游戏线程中读取可能已销毁的 Actor。
- [用 TObjectPtr 保存跟踪引用](tracked-object-references.zh-CN.md) — 在 UObject 中声明需要垃圾回收跟踪的成员引用。

## English

[Back to parent](../README.md#english)

C++ practices specific to Unreal Engine APIs and object lifetimes.

### Contents

- [Validate weak object references before use](weak-object-validity.en.md) — Access an Actor that may have been destroyed, on the game thread.
- [Store tracked references with TObjectPtr](tracked-object-references.en.md) — Declare member references that garbage collection needs to trace.
