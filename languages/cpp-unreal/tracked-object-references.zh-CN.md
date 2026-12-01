# 用 TObjectPtr 保存跟踪引用

<!-- id: unreal-tracked-object-references | tags: cpp, unreal, garbage-collection, ownership -->

[English](tracked-object-references.en.md) · [返回目录](README.md)

## 适用场景

在 Unreal Engine 5 的 `UObject` 成员中长期持有另一个引擎对象，并希望垃圾回收追踪这条引用。

## 示例

相机管理对象可将目标声明为 `UPROPERTY() TObjectPtr<AActor> FocusTarget = nullptr;`。设置目标之后，这条成员引用可被垃圾回收系统追踪。

## 要点

引用可以为空。对象被显式销毁等情形仍要依照调用场景检查有效性。对允许随时消失的非持有缓存，可使用弱引用。

相关写法见[弱对象引用的有效性检查](weak-object-validity.zh-CN.md)。

参考 [Epic Games, Object Pointers](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine)。
