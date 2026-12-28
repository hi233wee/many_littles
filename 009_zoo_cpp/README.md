# 009_zoo_cpp

面向对象的「动物园」小程序：`zoo` 容器中放若干只 `animal`，可以添加、移除、排序、洗牌，并让动物依次「叫」——播放音效并在控制台输出叫声文字。

## 设计

- `animal`：只有两个字段 `name_`（种类名）和 `sound_`（叫声文本）。`call()` 用 `PlaySoundA` 播放 `animal/<name_>.mav`，并在控制台打印 `sound_`。
  - 新增动物不需要改 `zoo`：只要用 `animal("名字", "叫声")` 创建一个对象，并把同名的 `.mav` 音效文件放进 `animal/`。
- `zoo`：内部用 `std::vector<animal*>` 管理（禁用拷贝和移动），提供：
  - `add(const animal&)` / `remove(pos)` — 添加（拷贝一份）/ 删除指定下标的动物（下标从 0 开始）
  - `sort()` — 按名字字典序排序
  - `shuffle()` — 随机洗牌
  - `call()` — 让园内所有动物依次叫；`call(pos)` — 只让第 `pos` 只叫
- 内置 4 种动物：`dog`（bark 汪）、`cat`（neow 喵）、`bird`（chirp 啾啾啾）、`wolfdog`（howl 嗷呜）。

## 演示流程（`zoo_show.hpp`）

先放入 `cat`、`dog` 并让两只依次叫；再添加 `bird` 并单独让它叫（下标 2）；然后添加 `wolfdog`、移除 `dog`（下标 1），最后让剩下的动物依次叫。

## 文件

- `zoo.cpp` — 入口 `main()`
- `zoo.hpp` — `animal`、`zoo` 类定义（`_zoo_` 命名空间）
- `zoo_show.hpp` — 演示流程
- `animal/*.mav` — 各动物的音效文件（RIFF WAVE 格式，扩展名 `.mav`）

## 编译运行

需要 C++20 和 Windows（`windows.h`、`PlaySoundA` 需链接 `winmm`）。请在**本目录**运行（`animal\` 是相对路径）：

```bash
g++ -std=c++20 zoo.cpp -o 009_zoo_cpp.exe -lwinmm
./009_zoo_cpp.exe
```
