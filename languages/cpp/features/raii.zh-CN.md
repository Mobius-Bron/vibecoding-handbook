# RAII 与资源生命周期

<!-- id: cpp-raii | tags: cpp, resource-management, ownership -->

[English](raii.en.md) · [返回目录](README.md)

## 适用场景

获取的资源必须在正常退出、提前返回或异常时释放。让对象持有资源，并让对象的析构完成清理。

## 示例

进入临界区时构造 `std::lock_guard<std::mutex>`。保护区离开作用域时，锁守卫析构并解锁。文件流和独占所有权指针也用相同思路。

## 要点

把对象的作用域缩到真正需要资源的范围。需要转移所有权时，使用能表达移动或转移的资源类型。

参考 [C++ Core Guidelines, R.1](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rr-raii)。
