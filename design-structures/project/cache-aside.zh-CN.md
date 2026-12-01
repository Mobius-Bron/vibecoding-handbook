# 旁路缓存

<!-- id: design-cache-aside | tags: design-pattern, project, data -->

[English](cache-aside.en.md) · [返回目录](README.md)

## 适用场景

读取频繁且允许短时间数据滞后，同时希望减少存储压力。

## 示例

读取课程介绍时先查缓存。未命中则查数据库并写回缓存，更新后删除对应缓存键。

## 取舍

缓存有过期、并发回填和击穿风险。为可见性要求设定过期策略，对热门键考虑合并回源。

参考 [Microsoft Azure, Cache-Aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)。
