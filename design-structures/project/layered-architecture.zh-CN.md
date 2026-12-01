# 分层架构

<!-- id: design-layered-architecture | tags: design-pattern, project, boundaries -->

[English](layered-architecture.en.md) · [返回目录](README.md)

## 适用场景

项目需要把交互、用例、业务规则和存储职责分开。

## 示例

库存页面请求应用层调整库存，业务层校验数量，数据访问层保存记录。

## 取舍

用依赖规则防止跨层调用和业务规则外漏。简单查询可保留较短路径，避免每层只做转发。

相关模式见[端口与适配器（六边形架构）](ports-and-adapters.zh-CN.md)。

参考 [Martin Fowler, Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/)。
