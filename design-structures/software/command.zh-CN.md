# 命令

<!-- id: design-command | tags: design-pattern, software, behavioral -->

[English](command.en.md) · [返回目录](README.md)

## 适用场景

需要把请求表示成能传递、排队或记录的对象。

## 示例

画板将移动图形表示为包含对象、起点和终点的命令。快捷键和菜单都能触发它。

## 取舍

撤销和重放需要保存足够信息，并考虑命令执行后对象已修改或删除的情况。

相关模式见[输入动作映射](../game/input-action-mapping.zh-CN.md)、[备忘录](memento.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
