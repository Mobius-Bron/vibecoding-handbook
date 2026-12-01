# Close resources with try-with-resources

<!-- id: java-try-with-resources | tags: java, resource-management, autocloseable -->

[简体中文](try-with-resources.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use this when a method acquires and owns an `AutoCloseable` resource such as a file reader.

## Example

Use `try (BufferedReader reader = Files.newBufferedReader(path, StandardCharsets.UTF_8))` to scope the reader and process lines inside the block. The reader closes when the block exits.

## Details

This syntax is available in Java 7 and later. Multiple resources close in reverse declaration order. Preserve diagnostic information about read and close failures.

Reference [Oracle, The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html).
