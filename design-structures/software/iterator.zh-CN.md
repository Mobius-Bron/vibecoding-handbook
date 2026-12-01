# 迭代器

<!-- id: design-iterator | tags: design-pattern, software, behavioral -->

[English](iterator.en.md) · [返回目录](README.md)

## 适用场景

调用者需要顺序遍历元素，并希望集合隐藏存储细节。

## 示例

搜索结果按页拉取，迭代器向调用方逐个产出记录。只遍历前几条时，后续分页不会请求。

## 取舍

明确迭代期间修改数据的行为，以及是否有网络调用和异常。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
