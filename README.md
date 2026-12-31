# C语言简易音乐播放器（歌曲管理）

基于 C 语言实现的命令行音乐播放器歌曲管理系统，使用**链表、队列、栈**三种数据结构分别实现歌曲库管理、播放队列管理和播放历史记录功能。

## 项目结构

```text
.
├── .gitignore
├── README.md
└── music-play/
    └── music_player.c
```

## 数据结构与功能

- **歌曲列表（单向链表 `ListNode`）**：添加歌曲、删除歌曲、修改歌曲信息、按名称查询、显示全部歌曲、按名称冒泡排序、随机选歌。
- **播放队列（链式队列 `Queue`）**：添加歌曲到播放队列（入队）、查看播放队列、从队头播放歌曲（出队）、Fisher-Yates 洗牌随机打乱队列、清空队列。
- **播放历史（链式栈 `Stack`）**：自动记录每次播放的歌曲（入栈），按最近播放顺序查看播放历史。

## 编译与运行

### macOS / Linux

```bash
cd music-play
gcc -Wall -Wextra music_player.c -o music_player
./music_player
```

### Windows (MinGW GCC)

```bash
cd music-play
gcc music_player.c -o music_player.exe -fexec-charset=GBK
./music_player.exe
```
