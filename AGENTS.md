# NetHack 中文本地化工程 - Agent 工作记录

> 本项目目标：将 NetHack 3.6 的全部玩家可见内容汉化为中文，并确保在 macOS 上正常编译运行。

---

## 项目结构与关键目录

```
/Users/lyx/Downloads/App/NetHack/NetHack/   # 原始 NetHack 源码仓库
/Users/lyx/Downloads/App/NetHack/localization/   # 汉化工程工作目录（独立）
```

**汉化工作目录** (`localization/`) 与原始代码仓库分离，所有术语表、黑名单、Agent 任务分配均在此管理。实际代码修改仍作用于原始仓库中的 `src/`、`include/`、`dat/`、`win/` 等目录。

---

## 阶段 1 完成记录（已完成）

### 1.1 建立工作目录

创建了 `/Users/lyx/Downloads/App/NetHack/localization/` 及其子目录 `agent_tasks/`。

### 1.2 生成黑名单

- 扫描了 `src/` 和 `include/` 中全部 **277 处** `strcmp/strcmpi` 调用
- 确认了 **175 条**绝对不能翻译的"机制字符串"
- 保留 **102 条** graylist 待后续复核
- 产物：`localization/blacklist.md`

**核心黑名单示例**：
- 语法逻辑：`"it"`, `"you"`, `" on"`, `" off"`, `" with"`, `"ies"`, `"ves"`, `"es"`, `"man"`
- 游戏机制：`"Elbereth"`, `"Angel"`, `"long"`, `"tower of flame"`, `"fireball"`
- 命令关键字：`"eat"`, `"throw"`, `"wield"`, `"wear"`, `"put on"`, `"take off"`, `"remove"`, `"read"`, `"dip"`, `"rub"`
- 配置键名：`"yes"`, `"no"`, `"true"`, `"false"`, `"tty"`, `"name"`, `"role"`, `"race"`, `"gender"`, `"align"`, `"number_pad"`
- 英文复数规则：`"slice"`, `"mongoose"`, `"ox"`, `"men"`, `"larva"`, `"alga"`, `"vertebra"`

### 1.3 生成统一术语表

从核心数据文件中提取了所有关键名词，并翻译整理为统一标准：

| 类别 | 数量 | 产物 |
|------|------|------|
| 职业名称 | 13 个 | `role_data.txt` |
| 种族名称/形容词/自称 | 5 种族 × 3 形式 | `role_data.txt` |
| 神祇名称 | 24 个主要神名 | `role_data.txt` |
| 等级头衔 | 150 个 | `role_data.txt` |
| 任务地点 | 22 个 | `role_data.txt` |
| 怪物名称 | 390 个 | `monster_names.txt` |
| 物品名称 | 374 个 | `object_names.txt` |
| 物品描述 | 230 个 | `object_descriptions.txt` |
| 神器名称 | 34 个 | `artifact_names.txt` |
| 地图符号说明 | 73 个 | `drawing_explanations.txt` |

统一术语表：`localization/术语表.md`

### 1.4 清理临时脚本

阶段 1 中用于数据提取和生成的临时 Python 脚本已清理，不再保留在工作目录中。删除的脚本包括：

- `extract_terms.py`
- `extract_terms2.py`
- `extract_all.py`
- `extract_final.py`
- `fix_role_extract.py`
- `fix_role_extract2.py`
- `generate_blacklist.py`
- `generate_blacklist2.py`
- `generate_glossary.py`

以及中间产物：

- `monst_names_raw.txt`
- `obj_names_raw.txt`
- `role_strings.txt`
- `strcmp_candidates_raw.txt`
- `strcmp_candidates.txt`

**当前 `localization/` 目录保留的核心产物**：

```
localization/
├── agent_tasks/          # 后续阶段 Agent 任务分配
├── blacklist.md          # 175 条机制字符串黑名单
├── 术语表.md             # 统一翻译标准
├── artifact_names.txt    # 34 个神器名称
├── drawing_explanations.txt   # 73 个地图符号说明
├── monster_names.txt     # 390 个怪物名称
├── object_descriptions.txt    # 230 个物品描述
├── object_names.txt      # 374 个物品名称
└── role_data.txt         # 职业/种族/神/头衔/地点
```

---

## 后续阶段规划

### Phase 2：并行翻译（2~2.5 小时）

将启动 7 个并行 Agent，分别负责：

- **WP-1**：核心消息层（`trap.c`, `shk.c`, `mhitu.c`, `eat.c`, `apply.c`, `read.c`, `zap.c`, `potion.c`）
- **WP-2**：系统与交互（`cmd.c`, `options.c`, `invent.c`, `pickup.c`, `do.c` 等）
- **WP-3**：角色与世界（`role.c`, `pray.c`, `polyself.c`, `dungeon.c` 等）
- **WP-4**：数据定义（`monst.c`, `objects.c`, `artilist.h`, `drawing.c` 等）
- **WP-5**：文本数据库（`dat/help`, `dat/data.base`, `dat/rumors` 等 16 个文件）
- **WP-6**：关卡描述（`dat/*.des` 24 个文件）
- **WP-7**：UI 层（`win/tty/`, `win/curses/`, `win/Qt/`, `win/X11/` 等）

### Phase 3：整合与校验（1~1.5 小时）

- 跨包一致性检查
- 格式符完整性校验
- `.des` 引用同步校验

### Phase 4：编译与修复（1 小时）

- macOS 编译验证（`sys/unix/hints/macosx10.14`）
- 修复编译错误和运行时问题

### Phase 5：验收（30 分钟）

- 游戏启动、角色创建、常见命令功能测试

---

## Agent 工作规范

1. **所有修改必须遵循 `localization/术语表.md`** 中的统一译名。
2. **遇到 `localization/blacklist.md` 中的字符串，绝对禁止翻译**。
3. **所有 `printf` 格式符（`%s`, `%d`, `%ld`, `%c`, `%lu` 等）必须原样保留**。
4. **所有文件保存为 UTF-8 编码**。
5. **修改 `monst.c`/`objects.c` 中的名称后，必须同步 `dat/*.des` 中的引用**。
6. **每次修改后需在 `localization/agent_tasks/` 下记录进度文件**。

---

## 编译说明

已在 macOS 15.5 (Apple Silicon ARM64) 上验证通过 TTY 版本编译：

```bash
cd sys/unix
sh setup.sh hints/macosx10.14
cd ../..
# 若系统无 bison，复制预生成 parser:
cp sys/share/dgn_comp.h sys/share/lev_comp.h include/
cp sys/share/dgn_lex.c sys/share/dgn_yacc.c sys/share/lev_lex.c sys/share/lev_yacc.c util/
make all
make install
~/bin/nethack
```

- Qt 和经典 Carbon 支持已废弃，不可在现代 macOS 上编译。
- 现代 macOS 上只能编译 TTY（ncurses）或 X11（需 XQuartz）版本。

---

*最后更新：2026-04-17（阶段 1 完成）*
