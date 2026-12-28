# 002_is_prime

质数判定小程序：读入一个正整数 n，判断它是否为质数并显示结果。

## 功能

- 输入一个 64 位无符号范围内的正整数，输出 `<n> 是质数` 或 `<n> 不是质数`。
- 算法为米勒-拉宾（Miller–Rabin）素性测试，使用 `{2,3,5,7,11,13,17,19,23,29,31,37}` 这组底数，对 `n < 2^64` 是确定性的；乘法用 `__int128` 防止溢出。
- 判断完一个数后可按 `ENTER` 继续输入下一个，按 `ESC` 退出。

## 文件

- `is_prime.cpp` — 入口 `main()`
- `is_prime.hpp` — 素性测试算法与主流程（`_is_prime_` 命名空间）
- `is_prime_ui.hpp` — 界面与输入提示

## 编译运行

需要 C++20 和 Windows（界面依赖 `../common/console.hpp`、`tools.hpp`）。在本目录执行：

```bash
g++ -std=c++20 is_prime.cpp -o 002_is_prime.exe
./002_is_prime.exe
```
