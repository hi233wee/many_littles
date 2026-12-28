# many_littles

C++ 课程 `level1` 的小练习合集（原 `p09_safe_array_cpp` 已单独拆到 `Header_files` 仓库，这里不包含）。

## 目录

| 目录 | 内容 |
|---|---|
| `common/` | 公共头文件：`type.hpp`（基础类型别名）、`console.hpp`、`tools.hpp`（控制台与输入输出工具） |
| `p01_running_letter/` | 奔跑的字母（控制台动画） |
| `p02_is_prime/` | 判断素数 |
| `p03_all_primes/` | 打印 2–1000 以内的所有素数 |
| `p04_hanoi/` | 汉诺塔（递归演示） |
| `p05_maze/` | 迷宫小游戏（基于控制台，方向键操作） |
| `p06_push_boxes/` | 推箱子小游戏（多关卡，读 `levels/`，成绩存 `data/`） |
| `p07_linked_list/` | 单向链表 |
| `p08_warehouse/` | 简单进销存（读写项目目录下的 `stock.warehouse`） |
| `p10_zoo_cpp/` | zoo（面向对象练习） |

每个子目录里都有自己的 `README.md`，记录了该题的原始题目和功能要求。

## 编译运行

- 语言标准：C++20（`g++ -std=c++20`）。
- 头文件中的相对引用（如 `#include "../common/type.hpp"`）依赖本仓库的目录布局，请保持 `common/` 与各 `pXX_*` 目录同级。
- 程序使用了 Windows 控制台 API（`windows.h`）：`p01`、`p03`、`p05`、`p06`、`p08`、`p10`，需要在 Windows 下编译运行；其中 `p10_zoo_cpp` 使用了 `PlaySound`，需要额外加 `-lwinmm`。
- `p06_push_boxes`、`p08_warehouse` 会读写各自目录下的数据文件（`p06` 读 `levels/`、把成绩存到 `data/`；`p08` 读写项目目录下的 `stock.warehouse`），运行时请把工作目录切到对应项目目录。

示例：

```bash
cd p01_running_letter
g++ -std=c++20 running_letter.cpp -o p01_running_letter.exe
./p01_running_letter.exe
```
