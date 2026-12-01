# Store tracked references with TObjectPtr

<!-- id: unreal-tracked-object-references | tags: cpp, unreal, garbage-collection, ownership -->

[简体中文](tracked-object-references.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use this when a `UObject` member in Unreal Engine 5 holds another engine object and garbage collection needs to trace the reference.

## Example

A camera manager can declare `UPROPERTY() TObjectPtr<AActor> FocusTarget = nullptr;`. Once assigned, the member reference is visible to garbage collection.

## Details

The reference may be empty. Explicit object destruction can still require a validity check at use. Use a weak pointer for a non-owning cache whose target may disappear.

Related guidance covers [validating weak object references](weak-object-validity.en.md).

Reference [Epic Games, Object Pointers](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine).
