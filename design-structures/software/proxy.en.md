# Proxy

<!-- id: design-proxy | tags: design-pattern, software, structural -->

[简体中文](proxy.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when callers need the target interface with controlled access, lazy loading, or remote communication.

## Example

An image proxy exposes dimensions and loads the bitmap on first draw.

## Trade-offs

Despite the shared interface, latency, failure, and side effects can differ. Document those semantics in the contract.

Related patterns include [Decorator](decorator.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
