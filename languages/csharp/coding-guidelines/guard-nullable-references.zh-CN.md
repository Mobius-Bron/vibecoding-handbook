# 访问成员前处理可空引用

<!-- id: csharp-guard-nullable-references | tags: csharp, null-safety -->

[English](guard-nullable-references.en.md) · [返回目录](README.md)

## 规则

访问可能为空的普通 C# 引用前，先明确缺失是不是允许的。可选输入可以返回默认值或跳过操作。必需输入在接收可空值的边界处验证，并以调用方约定的方式报告错误；下例对缺失的必需参数抛出异常。`!` 只改变编译器的诊断，它不会在运行时判空。

## 示例

```csharp
#nullable enable

static int GetNameLength(string? name)
{
    if (name is null)
    {
        throw new System.ArgumentNullException(nameof(name));
    }

    return name.Length;
}
```

示例使用 C# 8 或更高版本。Unity 引擎对象另有[有效性规则](../../csharp-unity/unity-object-null-checks.zh-CN.md)。语言行为已对照 [Microsoft C# 文档](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)。
