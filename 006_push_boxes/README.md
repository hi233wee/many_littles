# 006_push_boxes

基于控制台的推箱子游戏：从文件读取关卡地图，操作角色把所有箱子推到目标点即过关，并记录每关的最佳步数和用时。

## 功能

- 关卡：`levels/level_*.push_boxes`，启动时用 `levels\level_*.push_boxes` 通配符扫描并按编号排序（当前 27 关）。
- 操作：`↑↓←→` 或 `W/S/A/D` 移动，`R` 重开本关，`ESC` 退出。
- 主菜单：`1. 选关`（列出关卡及历史最佳成绩）、`2. 皮肤`（更换地图各元素的字符/配色）。
- 过关条件：所有目标点都被箱子填满；通关显示步数、用时与最佳记录。
- 成绩：读取/保存 `score.push_boxes`（保存时先写 `.tmp` 再重命名，避免写一半损坏）；皮肤表为 `skins.push_boxes`。路径均为相对运行目录的路径。

## 数据文件

| 路径 | 说明 |
|---|---|
| `levels/level_N.push_boxes` | 关卡地图 |
| `score.push_boxes` | 每关最佳步数/时间 |
| `skins.push_boxes` | 皮肤字符表 |

## 文件

- `push_boxes.cpp` — 入口 `main()`
- `push_boxes.hpp` — 游戏逻辑与主流程
- `push_boxes_common.hpp` — 关卡/成绩/皮肤路径常量与全局状态
- `data/load.hpp`、`data/save.hpp` — 关卡、成绩、皮肤的读取与保存
- `ui/` — 界面：`push_boxes_ui.hpp`、`ui_screen.hpp`（菜单/选关/皮肤）、`ui_play.hpp`（游玩）、`ui_data.hpp`（数据页面）
- `levels/` — 关卡文件

## 编译运行

需要 C++20 和 Windows（使用 `windows.h` 文件扫描与控制台 API）。请在**本目录**运行（关卡、成绩等都用相对路径读取）：

```bash
g++ -std=c++20 push_boxes.cpp -o 006_push_boxes.exe
./006_push_boxes.exe
```
