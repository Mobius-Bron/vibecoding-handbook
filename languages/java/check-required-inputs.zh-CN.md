# 在接口边界验证必需参数

<!-- id: java-check-required-inputs | tags: java, parameter-validation, null-safety -->

[English](check-required-inputs.en.md) · [返回目录](README.md)

当方法接收到可能为 `null` 的必需参数时，应在首次使用前验证。对于调用方必须传值的内部接口，可以用 `Objects.requireNonNull`。传入空值会立即抛出带参数名的 `NullPointerException`。如果接口允许参数缺失，按约定返回默认值或缺失结果。

```java
import java.util.Objects;

class UserProfile {
    static int nameLength(String name) {
        return Objects.requireNonNull(name, "name").length();
    }
}
```

`nameLength("Ada")` 返回 `3`，`nameLength(null)` 抛出异常。行为已对照 [Oracle Objects API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Objects.html)。
