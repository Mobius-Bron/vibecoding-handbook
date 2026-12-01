# Validate weak object references before use

<!-- id: unreal-weak-object-validity | tags: cpp, unreal, object-lifetime -->

[简体中文](weak-object-validity.zh-CN.md) · [Back to index](README.md#english)

## Rule

Use `TWeakObjectPtr<T>` to cache an Actor or other `UObject` that may be destroyed. On the game thread, resolve the weak pointer with `Get()` and check the result each time you use it. If the target is unavailable, skip the optional operation or report failure according to the caller's contract.

## Example

```cpp
void HideActorIfAvailable(const TWeakObjectPtr<AActor>& target)
{
    if (AActor* actor = target.Get()) {
        actor->SetActorHiddenInGame(true);
    }
}
```

Call this function on the game thread. When access is deferred or spans frames, resolve the weak reference again where the object is accessed.

Applies to Unreal Engine 5. Engine behavior was checked against [Epic's object pointer documentation](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine).
