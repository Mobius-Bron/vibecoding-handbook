# Represent optional results with Optional

<!-- id: java-optional-results | tags: java, optional, null-safety -->

[简体中文](optional-results.zh-CN.md) · [Back to index](README.md#english)

A lookup can return `Optional<T>` when absence is a valid outcome. Return an instance containing the value when present and `Optional.empty()` when absent. In this example, `ofNullable` turns a `null` result into an empty `Optional`.

```java
import java.util.Map;
import java.util.Optional;

class UserAliases {
    static Optional<String> findAlias(Map<Integer, String> aliases, int userId) {
        return Optional.ofNullable(aliases.get(userId));
    }
}
```

Callers can use `findAlias(aliases, id).orElse("Guest")` to provide a fallback. The method requires `aliases` itself to be present.

Applies to Java 8 and later. Behavior was checked against the [Oracle Optional API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html).
