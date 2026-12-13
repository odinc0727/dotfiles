# C++ 二分查找

- 标准库能满足需求时，优先用 `std::ranges::lower_bound`、`std::ranges::upper_bound` 或 `std::ranges::binary_search`。
- 手写二分统一用 `auto mid = std::midpoint(lo, hi);` 计算中点。

## 手写整数二分

- 用 `lo`、`hi` 作哨兵，待搜索的位置在开区间 `(lo, hi)` 内。按值域选好初值，注意哨兵和边界运算是否溢出。
- 循环条件写 `while (lo + 1 < hi)`。每次只更新 `lo = mid` 或 `hi = mid`，保持两端的判定结果各自不变。
- 找第一个满足条件的位置时，左假右真，返回 `hi`。找最后一个满足条件的位置时，左真右假，返回 `lo`。若答案落在合法值域外，按题意处理无解情况。
