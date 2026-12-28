# 005_maze

基于控制台的迷宫小游戏：随机生成一张保证连通的迷宫，用键盘操控角色从入口 `S` 走到出口 `E`。

## 功能

- 迷宫由 DFS 回溯随机生成（`generate_maze()`），房间全连通，四周有墙；入口 `S`、出口 `E` 与玩家位置用不同颜色显示。
- 操作：`↑↓←→` 或 `W/S/A/D` 移动，`ESC` 退出；到达出口即显示胜利。
- 主界面与设置：数字键选择设置项（`1` 角色符号、`2` 角色颜色、`3` 墙壁颜色、`4` 背景颜色、`5` 地图大小），`ESC` 返回。

## 文件

- `maze.cpp` — 入口 `main()`
- `maze.hpp` — 迷宫生成与游戏主流程（`_maze_` 命名空间）
- `maze_common.hpp` — 全局状态与公共数据
- `another_gen_maze.hpp` — 另一种迷宫生成算法
- `ui/maze_ui.hpp` — 颜色表、角色/墙壁符号等界面数据
- `ui/ui_screen.hpp` — 主菜单与设置界面
- `ui/ui_play.hpp` — 游玩画面与按键处理
- `ui/ui_set.hpp` — 设置项修改

## 编译运行

需要 C++20 和 Windows（使用 `windows.h` 控制台 API 与 `../common/console.hpp`）。在本目录执行：

```bash
g++ -std=c++20 maze.cpp -o 005_maze.exe
./005_maze.exe
```
