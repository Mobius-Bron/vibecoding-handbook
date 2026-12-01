# 解释器

<!-- id: design-interpreter | tags: design-pattern, software, behavioral -->

[English](interpreter.en.md) · [返回目录](README.md)

## 适用场景

业务规则可以用一个规模较小、语法相对稳定的语言表达。

## 示例

标签筛选把 AND、OR 和单个标签解析成树，再逐节点计算某个记录是否匹配。

## 取舍

先定义语法、错误与复杂度限制。语法增长后，使用成熟解析工具通常更容易维护。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
