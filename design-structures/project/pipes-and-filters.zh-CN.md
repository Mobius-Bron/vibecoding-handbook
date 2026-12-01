# 管道与过滤器

<!-- id: design-pipes-and-filters | tags: design-pattern, project, integration -->

[English](pipes-and-filters.en.md) · [返回目录](README.md)

## 适用场景

数据转换由多个顺序步骤组成，且各步骤可以独立替换或复用。

## 示例

导入管道依次解析行、标准化字段、验证和写入。每阶段遵守固定的输入输出形状。

## 取舍

明确错误传播和数据量变化时的背压。数据需多次重组时，拆分阶段也会增加复制和调度开销。

参考 [Microsoft Azure, Pipes and Filters](https://learn.microsoft.com/en-us/azure/architecture/patterns/pipes-and-filters)。
