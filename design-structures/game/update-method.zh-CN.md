# 更新方法

<!-- id: design-update-method | tags: design-pattern, game, runtime -->

[English](update-method.en.md) · [返回目录](README.md)

## 适用场景

场景内的多个对象需要逐帧或按模拟步执行独立行为。

## 示例

统一更新器在每步调用移动平台和动画对象的 update。对象移除先记入列表，遍历结束后执行。

## 取舍

明确更新顺序、增删时间和休眠策略。大量同类数据的热点路径可以交给批处理系统。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/update-method.markdown)。
