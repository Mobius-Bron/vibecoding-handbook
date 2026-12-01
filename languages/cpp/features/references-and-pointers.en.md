# References and pointers

<!-- id: cpp-references-and-pointers | tags: cpp, references, pointers -->

[简体中文](references-and-pointers.zh-CN.md) · [Back to index](README.md#english)

A function signature can express whether the caller must supply an object. Use `const T&` for read-only access to a required object. A lookup can return a pointer and use `nullptr` to represent a missing result.

```cpp
struct Job;

void PrintSummary(const Job& job);
const Job* FindJob(int id);
```

`PrintSummary` requires a valid `Job`. `FindJob` can return a null pointer, so callers should [check it before use](../coding-guidelines/pointer-null-checks.en.md). Document when the returned pointer becomes invalid.

Applies to C++11 and later. The declarations follow [C++ Core Guidelines F.60](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-ptr-ref).
