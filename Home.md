# HimDungeons Wiki

> 程序化地牢生成器 · 脚本化玩法 · 生态开放
> Procedural Dungeon Generator · Scriptable Gameplay · Open Ecosystem

## 目录 / Table of Contents

- [1. 产品定位 / Positioning](#1-产品定位--positioning)
- [2. 快速开始 / Quick Start](#2-快速开始--quick-start)
- [3. 目录结构 / File Layout](#3-目录结构--file-layout)
- [4. 命令 / Commands](#4-命令--commands)
- [5. 权限 / Permissions](#5-权限--permissions)
- [6. 全局配置 / Global Config](#6-全局配置--global-config)
- [7. 地牢配置 / Dungeon Config](#7-地牢配置--dungeon-config)
- [8. 房间配置 / Room Config](#8-房间配置--room-config)
- [9. 装饰 / Decorations](#9-装饰--decorations)
- [10. 战利品 / Loot](#10-战利品--loot)
- [11. 玩法配方 / Playstyle Recipes](#11-玩法配方--playstyle-recipes)
- [12. 扩展 API / Extension API](#12-扩展-api--extension-api)
- [13. attrs 共享上下文 / Shared attrs](#13-attrs-共享上下文--shared-attrs)
- [14. HimDSL 脚本 / Scripting](#14-himdsl-脚本--scripting)
- [15. 常见问题 / FAQ](#15-常见问题--faq)
- [16. 已知限制 / Known Limitations](#16-已知限制--known-limitations)

---

## 1. 产品定位 / Positioning

HimDungeons 是一个 **程序化地牢生成器**：它不预置固定地图，而是把「房间原理图 + 单文件配置」组合成可重玩的地牢实例，支持多人、计时、Boss、奖励、排行榜与脚本化玩法。
HimDungeons is a **procedural dungeon generator**: instead of fixed maps, it composes reusable room schematics plus single-file configuration into replayable dungeon instances, with multiplayer, timers, bosses, rewards, leaderboards, and scripted gameplay.

它面向三类用户：**服主**（改配置就能开新玩法）、**地图作者**（做房间/装饰原理图）、**开发者**（用 API / 钩子 / HimDSL 深度定制）。
It targets three audiences: **server owners** (new gameplay by editing config), **map makers** (room / decoration schematics), and **developers** (deep customization via API, hooks, and HimDSL).

设计原则是「**内容便宜、扩展安全、运行不卡服**」：世界池复用、异步生成、NMS 直写粘贴、快照式 GUI，都是为了把成本压到最低。
The design principles are "**cheap content, safe extension, no server lag**": world pooling, async generation, NMS direct paste, and snapshot-based GUI all exist to minimize cost.

---

## 2. 快速开始 / Quick Start

1. 把 `HimDungeons-6.0.jar` 放进 `plugins/`，启动一次服务器生成默认配置。
Place `HimDungeons-6.0.jar` into `plugins/`, start the server once to generate the default configuration.
2. 创建第一个地牢：`/dg create mydungeon`。
Create your first dungeon: `/dg create mydungeon`.
3. 用 `/dg edit` 打开编辑器，往 `rooms/` 里放房间原理图与 `.yml`，配置门、箱子、出生点。
Use `/dg edit` to open the editor, put room schematics and `.yml` files into `rooms/`, and configure doors, chests, and spawn points.
4. 启动：`/dg start mydungeon`，或打开启动 GUI 点击地牢。
Start it with `/dg start mydungeon`, or open the start GUI and click the dungeon.
5. 需要脚本玩法时，把 `.himdsl` 放进 `plugins/HimDungeons/himdsl/`，用 `/dg script run <路径>` 执行。
For scripted gameplay, put `.himdsl` files into `plugins/HimDungeons/himdsl/` and run them with `/dg script run <path>`.

依赖：Paper/Spigot 1.20+（推荐 Paper），Java 21。可选软依赖：PlaceholderAPI、Vault、Parties、Slimefun、MythicMobs、HimDSL。
Requirements: Paper/Spigot 1.20+ (Paper recommended), Java 21. Optional soft-dependencies: PlaceholderAPI, Vault, Parties, Slimefun, MythicMobs, HimDSL.

---

## 3. 目录结构 / File Layout

```
plugins/HimDungeons/
├─ config.yml                 # 全局配置 / global config
├─ lang/                      # 语言文件 / language files
├─ <dungeon>/                 # 一个地牢 / one dungeon
│  ├─ config.yml              # 地牢配置 / dungeon config
│  ├─ rooms/                  # 房间原理图 + 配置 / schematics + room yml
│  ├─ decorations/            # 装饰原理图 / decoration schematics
│  └─ code/                   # 地牢脚本（启动时自动跑）/ dungeon scripts
└─ himdsl/                    # 内置脚本根目录 / embedded script root
   └─ onServerLoad.himdsl     # 启动时自动执行（可选）/ optional
```

世界池世界名为 `himdungeons_pool_<dungeon>_<id>`，实例世界名由配置 `fileName` 决定。
Pool worlds are named `himdungeons_pool_<dungeon>_<id>`; instance world names come from `fileName`.

---

## 4. 命令 / Commands

主命令 `/himdungeons`，别名 `/dungeon`、`/dg`。
Main command `/himdungeons`, aliases `/dungeon`, `/dg`.

| 命令 / Command | 说明 / Description | 权限 / Permission |
|---|---|---|
| `/dg start <dungeon> [mode]` | 启动地牢 / start a dungeon | `himdungeons.start` |
| `/dg leave` | 离开地牢 / leave | `himdungeons.leave` |
| `/dg edit` | 打开编辑 GUI / open editor GUI | `himdungeons.admin` |
| `/dg create <name>` | 创建地牢 / create a dungeon | `himdungeons.admin` |
| `/dg reload [dungeon]` | 重载配置 / reload config | `himdungeons.admin` |
| `/dg list` | 列出地牢 / list dungeons | `himdungeons.admin` |
| `/dg kick <player>` | 踢出玩家 / kick a player | `himdungeons.admin` |
| `/dg forceend` | 强制结束 / force end | `himdungeons.admin` |
| `/dg validate` | 校验配置 / validate config | `himdungeons.admin` |
| `/dg lang <code>` | 切换语言 / switch language | `himdungeons.admin` |
| `/dg setlobby` | 设置大厅 / set lobby | `himdungeons.admin` |
| `/dg leaderboard` | 排行榜 GUI / leaderboard GUI | `himdungeons.start` |
| `/dg stats` | 统计信息 / statistics | `himdungeons.admin` |
| `/dg instances` | 运行实例管理 / running instances | `himdungeons.admin` |
| `/dg migrate` | 配置迁移 / migrate config | `himdungeons.admin` |
| `/dg pool regen` | 重建世界池 / regenerate world pool | `himdungeons.admin` |
| `/dg script <run\|list\|level\|reload\|debug\|code>` | HimDSL 脚本 / scripts | `himdungeons.admin` |
| `/dg debug clear` | 清除调试可视化 / clear debug visuals | `himdungeons.admin` |
| `/dg blockpos` | 显示选区坐标 / show selection pos | `himdungeons.admin` |
| `/dg help` | 帮助 / help | `himdungeons.start` |

脚本子命令 / script subcommands：`run <路径> [参数]`、`list`、`level <路径> <normal|sandbox|trusted>`、`reload`、`debug on|off`、`code on|off`。
Script subcommands: `run <path> [args]`, `list`, `level <path> <normal|sandbox|trusted>`, `reload`, `debug on|off`, `code on|off`.

---

## 5. 权限 / Permissions

| 节点 / Node | 默认 / Default | 说明 / Description |
|---|---|---|
| `himdungeons.start` | true | 启动地牢 / start dungeons |
| `himdungeons.leave` | true | 离开地牢 / leave dungeons |
| `himdungeons.admin` | op | 管理父节点 / admin parent |
| `himdungeons.admin.gui` | op | 只读管理 GUI / read-only GUI |
| `himdungeons.admin.edit` | op | 修改配置 / edit config |
| `himdungeons.admin.world` | op | 世界池 / 强制结束 / pool & force end |
| `himdungeons.script.edit` | op | 编辑脚本（还需 OP + 创造）/ edit scripts (needs OP + Creative) |

脚本编辑的硬性条件：**OP + 创造模式 + `himdungeons.script.edit` + `himdungeons.admin`**。
Hard requirements for script editing: **OP + Creative + `himdungeons.script.edit` + `himdungeons.admin`**.

---

## 6. 全局配置 / Global Config

`plugins/HimDungeons/config.yml` 主要字段 / key fields：

| 字段 / Key | 说明 / Description |
|---|---|
| `configVersion` | 配置版本，升级自动迁移 / auto-migrated |
| `lang` | 默认语言 `zh_CN` / `en_US` / default language |
| `language.useClientLocale` | 按客户端 locale 选语言 / pick by client locale |
| `msgPrefix` | 全局消息前缀 / global message prefix |
| `generateCooldown` | 生成冷却秒数 / generation cooldown |
| `scanAndRegisterNewRooms` | 自动扫描新房间 / auto-scan new rooms |
| `worldPool` | 世界池开关与上限 / pool toggle and cap |
| `pasteSpeed` | 每 tick 粘贴方块数 / blocks per tick |
| `schematic.fastPaste` | NMS 快速粘贴 / NMS fast paste |
| `himdsl.book.page-mode` | 书页分页 `safe` / `compact` / book pagination |

升级后无需删除语言文件：缺失的 key 会在启动或 `/dg reload` 时自动补齐（只增不覆盖）。
No need to delete language files after upgrades: missing keys are merged automatically on startup or `/dg reload` (add-only).

---

## 7. 地牢配置 / Dungeon Config

`plugins/HimDungeons/<dungeon>/config.yml`，核心节点 `dungeonInstance`。
`plugins/HimDungeons/<dungeon>/config.yml`, core section `dungeonInstance`.

| 字段 / Key | 说明 / Description |
|---|---|
| `displayName` / `fileName` | 显示名 / 世界名 |
| `msgPrefix` | 实例消息前缀 / instance prefix |
| `minRoomAmount` / `maxRoomAmount` | 房间数范围 / room count range |
| `dfsMaxDeep` / `useBfsCheck` | 生成深度 / 连通性校验 |
| `structureChoose` | 房间权重表 `name: weight` / room weights |
| `startToBossRoomAmmount` | 起点到 Boss 的距离 / start-to-boss distance |
| `allowRoomReuse` / `allowDoorReuse` | 房间 / 门复用 |
| `time` / `dungeonTime` | 实例存活 / 通关时限（秒）/ lifetime / time limit |
| `difficulty` / `allowMobs` | 难度 / 允许生物 |
| `bossType` / `bossNbt` / `useMythicMobs` | Boss 配置 / boss config |
| `keepInventory` / `respawnMode` | 死亡保留背包 / 重生方式 |
| `lobby` | 大厅坐标 / lobby location |
| `rewards` | 通关奖励 / clear rewards |
| `scaleByPartySize` | 按队伍人数缩放 / scale by party size |
| `timeoutAction` / `failurePenalty` | 超时行为 / 失败惩罚 |
| `bossBar` / `roomProgress` / `enterTitle` | 表现层 / presentation |

完整字段以 `example_dungeon/config.yml` 为准。
See `example_dungeon/config.yml` for the full field list.

---

## 8. 房间配置 / Room Config

每个房间由「原理图 + 同名 `.yml`」组成，例如 `combat1.schem` + `combat1.yml`。
Each room is a schematic plus a same-named `.yml`, e.g. `combat1.schem` + `combat1.yml`.

```yaml
type: normal            # normal / start / boss / fallback
use:
  inStart: false
  inMainPath: true
  inBranch: true
  inBoss: false
  inFallback: false
doors:
  - x: 20
    y: 1
    z: 10
    facing: x+        # x+ / x- / z+ / z-
    type: default
    weight: 10
    target: combat2   # 可选：指定目标房间 / optional
chests:
  loot: 1 DIAMOND_BLOCK 32
spawn: [10, 65, 10]
checkpoint: [10, 65, 10]
decorations:
  - id: pillar
    structure: pillar
    probability: 0.4
    positions: [[5, 64, 5]]
    replace: false
    conflicts: [torch]
    requires: [floor]
blockEntities:
  - x: 5
    y: 64
    z: 5
    data: BASE64_NBT
```

`type` 决定房间在玩法中的阶段；`use` 决定它出现在主路径、支线、Boss 区还是兜底。
`type` decides the gameplay stage; `use` decides whether it appears on the main path, branches, boss area, or as fallback.

---

## 9. 装饰 / Decorations

装饰原理图放在 `<dungeon>/decorations/`，在房间 `.yml` 的 `decorations` 列表里引用。
Decoration schematics live in `<dungeon>/decorations/` and are referenced from the room `.yml` `decorations` list.

| 字段 / Key | 说明 / Description |
|---|---|
| `id` | 装饰唯一 id / unique id |
| `structure` | 原理图文件名 / schematic name |
| `probability` | 生成概率 0~1 / spawn chance |
| `positions` | 相对坐标列表 / relative positions |
| `replace` | 是否替换已有方块 / replace existing |
| `conflicts` | 互斥 id / mutually exclusive ids |
| `requires` | 前置条件（房间/装饰 id）/ prerequisites |

GUI 编辑器支持可视化摆放装饰，并编辑 allow / deny 规则。
The GUI editor supports visual placement and editing allow / deny rules.

---

## 10. 战利品 / Loot

`chests.loot` 每行格式为 `chance material amount [enchantments]`，由 `ChestFill` 钩子可在写入前改写。
`chests.loot` lines use `chance material amount [enchantments]`; the `ChestFill` hook can rewrite them before insertion.

```yaml
chests:
  loot: 100 IRON_INGOT 8
  loot: 50 GOLDEN_APPLE 1
  loot: 10 DIAMOND_SWORD 1 sharpness=5
```

---

## 11. 玩法配方 / Playstyle Recipes

| 玩法 / Playstyle | 关键配置 / Key Config |
|---|---|
| Roguelike 爬塔 / tower climb | `structureChoose` + `respawnMode: checkpoint` |
| 多人副本 / raid | `allowParties` + `scaleByPartySize` |
| 限时挑战 / timed run | `dungeonTime` + `timeoutAction` |
| 解谜 / puzzle | `BlockInteract` 钩子 + `blockMarks` |
| 守点 / defense | `allowMobs` + `maxMobsPerRoom` |
| 自定义 Boss / boss fight | `bossType` + `bossNbt` + `BossSpawn` 钩子 |
| 剧情推进 / story | 房间脚本 + `ObjectiveComplete` 事件 |
| 赛季排行 / season rank | `storage` 分桶 + PlaceholderAPI |

同一个地牢目录可以被复制成多个玩法，只改 `config.yml` 即可。
One dungeon folder can be cloned into multiple playstyles by only changing `config.yml`.

---

## 12. 扩展 API / Extension API

### 12.1 Bukkit 事件 / Events

包 `com.him.dungeons.api.event`，共 14 个事件；可取消事件继承 `CancellableHimDungeonsEvent`。
Package `com.him.dungeons.api.event`, 14 events; cancellable ones extend `CancellableHimDungeonsEvent`.

| 事件 / Event | 触发时机 / When | 可取消 / Cancellable |
|---|---|---|
| `PlayerEnterDungeonEvent` | 玩家进入前 / before enter | ✅ |
| `PlayerLeaveDungeonEvent` | 玩家离开前 / before leave | ✅ |
| `DungeonReadyEvent` | 实例就绪、传送前 / ready | ❌ |
| `DungeonFinishEvent` | 结算完成、奖励已发 / finished | ❌ |
| `DungeonBossSpawnEvent` | Boss 生成、注册前 / boss spawn | ✅（可替换实体 / can replace） |
| `DungeonBossDefeatEvent` | Boss 死亡 / boss defeated | ❌ |
| `DungeonBlockInteractEvent` | 玩家交互方块 / interact | ✅ |
| `DungeonBlockPlaceEvent` | 玩家放置方块 / place | ✅ |
| `DungeonBlockBreakEvent` | 玩家破坏方块 / break | ✅ |
| `DungeonEntityDeathEvent` | 实体死亡 / entity death | ✅ |
| `DungeonRegionEnterEvent` | 进入房间区域 / region enter | ❌ |
| `DungeonRegionLeaveEvent` | 离开房间区域 / region leave | ❌ |
| `DungeonObjectiveCompleteEvent` | 主目标完成 / objective complete | ❌ |
| `DungeonObjectiveFailEvent` | 主目标失败 / objective fail | ❌ |

```java
@EventHandler
public void onEnter(PlayerEnterDungeonEvent e) {
    if (e.getPlayer().hasPermission("vip.skip")) return;
    e.setCancelled(true);   // 否决进入 / deny entry
}
```

### 12.2 钩子 / Hooks

包 `com.him.dungeons.api.hook`，共 30 个钩子，按 L1~L5 分级；通过 `DungeonHookRegistry` 注册。
Package `com.him.dungeons.api.hook`, 30 hooks in levels L1–L5, registered via `DungeonHookRegistry`.

| 级别 / Level | 钩子 / Hooks |
|---|---|
| L1 实例 / instance | `BeforeCreateWorld`、`AfterCreateWorld`、`BeforeGenerate`、`AfterGenerate`、`BeforePaste`、`AfterPaste`、`DungeonReady`、`BeforeDestroy`、`AfterDestroy` |
| L2 房间 / room | `RoomSelect`、`RoomPlaced`、`RoomPasted`、`ChestFill`、`BlockInteract`、`BlockPlace`、`BlockBreak`、`EntityDeath`、`RegionEnter`、`RegionLeave` |
| L3 玩家 / player | `BeforeEnter`、`AfterEnter`、`BeforeLeave`、`AfterLeave`、`Finish`、`Offline`、`Online` |
| L4 Boss | `BossSpawn`、`BossDefeat` |
| L5 目标 / objective | `ObjectiveComplete`、`ObjectiveFail` |

同一事件按注册顺序执行；单个钩子抛异常会被隔离，不影响主流程与其他钩子。
Hooks run in registration order; an exception in one hook is isolated and does not affect the main flow.

```java
HimDungeons plugin = HimDungeons.getInstance();

DungeonHooks.RoomSelect selector = ctx -> {
    if (ctx.poolType.equals("normal") && ctx.dungeon.attrs.containsKey("noCombat")) {
        ctx.rejected = true;          // 否决候选 / reject candidate
    }
};
plugin.getHookRegistry().onRoomSelect(selector);

// 卸载 / unregister
plugin.getHookRegistry().offRoomSelect(selector);
```

### 12.3 DungeonAPI

静态便捷方法，对非地牢玩家安全返回（null / false / 0）。
Static helpers, safe for players not in a dungeon (null / false / 0).

```java
import com.him.dungeons.api.DungeonAPI;

if (DungeonAPI.inDungeon(player)) {
    DungeonAPI.markObjectiveComplete(player);          // 完成主目标
    DungeonAPI.completeSubObjective(player, "lever");  // 子目标
    int diamonds = DungeonAPI.countBlocks(player, Material.DIAMOND_BLOCK);
    DungeonAPI.markBlock(player, loc, "plate");        // 方块标记
    DungeonAPI.addMobsKilled(player, 10);              // 外部汇报统计
    DungeonAPI.failDungeon(player, "time out");        // 失败
}
```

### 12.4 BossAPI

供脚本 / 外部查询 Boss 位置与血量。
Query boss position and health from scripts or other plugins.

```java
import com.him.dungeons.api.BossAPI;

double hp = BossAPI.getBossHealth(player);
String world = BossAPI.getBossWorld(player);
double x = BossAPI.getBossX(player);
```

### 12.5 PlaceholderAPI

标识 `himdungeons`，高频变量读内存快照，不卡主线程。
Identifier `himdungeons`; hot placeholders read an in-memory snapshot.

| 占位符 / Placeholder | 含义 / Meaning |
|---|---|
| `%himdungeons_in_dungeon%` | 是否在地牢 / in dungeon |
| `%himdungeons_dungeon_name%` | 地牢名 / dungeon name |
| `%himdungeons_remaining_seconds%` | 剩余秒数 / seconds left |
| `%himdungeons_room_progress%` | 房间进度 `done/total` |
| `%himdungeons_team_size%` | 队伍人数 / team size |
| `%himdungeons_boss_hp_percent%` | Boss 血量百分比 / boss HP % |
| `%himdungeons_wins_<dungeon>%` | 通关次数 / wins |
| `%himdungeons_runs_<dungeon>%` | 总场次 / runs |
| `%himdungeons_fastest_<dungeon>%` | 最快纪录 / fastest |
| `%himdungeons_rank_fastest_<dungeon>%` | 最快排名 / fastest rank |
| `%himdungeons_rank_wins_<dungeon>%` | 胜场排名 / wins rank |

---

## 13. attrs 共享上下文 / Shared attrs

`DungeonContext.attrs` 是钩子之间**唯一推荐的共享状态通道**，线程安全，生命周期与实例一致。
`DungeonContext.attrs` is the **recommended shared-state channel** between hooks: thread-safe, with the same lifetime as the instance.

```java
// 写入 / write
ctx.attrs.put("boss_defeated", true);
ctx.attrs.put("difficultyTier", 3);

// 读取 / read
Object v = ctx.attrs.get("difficultyTier");
boolean done = Boolean.TRUE.equals(ctx.attrs.get("boss_defeated"));
```

约定：key 用 `snake_case`，只放可序列化的小对象；不要用它传递实体 / 世界等不可变引用。
Convention: use `snake_case` keys and small serializable values; never store entities or worlds here.

---

## 14. HimDSL 脚本 / Scripting

内置脚本引擎（原生 HimDSL 存在时自动休眠，零冲突），脚本目录 `plugins/HimDungeons/himdsl/`。
The embedded scripting engine (sleeps automatically when native HimDSL is present, zero conflict); scripts live in `plugins/HimDungeons/himdsl/`.

Other HimDSL Wiki [click](https://github.com/HimxhMC/HimDSL/wiki)

### 14.1 结构体 / Structs

```hs
struct Base {
    int a;
    { a = 1; }                       // 初始化块 / initializer block
    Base() { a = 2; }
    Base(int v) { this(); a = v; }   // this() 委托 / delegate
    ~Base() { }                      // 析构 / destructor
    int calc() { return a; }
};

struct Mid extends Base {
    int b;
    Mid(int v) { super(v); b = 2; }  // super(...) 构造链
    int calc() { return super.calc() + b; }
};

struct Leaf extends Mid, java.util.Observer {   // 多继承 / multiple inheritance
    int c;
    Leaf(int v) { super(v); c = 3; }
    int calc() { return super.calc() + c; }
};

int main() {
    Leaf l = new Leaf(10);
    print("calc=" + l.calc());       // 15
    return 0;
}
```

支持：构造函数、`this()`、`super(...)`、`super.method()`、`~Type()` 析构、初始化块、多继承、菱形去重、函数式接口适配（JDK Proxy）。
Supports constructors, `this()`, `super(...)`, `super.method()`, `~Type()` destructors, initializer blocks, multiple inheritance, diamond deduplication, and functional-interface adaptation (JDK Proxy).

### 14.2 内置函数 / Builtins

`print` / `say` / `runScript`（同步）/ `runAsync`（后台单线程）/ `runcmd` / `sleep` / 数学与字符串函数 / `vector` / `set` / `map` / 文件读写等。
`print`, `say`, `runScript` (sync), `runAsync` (background single thread), `runcmd`, `sleep`, math & string helpers, `vector`, `set`, `map`, file IO, and more.

### 14.3 自动化 / Automation

- 地牢启动自动执行 `<dungeon>/code/**/*.himdsl`。
- 服务器启动 40 tick 后执行 `himdsl/onServerLoad.himdsl`（存在才跑）。
- 删除 `onServerLoad.himdsl` 即可关闭启动自动执行。
Dungeon start auto-runs `<dungeon>/code/**/*.himdsl`; server start runs `himdsl/onServerLoad.himdsl` after 40 ticks if present. Delete that file to disable it.

### 14.4 安全 / Security

内置版强制禁用 `Runtime` / `ProcessBuilder` / `System` / `Thread` / `ClassLoader` / 反射 / `java.net.*` / `javax.*` / `sun.*`，不受 `trusted` 或配置影响。
The embedded edition hard-blocks `Runtime`, `ProcessBuilder`, `System`, `Thread`, `ClassLoader`, reflection, `java.net.*`, `javax.*`, `sun.*`, regardless of `trusted` or config.

---

## 15. 常见问题 / FAQ

**Q：升级后提示 Missing lang key？**
A：启动或 `/dg reload` 会自动补齐，无需删除语言文件。
**Q: Missing lang key after upgrade?**
A: It is merged automatically on startup or `/dg reload`; do not delete language files.

**Q：脚本书本打不开？**
A：需要 OP + 创造 + `himdungeons.script.edit` + `himdungeons.admin`；若客户端不直接打开，书本会进入背包，右键即可。
**Q: The script book does not open?**
A: Requires OP + Creative + `himdungeons.script.edit` + `himdungeons.admin`; if it does not open directly, the book is placed in your inventory — right-click it.

**Q：房间没被生成？**
A：检查 `use` 与 `structureChoose` 权重，`size` 必须能放进原理图。
**Q: A room is not generated?**
A: Check `use` and `structureChoose` weights, and make sure `size` fits the schematic.

**Q：如何只改玩法不动代码？**
A：复制地牢目录，只改 `config.yml`；复杂逻辑用 `<dungeon>/code` 脚本。
**Q: How to change gameplay without code?**
A: Clone the dungeon folder and edit `config.yml`; put complex logic in `<dungeon>/code` scripts.

---

## 16. 已知限制 / Known Limitations

- 脚本异步线程中不要操作世界 / 实体（非线程安全）。
- 内置版 `java.io` / `java.nio` 的读操作未纳入 FS 能力检查。
- 书本分页 `safe` 模式约 14 字符/行，长脚本页数较多；超过 100 页会截断。
- 语言文件保存不保留注释（只增不覆盖 key）。
- 打包名 `HimDungeons-6.0.jar`，旧 `...SNAPSHOT.jar` 不再使用。

Async script threads must not touch worlds/entities (not thread-safe). The embedded edition does not gate `java.io`/`java.nio` reads behind FS capabilities. `safe` pagination is ~14 chars/line and truncates beyond 100 pages. Language-file saves do not preserve comments (keys are add-only). The artifact is `HimDungeons-6.0.jar`; older `...SNAPSHOT.jar` builds are obsolete.