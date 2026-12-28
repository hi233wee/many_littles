# 003_all_primes

计算并打印 2–1000 以内的所有素数，同时报告计算耗时。

## 功能

- 上界为 `all_primes.hpp` 中的 `constexpr ui32 N = 1000`（可改，但输出拼接表目前兼容到 7 位十进制数）。
- 筛法：位图筛（埃拉托斯特尼筛），只对奇数建表（`M = N >> 1`），`ui32` 数组每一项用 1 bit 表示一个数，位运算批量标记合数。
- 输出：预先构造 1 位、2 位、3 位数字字符串表 `T1/T2/T3`，筛选结果按位拼接进输出缓冲区后一次性写出；开始前先向 `stdout` 写两行提示语预热 I/O，避免首次调用 `fwrite` 的开销影响计时。
- 计时：Windows `QueryPerformanceCounter`，输出格式为 `花费时间: x.xxxxms`。

## 文件

- `all_primes.cpp` — 入口 `main()`
- `all_primes.hpp` — 位图筛、数字表、输出缓冲与计时（`_all_primes_` 命名空间）
- `all_primes_ui.hpp` — 控制台初始化与时间显示

## 编译运行

需要 C++20 和 Windows（使用 `windows.h` 计时 API，界面依赖 `../common/console.hpp`）。在本目录执行：

```bash
g++ -std=c++20 all_primes.cpp -o 003_all_primes.exe
./003_all_primes.exe
```
