# 输入动作映射

<!-- id: design-input-action-mapping | tags: design-pattern, game, interaction -->

[English](input-action-mapping.en.md) · [返回目录](README.md)

## 适用场景

需要支持多输入设备、按键重绑或不同交互上下文。

## 示例

键盘、手柄和触屏映射到跳跃或确认等动作，玩法只消费动作。菜单激活时改用菜单的动作映射。

## 取舍

统一定义按下、释放、持续和模拟步缓冲的语义。优先级规则应覆盖菜单与玩法重叠输入。

相关模式见[命令](../software/command.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/command.markdown)。
