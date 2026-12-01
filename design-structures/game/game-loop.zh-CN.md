# 游戏循环

<!-- id: design-game-loop | tags: design-pattern, game, runtime -->

[English](game-loop.en.md) · [返回目录](README.md)

## 适用场景

游戏需要持续处理输入、推进模拟和显示，即使玩家暂时没有操作。

## 示例

框架每轮采样输入，推进角色与场景，再提交可见状态。窗口关闭、暂停和退出由明确入口控制。

## 取舍

依托引擎时使用它既有的生命周期回调。协调模拟与渲染的频率，并定义过载时采取的处理方式。

相关模式见[固定时间步](fixed-timestep.zh-CN.md)、[更新方法](update-method.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/game-loop.markdown)。
