# 可空引用类型

<!-- id: csharp-nullable-reference-types | tags: csharp, null-safety -->

[English](nullable-reference-types.en.md) · [返回目录](README.md)

启用可空引用分析时，`string?` 表达允许缺失的字符串，`string` 表达应当有值的字符串。编译器根据这些注解和控制流提示潜在的空值访问。示例用 `??` 给可选名称提供默认值。

```csharp
#nullable enable

static string DisplayName(string? name)
{
    return name ?? "Unknown";
}
```

这个特性从 C# 8 开始可用。必需输入的检查方法见[访问成员前处理可空引用](../coding-guidelines/guard-nullable-references.zh-CN.md)。语言行为已对照 [Microsoft C# 文档](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)。
