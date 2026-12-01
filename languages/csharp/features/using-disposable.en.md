# Dispose resources with using

<!-- id: csharp-using-disposable | tags: csharp, resource-management, disposal -->

[简体中文](using-disposable.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use this when a method opens a file, creates a stream, or otherwise owns an `IDisposable` resource that needs disposal.

## Example

In C# 8 or later, declare `using var reader = System.IO.File.OpenText(path);` and call `reader.ReadLine()`. The reader is disposed when control leaves the scope, including when reading throws.

## Details

Use a block to shorten the resource lifetime. Dispose objects supplied by callers only when the contract transfers ownership.

Reference [Microsoft Learn, using statement](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).
