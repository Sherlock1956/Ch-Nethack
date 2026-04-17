# NetHack 3.6 中文本地化工程进度文档

> 项目路径：`/Users/lyx/Downloads/App/NetHack/NetHack`  
> 工作分支：`chinese-localization-safe`  
> 最后更新：2026-04-17

---

## 一、项目背景与目标

### 1.1 背景

NetHack 3.6 是一个没有任何国际化（i18n）基础设施的经典 C 项目。游戏中所有玩家可见文本均为硬编码英文或英文数据文件，不存在 `gettext`、`.po` 文件、`setlocale` 等任何本地化机制。

### 1.2 目标

将 NetHack 3.6 的全部**玩家可见内容**汉化为中文，并确保：
1. 游戏在 macOS 上正常编译、运行，无崩溃。
2. 不破坏任何核心游戏机制（如 `Elbereth` 保护、命令解析、选项系统等）。
3. 所有代码修改保存在独立的 Git 分支上，可追溯、可回滚。

### 1.3 编译平台

- **系统**：macOS 15.5 (Apple Silicon ARM64)
- **编译方式**：`sys/unix/hints/macosx10.14` (Unix Makefile)
- **窗口系统**：TTY (ncurses)
- **编译状态**：✅ 已验证通过

---

## 二、核心工程约束

### 2.1 安全红线

| 约束 | 说明 |
|------|------|
| **黑名单机制** | 175 个被 `strcmp/strcmpi` 用于逻辑判断的字符串绝对不能翻译 |
| **格式符保护** | `%s`, `%d`, `%ld`, `%c`, `%lu` 等必须原样保留 |
| **编码统一** | 全部文件保存为 UTF-8 |
| **数据-引用同步** | 修改 `monst.c`/`objects.c` 时必须同步 `dat/*.des` |

### 2.2 已识别的关键陷阱

1. **`strcmp` 机制字符串**：如 `"Elbereth"`, `"Angel"`, `"it"`, `"you"`, `"on"`, `"off"`, `"wield"`, `"eat"` 等，一旦翻译会导致游戏机制崩溃。
2. **`dat/data.base` 条目名**：条目名是百科查询系统的查找键，必须在 `monst.c`/`objects.c` 同步汉化后才能修改。
3. **`src/drawing.c` 的 `explanation`**：部分 `explanation` 被 `pager.c` 和 `sp_lev.c` 用 `strcmp` 比较，直接翻译会导致地形显示异常。
4. **TTY 高字节字符处理**：`win/tty/wintty.c` 的 `g_putch()` 原本会剥离字节的第 8 位，导致 UTF-8 中文乱码。此问题已修复。

---

## 三、已完成的工作（截至当前）

### 3.1 阶段 1：基础准备

- ✅ 创建 `chinese-localization-safe` Git 分支
- ✅ 建立工作目录 `/Users/lyx/Downloads/App/NetHack/localization/`
- ✅ 生成 **175 条**机制字符串黑名单 (`blacklist.md`)
- ✅ 生成统一术语表 (`术语表.md`)，覆盖职业、种族、神名、地形、状态、动作指令等
- ✅ 从核心数据文件提取所有关键名词（怪物 390、物品 374、神器 34、职业 13、地图说明 73 等）

### 3.2 阶段 2：安全内容汉化（已完成并提交）

已修改并提交的**低风险纯文本/直接显示文本**文件：

#### `dat/` 帮助与数据库文件
- `dat/help` — 新手入门指南
- `dat/hh` — 按键帮助
- `dat/cmdhelp` — 命令速查表
- `dat/keyhelp` — 键位帮助
- `dat/history` — 发展历史
- `dat/opthelp` — 选项帮助
- `dat/wizhelp` — 巫师模式帮助
- `dat/rumors.tru` — 真实谣言库
- `dat/rumors.fal` — 虚假谣言库
- `dat/oracles.txt` — 神谕文本
- `dat/quest.txt` — 任务对话
- `dat/tribute` — Terry Pratchett 致敬文本
- `dat/engrave.txt` — 随机地面刻字
- `dat/epitaph.txt` — 墓碑铭文
- `dat/bogusmon.txt` — 幻觉怪物名称

#### `dat/*.des` 关卡描述（仅 MESSAGE/ENGRAVING/SIGN）
- `dat/Arch.des`
- `dat/endgame.des`
- `dat/mines.des`
- （`castle.des` 中的 `"Elbereth"` 和 `sokoban.des` 中的 `"Elbereth"` 按安全规则保留英文）

#### `win/tty/` TTY UI 层
- `win/tty/wintty.c` — 角色创建菜单、状态栏标签（石化/粘液/失明/眩晕/幻觉等）、负重状态、通用交互提示
- `win/tty/topl.c` — 顶部消息行提示
- `win/tty/getline.c` — 输入提示
- `win/tty/termcap.c` — 终端错误信息

