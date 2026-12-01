# 确定性回放

<!-- id: design-deterministic-replay | tags: design-pattern, game, simulation -->

[English](deterministic-replay.en.md) · [返回目录](README.md)

## 适用场景

需要从同一局的输入重现故障，或生成体积较小的过程回放。

## 示例

保存初始快照、随机种子和各模拟步的输入。播放时用相同版本推进模拟，定期对比关键状态摘要。

## 取舍

跨平台、并发与浮点差异都可能破坏一致性。不能保证确定性时，可以按需求保存周期快照或最终结果。

相关模式见[固定时间步](fixed-timestep.zh-CN.md)、[客户端预测与校正](client-side-prediction.zh-CN.md)。

参考 [Glenn Fiedler, Deterministic Lockstep](https://gafferongames.com/post/deterministic_lockstep/)。
