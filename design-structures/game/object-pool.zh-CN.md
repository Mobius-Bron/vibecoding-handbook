# 对象池

<!-- id: design-object-pool | tags: design-pattern, game, performance -->

[English](object-pool.en.md) · [返回目录](README.md)

## 适用场景

短生命周期对象被频繁创建，且实测分配或初始化导致帧时间抖动。

## 示例

从池中借用提示数字或粒子发射器，播放完归还。归还时清理上一次的状态和订阅。

## 取舍

设定容量、耗尽策略和归还规则。池长期占内存，复用对象时遗漏清理会产生难复现的问题。

相关模式见[享元](../software/flyweight.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/object-pool.markdown)。
