# 检查 Unity 对象是否仍可用

<!-- id: unity-object-null-checks | tags: csharp, unity, object-lifetime -->

[English](unity-object-null-checks.en.md) · [返回目录](README.md)

## 规则

访问可能已销毁的 `GameObject` 或组件前，使用 Unity 重载的 `target == null` 检查。让变量保留 `UnityEngine.Object` 或其派生类型，确保调用 Unity 的运算符。引擎侧对象销毁后，托管引用可能仍存在，`is null` 则只检查托管引用。

## 示例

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

对象缺失时跳过可选的隐藏操作。如果这个引用在业务上必需，应按项目约定报告配置或执行错误。

引擎行为已对照 [Unity 6.0 的 Object 相等运算符文档](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/object/op-equality)。
