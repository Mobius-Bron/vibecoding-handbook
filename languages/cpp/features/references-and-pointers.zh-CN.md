# 引用与指针

<!-- id: cpp-references-and-pointers | tags: cpp, references, pointers -->

[English](references-and-pointers.en.md) · [返回目录](README.md)

函数签名可以表达调用方是否必须提供对象。只读访问必需对象时，可以用 `const T&`。查找不到对象是有效结果时，可以用指针返回，并约定 `nullptr` 表示没有结果。

```cpp
struct Job;

void PrintSummary(const Job& job);
const Job* FindJob(int id);
```

`PrintSummary` 要求传入一个有效的 `Job`。`FindJob` 可以返回空指针，调用方应[判空后再访问](../coding-guidelines/pointer-null-checks.zh-CN.md)。接口还应说明返回的指针在什么时候会失效。

适用 C++11 及以上。示例为接口声明，依据 [C++ Core Guidelines F.60](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-ptr-ref)。