### 3.3 关键 Bug 修复（已提交）

- **问题**：TTY `g_putch()` 将 UTF-8 高字节字符当作图形字符，剥离第 8 位，导致中文乱码。
- **修复**：修改 `win/tty/wintty.c`，让高字节字符直接透传 `putchar(ch)`。
- **效果**：角色创建菜单、任务开场文本等中文内容已能正常显示。

### 3.4 Git 提交历史

```
dc133c345 Fix UTF-8 Chinese display in TTY by passing high-bit chars through g_putch
e3f916628 Safe localization: translate help files, text databases, UI strings, and level messages
fb1f8b99c Add AGENTS.md with localization plan
```

---

## 四、后续工作计划

### Phase 3：次安全运行时消息与 UI（下一批）

这些文件中的字符串大部分是直接输出给玩家的，但需要逐行审查，避开 `strcmp` 机制字符串和调试/崩溃信息。

#### 3.1 核心运行时消息（按优先级分组）

- **Group A - 高频交互**：`src/trap.c`, `src/shk.c`, `src/mhitu.c`, `src/uhitm.c`, `src/eat.c`, `src/apply.c`, `src/read.c`, `src/zap.c`, `src/potion.c`
- **Group B - 系统与状态**：`src/cmd.c`, `src/options.c`, `src/invent.c`, `src/pickup.c`, `src/do.c`, `src/do_wear.c`, `src/wield.c`, `src/dothrow.c`, `src/teleport.c`, `src/botl.c`
- **Group C - 角色与世界**：`src/pray.c`, `src/polyself.c`, `src/timeout.c`, `src/fountain.c`, `src/dungeon.c`, `src/dig.c`, `src/sit.c`, `src/music.c`, `src/artifact.c`

#### 3.2 其他安全显示文件

- `src/pager.c` — 百科/查看提示（避开 `strcmp` 相关的选项键名）
- `src/rip.c` — 墓碑 ASCII 艺术与文本
- `src/version.c` — 版本横幅
- `src/end.c` — 游戏结束界面
- `win/curses/` — Curses UI 字符串
- `win/X11/` — X11 UI 字符串
- `win/Qt/`, `win/Qt4/` — Qt UI 字符串
- `win/gnome/` — Gnome UI 字符串

### Phase 4：数据定义层同步改造（高风险，必须同步）

这是汉化工作的核心难点，需要一次性改造多个互相依赖的文件：

1. `src/monst.c` — 怪物名称数据库
2. `src/objects.c` — 物品名称与描述数据库
3. `include/artilist.h` — 神器名称数据库
4. `src/role.c` — 职业名、等级头衔、神名、任务地点
5. `dat/*.des` — 同步修改所有 `MONSTER:`/`OBJECT:` 引用名
6. `dat/dungeon.def` — 地牢名称
7. `src/drawing.c` — 地图符号说明（需同步修改 `pager.c` 中的 `strcmp` 比较逻辑）

### Phase 5：整合校验与编译闭环

- 运行自动化脚本检查格式符完整性
- 检查 `.des` 引用与数据表的一致性
- 完整编译测试（`make clean && make all && make install`）
- 实际游戏功能测试（创建角色、移动、拾取、战斗、查看帮助、死亡、百科全书查询）

---

## 五、编译与运行命令

### 编译
```bash
cd /Users/lyx/Downloads/App/NetHack/NetHack
make clean
make all
```

### 安装
```bash
make install
```

### 运行（必须使用绝对路径，避免调用系统预装的 NetHack 3.6.7）
```bash
/Users/lyx/nethackdir/nethack
```

---

## 六、项目资源

- **源码仓库**：`/Users/lyx/Downloads/App/NetHack/NetHack`
- **汉化工作目录**：`/Users/lyx/Downloads/App/NetHack/localization/`
- **黑名单**：`/Users/lyx/Downloads/App/NetHack/localization/blacklist.md`
- **术语表**：`/Users/lyx/Downloads/App/NetHack/localization/术语表.md`
- **Agent 规范**：`/Users/lyx/Downloads/App/NetHack/NetHack/AGENTS.md`
- **进度文档**：`/Users/lyx/Downloads/App/NetHack/NetHack/PROGRESS.md`（本文件）

---

## 七、当前状态总结

- **已汉化内容**：帮助文档、文本数据库、关卡消息、TTY UI 层
- **已修复 Bug**：TTY UTF-8 中文乱码
- **编译状态**：✅ 正常
- **运行状态**：✅ 可正常启动，角色创建菜单和任务开场文本中文显示正常
- **待汉化内容**：核心运行时消息（`src/*.c` 中的 `pline/You/verbalize`）、数据定义层（`monst.c`, `objects.c`, `artilist.h`, `role.c`）
