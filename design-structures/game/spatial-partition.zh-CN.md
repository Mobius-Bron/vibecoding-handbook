# 空间划分

<!-- id: design-spatial-partition | tags: design-pattern, game, performance -->

[English](spatial-partition.en.md) · [返回目录](README.md)

## 适用场景

附近对象查询开销高，逐个遍历全部实体已经成为瓶颈。

## 示例

把可交互物件按网格分区。查询时只检查覆盖搜索范围的格子，再做准确距离判断。

## 取舍

对象移动要更新索引。根据分布与查询范围选择格子大小或树结构，衡量查询与维护成本。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/spatial-partition.markdown)。
