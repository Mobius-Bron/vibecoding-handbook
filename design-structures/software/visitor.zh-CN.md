# 访问者

<!-- id: design-visitor | tags: design-pattern, software, behavioral -->

[English](visitor.en.md) · [返回目录](README.md)

## 适用场景

对象结构的类型相对稳定，需要经常为各类型增加新操作。

## 示例

同一棵文档树可接收校验访问者或导出访问者。各节点把自己交给对应的访问方法。

## 取舍

新增操作集中在访问者实现。新增节点类型通常需要同步调整多个访问者。

相关模式见[组合](composite.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
