# VS Code 代码片段约定

写代码时，先读 dotfiles 中对应语言的片段文件，按 `prefix` 找到匹配项，以当前 `body` 为准。沿用片段的命名、代码结构和调用方式。把 `$0`、`$1` 等编辑器占位符替换成实际代码，补全参数、返回值和分支。

| 语言 | 片段源文件 | 主要写法 |
| --- | --- | --- |
| C++ | [template_cpp.code-snippets](../vscode/.vscode/template_cpp.code-snippets) | `core`、`acm`、`acms`、`freopen`、`binaryfind`、方向数组、`lambda`、`lambda_rec` |
| Go | [template_go.code-snippets](../vscode/.vscode/template_go.code-snippets) | `acm`、`acms`、`Fscan`、`Fprint`、`Fprintln`、`binaryfind`、方向数组、`calc`、`boologic` |
| Python | [template_python.code-snippets](../vscode/.vscode/template_python.code-snippets) | `core`、`acm`、`acms`、`binaryfind`、方向数组 |

## 选择程序入口

- 标准输入输出题按输入格式选模板。单组用 `acm`，首项为测试组数用 `acms`，每次 `solve()` 处理一组。题目约定读到 EOF 时，由入口按 EOF 驱动。
- LeetCode 的 C++、Python 题用 `core`，并实现题目给定的方法签名。Go 按平台给定的函数签名实现。
- 工程代码沿用项目的模块、入口和 API，在相应位置采用适用的局部片段。C++ 算法题和工程代码分别遵循 [头文件约定](languages/cpp.md#头文件)。

## 局部写法

- **二分**。手写整数二分用 `binaryfind` 的 `check`、`lo`、`hi`、`mid` 结构。按题目值域和单调性填写两端哨兵、判定条件、更新方向和最终答案。C++ 使用 `std::midpoint(lo, hi)`，Go 使用 `lo + (hi-lo)/2`，Python 使用 `lo + (hi - lo) // 2`。
- **网格**。四邻域用 `dir`，八邻域用 `dir_around`，四个对角用 `dir_corner`，马步用 `dir_horse`。保留对应语言片段中的 `dx`、`dy` 及偏移顺序，按相同下标成对取值。
- **C++**。竞赛骨架沿用 `i64` 和 `LOCAL` 调试分支。ACM 入口保留快速 I/O，LeetCode 本地测试的 `main` 放在 `#ifdef LOCAL` 内。`freopen` 仅用于本地文件调试。普通 lambda 用 `lambda`，递归 lambda 用 `lambda_rec` 的 C++23 显式对象参数 `this auto&&`。
- **Go**。标准输入输出题共用缓冲的 `in` 和 `out`，在 `main` 中 `defer out.Flush()`。读写按需使用 `fmt.Fscan`、`fmt.Fprint`、`fmt.Fprintln` 并导入 `fmt`。多组用 `for range T`。`calc` 提供算术函数，`boologic` 提供布尔转换和条件选择，按需取用。
- **Python**。标准输入输出题沿用 `sys.stdin.readline` 及片段中的简写。读单个整数用 `II()`，读一行整数用 `LII()`，需要将一行编号全部转为零基时用 `LGI()`。多组用 `for _ in range(II()):` 调用 `solve()`。LeetCode 的 `core` 列有第三方库，提交时只保留题目用到且评测环境提供的导入。
