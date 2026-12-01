# 脏标记

<!-- id: design-dirty-flag | tags: design-pattern, game, performance -->

[English](dirty-flag.en.md) · [返回目录](README.md)

## 适用场景

派生结果计算昂贵，源数据可能多次改变后才有人读取。

## 示例

节点局部变换改变时标记世界变换过期。下一次读取时更新所需结果，并清除标记。

## 取舍

列出所有失效来源并处理层级传播。若每改一次就读一次，标记一般只会增加复杂度。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/dirty-flag.markdown)。
