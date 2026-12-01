# 责任链

<!-- id: design-chain-of-responsibility | tags: design-pattern, software, behavioral -->

[English](chain-of-responsibility.en.md) · [返回目录](README.md)

## 适用场景

请求可以由一系列候选处理器按顺序判断是否接手。

## 示例

导入文件依次询问 CSV、JSON 和文本处理器。首个识别格式的处理器接手，全部拒绝时返回不支持。

## 取舍

确保优先级稳定且有明确的终止结果。重叠匹配条件需要单独测试。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
