# 用 Optional 表达可缺失的结果

<!-- id: java-optional-results | tags: java, optional, null-safety -->

[English](optional-results.en.md) · [返回目录](README.md)

查找方法允许没有结果时，可以返回 `Optional<T>`。有值时返回包含该值的实例，没有值时返回 `Optional.empty()`。例子中的 `ofNullable` 会把 `null` 转成空的 `Optional`。

```java
import java.util.Map;
import java.util.Optional;

class UserAliases {
    static Optional<String> findAlias(Map<Integer, String> aliases, int userId) {
        return Optional.ofNullable(aliases.get(userId));
    }
}
```

调用者可以用 `findAlias(aliases, id).orElse("Guest")` 为缺失结果提供默认值。这个方法要求 `aliases` 本身存在。

适用 Java 8 及以上。行为已对照 [Oracle Optional API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html)。
