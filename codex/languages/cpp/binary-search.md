# C++ 二分查找规范

- 标准库能够满足需求时，优先使用 `std::ranges::lower_bound`、`std::ranges::upper_bound`、`std::ranges::binary_search` 等接口。
- 手写整数二分时，使用 [C++ 片段](../../../vscode/.vscode/template_cpp.code-snippets) 中的 `binaryfind`。用 `check` 表示判定条件，搜索开区间 `(lo, hi)`。
- 循环条件统一使用 `while (lo + 1 < hi)`。
- 手写二分统一用 `auto mid = std::midpoint(lo, hi);` 计算中点。头文件遵循 [C++ 头文件约定](../cpp.md#头文件)。
- 每次将一侧边界更新为 `lo = mid` 或 `hi = mid`。
- 根据判定条件的单调性确定初始边界，保证循环不变量成立。
- 根据查找目标决定最终返回 `lo` 或 `hi`。
- 注意二分边界、哨兵值以及整数运算的溢出问题。
- 二分查找的开区间约定与一般数组区间的左闭右开约定相互独立，不得混淆。
