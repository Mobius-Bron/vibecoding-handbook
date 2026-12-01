# 外观

<!-- id: design-facade | tags: design-pattern, software, structural -->

[English](facade.en.md) · [返回目录](README.md)

## 适用场景

一个常用用例需要调用多个子系统，调用方想使用一个稳定入口。

## 示例

发布文档入口协调校验、生成预览和上传。预览工具仍可单独调用渲染器。

## 取舍

外观应以用例为边界。把所有子系统能力持续塞进同一入口会形成大而难拆的接口。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
