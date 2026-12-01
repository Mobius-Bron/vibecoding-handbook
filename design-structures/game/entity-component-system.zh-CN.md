# 实体组件系统（ECS）

<!-- id: design-entity-component-system | tags: design-pattern, game, composition -->

[English](entity-component-system.en.md) · [返回目录](README.md)

## 适用场景

大量实体需要按具有的组件类型分组处理，逻辑可组织成对数据的批处理。

## 示例

实体保存身份，Position 和 Velocity 组件保存数据，移动系统批量查询同时拥有两者的实体。

## 取舍

系统顺序、结构变更和同步成本要纳入设计。普通组件组合适合无需数据批处理的对象。

相关模式见[组件组合](component.zh-CN.md)、[数据局部性](data-locality.zh-CN.md)。

参考 [Unity Entities, Entity Component System concepts](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html)。
