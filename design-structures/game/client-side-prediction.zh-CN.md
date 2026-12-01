# 客户端预测与校正

<!-- id: design-client-side-prediction | tags: design-pattern, game, simulation -->

[English](client-side-prediction.en.md) · [返回目录](README.md)

## 适用场景

联网游戏需要及时响应本地输入，同时由服务器维护权威状态。

## 示例

客户端立即预测移动并记录未确认输入。服务器回传状态和已处理序号后，客户端从权威状态重放剩余输入。

## 取舍

预测失配会导致画面跳变，需要平滑显示并区分预测与权威数据。先验证输入序号、延迟和乱序处理。

相关模式见[固定时间步](fixed-timestep.zh-CN.md)、[确定性回放](deterministic-replay.zh-CN.md)。

参考 [Glenn Fiedler, Game Networking](https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/)。
