# 双缓冲

<!-- id: design-double-buffer | tags: design-pattern, game, performance -->

[English](double-buffer.en.md) · [返回目录](README.md)

## 适用场景

读取方应看到完整快照，而写入方正在逐步准备下一份数据。

## 示例

更新线程填充下一帧显示数据，完成后在约定同步点发布缓冲区，渲染继续读取上一份完整数据。

## 取舍

两套缓冲区增加内存。若读取方仍持有旧缓冲区，需要等待、额外缓冲或其他所有权协议。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/double-buffer.markdown)。
