# 访问弱对象引用前检查有效性

<!-- id: unreal-weak-object-validity | tags: cpp, unreal, object-lifetime -->

[English](weak-object-validity.en.md) · [返回目录](README.md)

## 规则

缓存 Actor 等 `UObject`，且允许目标被销毁时，可以使用 `TWeakObjectPtr<T>`。在游戏线程中，每次重新使用弱引用时，先调用 `Get()` 并判断结果。对象不可用时，按调用方约定跳过可选操作或报告失败。

## 示例

```cpp
void HideActorIfAvailable(const TWeakObjectPtr<AActor>& target)
{
    if (AActor* actor = target.Get()) {
        actor->SetActorHiddenInGame(true);
    }
}
```

这段函数应从游戏线程调用。横跨帧或延迟执行时，在实际访问对象的地方重新读取弱引用。

适用范围为 Unreal Engine 5。引擎行为已对照 [Epic 对象指针文档](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine)。
