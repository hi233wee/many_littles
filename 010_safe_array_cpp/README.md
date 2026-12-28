# 010_safe_array_cpp

手写容器 `my_vector<T>`（安全动态数组）与 `my_any`（可存放任意类型值的容器）的全功能演示。程序一次性跑完五章：正常用法、组合用法、非正常用法、冷门用法，逐条打印每次操作后的容器状态、抛出的异常文本，以及用 `Tracer` 统计的构造/析构/拷贝/移动次数。

## 演示内容

| 章节 | 内容 |
|---|---|
| 第一章（`show/part1.hpp`） | `my_vector<T>` 全部 API：构造 / 拷贝 / 移动 / 赋值；可装哪些类型；`size`/`capacity`/`empty`/`reserve`/`resize`；`in()` 插入的全部重载；`out()` 删除的各重载；下标与迭代器、配合 STL 算法；赋值 / `swap` / 比较 / 流输出 |
| 第二章（`show/part2.hpp`） | `my_any` 全部 API：构造 / 赋值 / `clear` / `has_value`；`emplace<T>()`、`make_my_any<T>()` 原地多参构造与覆盖；`type()`、`cast<T>()`；判等、比较、输出、`swap`；存放函数指针、成员指针、lambda、`std::function`、数组退化、`nullptr` 等 |
| 第三章（`show/part3.hpp`） | 组合使用：`my_vector<my_any>` 一个容器装不同类型、对 `my_vector<my_any>` 排序、`my_any` 里放 `my_vector`、二维结构与压力测试 |
| 第四章（`show/part4.hpp`） | 非正常用法：容量接口非法参数、插入/删除/下标越界、`my_any` 取错类型或对空对象取值时会抛的异常；空区间、`count<=0` 等静默忽略；派生异常与基类异常的分层捕获 |
| 第五章（`show/part5.hpp`） | 冷门但合法的用法：扩容次数与容量序列、空容器上调用算法、自赋值 / 自移动 / 自交换、自引用区间插入（含扩容与不扩容）、冷门比较、指针版 `cast`、编译期约束 |

## 文件

- `safe_array.cpp` — 入口 `main()`，调用 `_safe_array_::_show_::run()`
- `show/safe_array_show.hpp` — 演示流程 `run()`：`begin()` → `part1()`…`part5()` → `end()`
- `show/common.hpp`、`show/ui.hpp`、`show/begin_end.hpp` — 演示框架：配色输出、结果/异常打印、`Tracer` 计数与类型名文本
- `show/part1.hpp` ~ `show/part5.hpp` — 五个章节
- `my/my_vector.hpp` — `my_vector<T>`：越界抛 `my_out_of_range`，支持 `in`/`out`、下标、迭代器、扩容、`reserve`/`resize`、比较、流输出
- `my/my_any.hpp` — `my_any`：`emplace<T>()`、`cast<T>()`（类型不符抛 `my_bad_cast`）、拷贝/移动/清空
- `my/my_error.hpp` — 异常类：`my_error` 基类，`my_out_of_range`、`my_bad_cast` 派生类，`what()` 带源码位置

`my/` 下三个头文件与 `Header_files` 仓库中的版本同源，此处保留一份副本以便本仓库独立编译；`common/` 用仓库根目录下的公共头文件。

## 编译运行

需要 C++20 与 Windows（使用 `windows.h` 控制台 API）。请在**本目录**运行：

```bash
g++ -std=c++20 safe_array.cpp -o 010_safe_array_cpp.exe
./010_safe_array_cpp.exe
```
