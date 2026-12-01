# 版本化存档

<!-- id: design-versioned-save-state | tags: design-pattern, game, simulation -->

[English](versioned-save-state.en.md) · [返回目录](README.md)

## 适用场景

游戏需要在多个版本间恢复进度，并且运行时对象结构会改变。

## 示例

存档写入格式版本、关卡标识和可恢复的角色数据。加载先选择该版本的读取或迁移逻辑，再从标识重建运行对象。

## 取舍

维护受支持的版本范围，用旧存档样例测试迁移和损坏输入。采用临时文件与平台支持的替换方式，可降低写入中断造成的损失。

参考 [Godot, Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)。
