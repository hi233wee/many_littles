# 004_hanoi

汉诺塔求解程序：输入盘子数量，用递归输出把全部盘子从 A 柱移到 C 柱的完整移动步骤。

## 功能

- 键盘输入盘子数 `N`（小于 1 视为 0，不做任何移动）。
- 递归函数 `move(n, from, to, aux)` 打印每一步，格式为 `A -> B` 这样的一行（柱名为 `A`、`B`、`C`）。
- 所有步骤先写入 7 MB 的输出缓冲区 `s`，写到接近上限就批量 `fwrite`，缓冲区写满后自动清空，因此 `N` 较大时也不会逐行调用 I/O。输入 `N > 27` 时会提示“这么多你就等着吧”（总步数为 `2^N - 1`，增长极快）。
- `hanoi.jpg` 是题目配图。

## 文件

- `hanoi.cpp` — 入口 `main()`
- `hanoi.hpp` — `move()` 递归、输出缓冲与 `run()` 主流程（`_hanoi_` 命名空间）
- `hanoi_ui.hpp` — 控制台初始化与数字输入

## 编译运行

需要 C++20 和 Windows（界面依赖 `../common/console.hpp`、`tools.hpp`）。在本目录执行：

```bash
g++ -std=c++20 hanoi.cpp -o 004_hanoi.exe
./004_hanoi.exe
```
