# C++ 工程规范

- 教学示例尽量完整、可编译、可直接运行。
- 每个文件显式包含自己用到的头文件。例如，使用 `std::vector` 时包含 `<vector>`，使用 `std::midpoint` 时包含 `<numeric>`。
- 需要原地构造元素时可以用 `emplace_back` 或 `emplace`。
- 格式化和输出优先用 `std::format`、`std::print`、`std::println`。
- 处理时间优先用 `std::chrono`，操作文件系统优先用 `std::filesystem`。

## 并发与外部接口

- 线程优先用 `std::jthread` 和 `std::stop_token`。有明确技术理由时可以用 `std::thread`，必要时说明原因。
- 锁交给 `std::scoped_lock`、`std::unique_lock` 等 RAII 对象管理，避免手动配对 `lock` 和 `unlock`。
- 调用 SQLite、hiredis、POSIX 等 C 接口时，在边界用 RAII 和类型安全的封装管理资源。用 `T**` 输出参数初始化智能指针时优先用 `std::out_ptr`，需要同时传入旧指针并接收新指针时考虑 `std::inout_ptr`。
