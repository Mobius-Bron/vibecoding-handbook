# Nullable reference types

<!-- id: csharp-nullable-reference-types | tags: csharp, null-safety -->

[简体中文](nullable-reference-types.zh-CN.md) · [Back to index](README.md#english)

With nullable reference analysis enabled, `string?` declares a string that may be absent, and `string` declares one expected to have a value. The compiler uses annotations and control flow to warn about possible null access. This example uses `??` to provide a default for an optional name.

```csharp
#nullable enable

static string DisplayName(string? name)
{
    return name ?? "Unknown";
}
```

This feature is available starting in C# 8. For required inputs, see [Handle nullable references before member access](../coding-guidelines/guard-nullable-references.en.md). Language behavior was checked against [Microsoft's C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types).
