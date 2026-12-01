# 类型对象

<!-- id: design-type-object | tags: design-pattern, game, composition -->

[English](type-object.en.md) · [返回目录](README.md)

## 适用场景

玩法变体主要由配置区分，新增类型不应每次都创建一个子类。

## 示例

道具实例引用类型定义，类型包含重量和图标，实例保留数量或耐久度。策划可添加新的类型数据。

## 取舍

类型需要校验和稳定标识。数据只能表达预先定义的变化，新增行为仍可能需要代码。

相关模式见[享元](../software/flyweight.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/type-object.markdown)。
