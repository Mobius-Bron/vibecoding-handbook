# Check whether a Unity object is still available

<!-- id: unity-object-null-checks | tags: csharp, unity, object-lifetime -->

[简体中文](unity-object-null-checks.zh-CN.md) · [Back to index](README.md#english)

## Rule

Before accessing a potentially destroyed `GameObject` or component, use Unity's overloaded `target == null` check. Keep the variable typed as `UnityEngine.Object` or a derived type so Unity's operator is selected. A managed reference can survive destruction of the engine object, and `is null` checks only the managed reference.

## Example

```csharp
static void HideIfAvailable(UnityEngine.GameObject target)
{
    if (target == null)
    {
        return;
    }

    target.SetActive(false);
}
```

This optional hide operation is skipped when the target is absent. If the reference is required, report a configuration or execution error according to the project convention.

Engine behavior was checked against [Unity 6.0's Object equality operator documentation](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/object/op-equality).
