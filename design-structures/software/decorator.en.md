# Decorator

<!-- id: design-decorator | tags: design-pattern, software, structural -->

[简体中文](decorator.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when behavior must be stacked while callers keep the same interface.

## Example

Wrap a document reader with timing and then caching. Each wrapper implements the reader interface and delegates to the inner layer.

## Trade-offs

Wrapper order affects behavior. Timing inside and outside the cache measures different work.

Related patterns include [Proxy](proxy.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
