# 固定时间步

<!-- id: design-fixed-timestep | tags: design-pattern, game, runtime -->

[English](fixed-timestep.en.md) · [返回目录](README.md)

## 适用场景

物理或其他模拟需要稳定的步长，而画面刷新随设备变化。

## 示例

累计每帧经过的时间，用固定步长消耗积累量，每帧可运行零步或多步，再根据剩余量插值渲染。

## 取舍

为追帧步数设上限并定义超限行为。固定步长有利于重复播放，但还需控制输入、随机数和系统执行顺序。

相关模式见[游戏循环](game-loop.zh-CN.md)、[确定性回放](deterministic-replay.zh-CN.md)。

参考 [Glenn Fiedler, Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/)。
