# 008_warehouse

控制台进销存管理程序：以「名称 + 数量」管理库存，支持查看（含搜索）、入库、出库、重置，数据持久化到文件。

## 功能

- 主菜单（数字键选择）：`1. 查看`（进入列表后可 `s` 搜索、`ENTER` 确认、空白返回）、`2. 入库`、`3. 出库`、`4. 重置`（隐藏项，用初始备份覆盖当前库存）。
- 入库 / 出库：输入名称与数量，`ENTER` 确认、`ESC` 返回；非法输入会有提示。
- 查看：显示全部库存（名称、数量），支持按关键字搜索。
- `ESC` 退出程序。

## 数据

- `stock.warehouse`：当前库存，每行 `名称 数量`，启动时读取。
- `stock.warehouse.copy`：初始库存备份，重置时用它覆盖 `stock.warehouse`。
- 保存：退出时自动写盘，先写 `stock.warehouse.tmp` 再重命名替换原文件，避免中途失败损坏数据。

## 文件

- `warehouse.cpp` — 入口 `main()`
- `warehouse.hpp` — 主菜单与主循环
- `warehouse_common.hpp` — `things` 结构与全局数据
- `data/load.hpp`、`data/save.hpp` — 加载、保存、重置
- `ui/` — 界面：`warehouse_ui.hpp`、`ui_screen.hpp`（主菜单/重置）、`ui_data.hpp`（列表/搜索）、`ui_in_out.hpp`（入库/出库）

## 编译运行

需要 C++20 和 Windows（界面依赖 `windows.h` 与 `../common/console.hpp`）。请在**本目录**运行（数据文件用相对路径读取）：

```bash
g++ -std=c++20 warehouse.cpp -o 008_warehouse.exe
./008_warehouse.exe
```
