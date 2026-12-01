# Handle nullable references before member access

<!-- id: csharp-guard-nullable-references | tags: csharp, null-safety -->

[简体中文](guard-nullable-references.zh-CN.md) · [Back to index](README.md#english)

## Rule

Before accessing a member on a potentially null C# reference, decide whether absence is valid. For optional inputs, use a defined default or skip the operation. For required inputs, validate at the boundary where a nullable value enters and report failure according to the caller's contract. The example throws for a missing required argument. The `!` operator affects compiler diagnostics and performs no runtime check.

## Example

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

The example uses C# 8 or later. Unity engine objects have a [separate validity rule](../../csharp-unity/unity-object-null-checks.en.md). Language behavior was checked against [Microsoft's C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types).
