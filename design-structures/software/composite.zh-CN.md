# 组合

<!-- id: design-composite | tags: design-pattern, software, structural -->

[English](composite.en.md) · [返回目录](README.md)

## 适用场景

对象和对象组构成树，调用者需要统一处理叶子与子树。

## 示例

文件和文件夹都提供 size。单文件返回自身大小，文件夹汇总子项。

## 取舍

共同接口会限制能对所有节点做什么。若组允许引用其他节点，要明确是否允许环。

相关模式见[访问者](visitor.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
