# 个人编程规范

规范存放在 dotfiles 仓库的 `codex/` 目录。用 `readlink "${CODEX_HOME:-$HOME/.codex}/AGENTS.md"` 可以找到仓库中的主文件。开始任务时，读取下面与任务匹配的所有文件；沿子文档中的条件链接继续读取。每份文档中的相对链接均以该文档在仓库中的所在目录为基准。

- 编写代码时，按 [VS Code 代码片段约定](snippets.md) 选用对应语言和场景的模板。
- 编写、修改、重构或分析 C++ 代码时，读取 [Modern C++ 规范](languages/cpp.md)。
- 求解、分析或实现算法竞赛题时，读取 [算法竞赛规范](competition/solving.md)。需要代码且未指定语言时，默认 C++23，同时读取 C++ 规范。
- 排查代码错误、分析 WA / TLE / RE 或比较 AC 与 WA 实现时，读取 [代码排错规范](workflows/debugging.md)。

**严格区分理论推导、静态分析、实际测试和 Online Judge 评测结果。不得虚构源码读取、编译、运行、对拍、性能测试或提交结果。**
