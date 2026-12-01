# 备忘录

<!-- id: design-memento | tags: design-pattern, software, behavioral -->

[English](memento.en.md) · [返回目录](README.md)

## 适用场景

对象需要恢复到某个旧状态，同时由对象控制快照数据的结构。

## 示例

编辑器保存文档内容与选区快照。撤销历史只持有快照，由文档负责恢复。

## 取舍

快照有空间和复制成本。大对象可考虑差异记录，并明确文件等外部副作用如何处理。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
