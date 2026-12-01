# Check pointers before dereferencing

<!-- id: cpp-pointer-null-checks | tags: cpp, null-safety -->

[简体中文](pointer-null-checks.zh-CN.md) · [Back to index](README.md#english)

## Rule

Before using `*ptr` or `ptr->member`, establish that the pointer is non-null. If the path to the dereference provides no such guarantee, add a check before access. Pay particular attention to lookup results, optional parameters, and pointers passed to callbacks.

Handle a null value according to the function's contract by returning a failure result, using a defined default, or skipping an optional operation. For a required object, validate the input at the boundary and use a [reference to express the requirement](../features/references-and-pointers.en.md).

## Example

```cpp
bool TryResetRetries(int* retries)
{
    if (retries == nullptr) {
        return false;
    }

    *retries = 0;
    return true;
}
```

Passing `nullptr` returns `false`. Passing a valid pointer resets the counter. When a pointer could dangle, also ensure the object stays alive through the access.

Applies to C++11 and later. The rule follows [C++ Core Guidelines F.23](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-nullptr).
