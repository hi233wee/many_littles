# many_littles

C++ 课程 `level1` 的小练习合集。

## 目录

| 目录 | 内容 |
|---|---|
| `common/` | 公共头文件：`type.hpp`（基础类型别名）、`console.hpp`、`tools.hpp`（Windows 控制台与输入输出工具） |
| `001_running_letter/` | 奔跑的字母：控制台动画，文字来回弹跳 |
| `002_is_prime/` | 质数判定（Miller–Rabin，64 位确定性） |
| `003_all_primes/` | 位图筛求 2–1000 以内所有素数并计时 |
| `004_hanoi/` | 汉诺塔递归求解，打印全部移动步骤 |
| `005_maze/` | 迷宫小游戏：随机生成迷宫，方向键/WASD 操作，可调样式与地图大小 |
| `006_push_boxes/` | 推箱子：多关卡（`levels/`），记录最佳成绩 |
| `007_linked_list/` | 单向链表：建表、遍历、原地反转、查找值为 5 的节点 |
| `008_warehouse/` | 简单进销存：查看/搜索、入库、出库、重置，数据存 `stock.warehouse` |
| `009_zoo_cpp/` | 面向对象的动物园：`zoo`/`animal`，播放音效并输出叫声 |
| `010_safe_array_cpp/` | 手写容器 `my_vector`（安全数组）与 `my_any` 的全功能演示，分五章输出 |

每个子目录下都有独立的 `README.md`，说明该程序的实现、操作方法和编译方式。

## 编译运行

- 语言标准：C++20（`g++ -std=c++20`）。
- 头文件中的相对引用（如 `#include "../common/type.hpp"`、`#include "../../common/type.hpp"`）依赖当前目录布局，请保持 `common/` 与各项目目录同级。
- `001`、`003`、`005`、`006`、`008`、`009`、`010` 使用 Windows 控制台 API（`windows.h`），需要在 Windows 下编译运行；`009_zoo_cpp` 使用 `PlaySoundA`，需要额外链接 `-lwinmm`。
- `006_push_boxes`、`008_warehouse`、`009_zoo_cpp` 会按相对路径读写文件（关卡/成绩、`stock.warehouse`、`animal/`），运行时请把工作目录切到对应项目目录。

示例：

```bash
cd 001_running_letter
g++ -std=c++20 running_letter.cpp -o 001_running_letter.exe
./001_running_letter.exe
```
