# 场景栈

<!-- id: design-scene-stack | tags: design-pattern, game, runtime -->

[English](scene-stack.en.md) · [返回目录](README.md)

## 适用场景

暂停、设置或对话框要临时覆盖当前场景，关闭后恢复下层。

## 示例

玩法场景入栈后叠加暂停界面和设置界面。栈顶优先接收输入，弹出时恢复下方场景。

## 取舍

规定哪些层可渲染或更新，以及谁持有资源。两个场景必须同时完整工作时，显式管理并存关系更清楚。

相关模式见[有限状态机](finite-state-machine.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/state.markdown)。
