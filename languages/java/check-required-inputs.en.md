# Validate required arguments at the boundary

<!-- id: java-check-required-inputs | tags: java, parameter-validation, null-safety -->

[简体中文](check-required-inputs.zh-CN.md) · [Back to index](README.md#english)

Validate a potentially null required argument before first use. For internal APIs that require callers to supply a value, `Objects.requireNonNull` throws an immediate `NullPointerException` with the argument name. If absence is allowed, return the documented default or missing result.

```java
import java.util.Objects;

class UserProfile {
    static int nameLength(String name) {
        return Objects.requireNonNull(name, "name").length();
    }
}
```

`nameLength("Ada")` returns `3`, and `nameLength(null)` throws. Behavior was checked against the [Oracle Objects API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Objects.html).
