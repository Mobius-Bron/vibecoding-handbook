# Prototype

<!-- id: design-prototype | tags: design-pattern, software, creational -->

[简体中文](prototype.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when objects are expensive to configure and often start from an existing configuration.

## Example

Clone a notification rule template and change its threshold. Copy the mutable conditions per instance and share read-only dictionaries.

## Trade-offs

Define copy depth, identity, and external resource handling. Objects holding connections or threads can retain unintended shared references.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
