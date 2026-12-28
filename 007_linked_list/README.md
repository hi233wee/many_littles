# 007_linked_list

单向链表演示程序：随机生成一条单链表，依次打印各节点的值，原地反转链表，再查找值为 5 的节点并返回其位置。

## 流程

1. 输入链表长度，以及元素的下界和上界；程序用 `std::mt19937` 在该闭区间内随机取值。
2. 用头插法创建链表节点（`struct linked_list { i64 V; linked_list* N; }`，`malloc` 分配）。
3. 遍历链表依次输出每个节点的 `V`。
4. 用三指针迭代把整条链表原地反序。
5. 反复查找值为 5 的节点，找到则返回它的序号（从头 1 开始计数），没有则返回 `-1`；按 `ENTER` 继续找下一个 5，按 `ESC` 退出。
6. 结束时释放全部节点。

## 文件

- `linked_list.cpp` — 入口 `main()`
- `linked_list.hpp` — 节点结构、`add`、`reverse`、查找与 `Free`（`_linked_list_` 命名空间）
- `linked_list_ui.hpp` — 控制台界面与输入提示

## 编译运行

需要 C++20 和 Windows（界面依赖 `../common/console.hpp`、`tools.hpp`）。在本目录执行：

```bash
g++ -std=c++20 linked_list.cpp -o 007_linked_list.exe
./007_linked_list.exe
```
