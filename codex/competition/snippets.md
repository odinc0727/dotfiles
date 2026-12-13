# 算法竞赛代码片段

按语言读取 [C++](../../vscode/.vscode/template_cpp.code-snippets)、[Go](../../vscode/.vscode/template_go.code-snippets) 或 [Python](../../vscode/.vscode/template_python.code-snippets) 片段。按 `prefix` 查找，以当前 `body` 为准。沿用片段的命名、结构和调用方式，替换 `$0`、`$1` 等占位符，补全声明、参数、返回值和分支。

## 入口与读写

- 标准输入输出题每次 `solve()` 处理一组。单组用 `acm`，首项为测试组数用 `acms`。读到 EOF 的题由入口判断输入是否结束。
- LeetCode 按题目签名实现。C++、Python 用 `core`，Go 直接写题目要求的函数。Python 只保留题目用到且评测环境提供的导入。
- C++ 保留 `i64` 和 `LOCAL` 调试分支。ACM 保留快速 I/O。LeetCode 的本地 `main` 和文件调试用的 `freopen` 都放在 `#ifdef LOCAL` 内。
- Go 标准输入输出题共用缓冲的 `in` 和 `out`，在 `main` 中 `defer out.Flush()`。用到 `fmt.Fscan`、`fmt.Fprint` 或 `fmt.Fprintln` 时导入 `fmt`。
- Python 标准输入输出题用 `sys.stdin.readline`。读单个整数用 `II()`，读一行整数用 `LII()`，整行编号都要转为零基时用 `LGI()`。

## 局部写法

- 手写整数二分用 `binaryfind`。判定函数名和中点写法沿用对应语言的片段，按题目值域和单调性确定初始边界、更新方向和返回值。
- 四邻域用 `dir`，八邻域用 `dir_around`，四个对角用 `dir_corner`，马步用 `dir_horse`。保留 `dx`、`dy` 的偏移顺序，按相同下标成对取值。C++ 沿用片段的 `static constexpr int dx[]`、`dy[]`。
- C++ 普通 lambda 用 `lambda`，C++23 的递归 lambda 用 `lambda_rec`，保留显式对象参数 `this auto&&`。
- Go 的 `calc` 提供算术函数，`boologic` 提供布尔转换和条件选择，按需取用。
