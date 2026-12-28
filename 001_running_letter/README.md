# 001_running_letter

控制台动画小游戏：输入一段文字后，文字在控制台窗口里从左向右匀速“奔跑”，碰到右边界自动反向，来回弹跳。

## 功能

- 启动后提示输入要跑的字符串（长度不能超过窗口宽度），按字符实际显示宽度计算位置（汉字、全角符号占 2 列）。
- 文字以固定速度横向移动，到左/右边界折返。
- 运行时可以随意改变控制台窗口大小，文字会按新边界继续运动；窗口过小或字符串过长会给出提示。
- 按 `ESC` 退出。

## 文件

- `running_letter.cpp` — 入口 `main()`，调用 `_running_letter_::run()`
- `running_letter.hpp` — 运动与主循环逻辑
- `running_letter_ui.hpp` — 提示语、输入读取与画面绘制

## 编译运行

需要 C++20 和 Windows（使用 `windows.h` 控制台 API，界面代码在 `../common/console.hpp`、`tools.hpp`）。在本目录执行：

```bash
g++ -std=c++20 running_letter.cpp -o 001_running_letter.exe
./001_running_letter.exe
```
