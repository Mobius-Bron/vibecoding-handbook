# 有限状态机

<!-- id: design-finite-state-machine | tags: design-pattern, game, interaction -->

[English](finite-state-machine.en.md) · [返回目录](README.md)

## 适用场景

实体行为有明确的状态和转换，例如站立、跑动和跳跃。

## 示例

角色收到跳跃输入且位于地面时进入跳跃，落地时回到站立或跑动。入口和退出动作随转换执行。

## 取舍

状态间的组合容易膨胀。独立维度可分开建模，重复转换可用分层状态组织。

相关模式见[状态](../software/state.zh-CN.md)、[行为树](behavior-tree.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/state.markdown)。
