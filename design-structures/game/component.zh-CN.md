# 组件组合

<!-- id: design-component | tags: design-pattern, game, composition -->

[English](component.en.md) · [返回目录](README.md)

## 适用场景

实体的功能来自可组合能力，继承树会因能力组合变大。

## 示例

把交互、库存和显示拆成组件。门和箱子都能被交互，只有箱子拥有库存组件。

## 取舍

定义组件依赖、初始化顺序和缺失处理。过多隐式通信会让状态和行为难以追踪。

相关模式见[实体组件系统（ECS）](entity-component-system.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/component.markdown)。
