# RAII and resource lifetime

<!-- id: cpp-raii | tags: cpp, resource-management, ownership -->

[简体中文](raii.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use RAII when resources must be released on normal exit, early return, or exceptions. Give the resource an owning object whose destructor performs cleanup.

## Example

Construct a `std::lock_guard<std::mutex>` before entering a critical section. Its destructor unlocks when the scope ends. File streams and exclusive ownership pointers use the same idea.

## Details

Keep the owner in the smallest scope that needs the resource. Use an owning type that supports moving when ownership must transfer.

Reference [C++ Core Guidelines, R.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii).
