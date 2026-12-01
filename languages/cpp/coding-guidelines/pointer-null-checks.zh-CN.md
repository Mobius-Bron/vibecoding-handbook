# 指针解引用前判空

<!-- id: cpp-pointer-null-checks | tags: cpp, null-safety -->

[English](pointer-null-checks.en.md) · [返回目录](README.md)

## 规则

使用 `*ptr` 或 `ptr->member` 之前，必须确认指针非空。如果调用路径没有建立非空保证，就在访问前判空。优先检查查找结果、可选参数和回调传入的指针。

空值处理要符合函数约定，例如返回失败状态、采用有定义的默认行为，或跳过可选操作。接口要求调用者提供对象时，可以在入口验证后，使用[引用表达必需对象](../features/references-and-pointers.zh-CN.md)。

## 示例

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

传入 `nullptr` 时返回 `false`。传入有效指针时重置计数。指针可能悬空时，还必须保证所指对象在访问期间存活。

适用 C++11 及以上。规则依据 [C++ Core Guidelines F.23](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-nullptr)。
