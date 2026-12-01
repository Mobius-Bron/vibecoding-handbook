# 用 using 管理可释放对象

<!-- id: csharp-using-disposable | tags: csharp, resource-management, disposal -->

[English](using-disposable.en.md) · [返回目录](README.md)

## 适用场景

方法自己打开文件、创建流或持有其他 `IDisposable` 资源，使用结束后需要调用 `Dispose`。

## 示例

在 C# 8 及以上，可以在方法内写 `using var reader = System.IO.File.OpenText(path);`。随后调用 `reader.ReadLine()`。即使读取抛出异常，控制流离开作用域时也会释放读取器。

## 要点

使用块形式可以缩短资源生命周期。对调用方拥有的对象，只有接口明确转移了所有权才负责释放。

参考 [Microsoft Learn, using statement](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using)。
