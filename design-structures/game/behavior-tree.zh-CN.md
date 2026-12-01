# 行为树

<!-- id: design-behavior-tree | tags: design-pattern, game, interaction -->

[English](behavior-tree.en.md) · [返回目录](README.md)

## 适用场景

NPC 决策要组合多项可重复的条件和动作，并支持执行过程跨帧持续。

## 示例

守卫优先检查是否需要返回岗位，其次尝试调查异常，没有任务时巡逻。组合节点按约定选取或依次执行子节点。

## 取舍

约定成功、失败、运行中与中止的语义，处理异步动作清理。少数简单状态的 NPC 可以用有限状态机。

相关模式见[有限状态机](finite-state-machine.zh-CN.md)。

参考 [Epic Games, Behavior Tree Overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview)。
