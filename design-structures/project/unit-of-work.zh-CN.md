# 工作单元

<!-- id: design-unit-of-work | tags: design-pattern, project, data -->

[English](unit-of-work.en.md) · [返回目录](README.md)

## 适用场景

一次业务操作产生多处数据变更，需要统一协调保存。

## 示例

确认预约时更新预约状态并写入变更记录。工作单元跟踪改动并在同一事务提交。

## 取舍

明确提交、回滚和并发冲突的归属。数据库事务无法自动撤销已经发生的外部调用。

参考 [Martin Fowler, Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html)。
