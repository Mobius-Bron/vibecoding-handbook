# 享元

<!-- id: design-flyweight | tags: design-pattern, software, structural -->

[English](flyweight.en.md) · [返回目录](README.md)

## 适用场景

大量对象重复持有同一份只读数据，占用的内存可以通过共享降低。

## 示例

地图格子共享地形材质定义，每个格子只保留自己的位置和朝向。

## 取舍

保证共享数据不可变，并衡量查找和间接访问的成本。对象少时额外的管理可能抵消收益。

相关模式见[类型对象](../game/type-object.zh-CN.md)、[对象池](../game/object-pool.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
