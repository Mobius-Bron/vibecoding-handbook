# 用 try-with-resources 关闭资源

<!-- id: java-try-with-resources | tags: java, resource-management, autocloseable -->

[English](try-with-resources.en.md) · [返回目录](README.md)

## 适用场景

方法获取实现 `AutoCloseable` 的资源，例如文件读取器，并负责管理其生命周期。

## 示例

用 `try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8))` 建立读取范围，在代码块内逐行读取。退出代码块时自动关闭读取器。

## 要点

这个写法从 Java 7 可用。声明多个资源时按声明的反序关闭。保留读取失败和关闭失败的诊断信息，便于定位问题。

参考 [Oracle, The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)。
