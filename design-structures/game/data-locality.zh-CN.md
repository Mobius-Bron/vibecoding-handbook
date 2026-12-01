# 数据局部性

<!-- id: design-data-locality | tags: design-pattern, game, performance -->

[English](data-locality.en.md) · [返回目录](README.md)

## 适用场景

性能分析显示热点循环常因访问分散的数据等待内存。

## 示例

把频繁更新的粒子位置集中存储，绘制标识等低频数据放入其他数组，使位置更新批量顺序读取。

## 取舍

布局应匹配最常见的访问模式。拆分结构会增加索引同步和维护成本，改动前后应比较测量。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/data-locality.markdown)。
