# 任务（Quest）插件

> 插件名 `CustomRPG-Quest`，类型为玩法增补插件，一句话定位：用 YAML 定义主线、支线和每日任务，通过击杀、收集、对话、区域、副本五类目标驱动进度，并把结果同步到 L 键成就页。

## 职责

- 读取 `quests.yml` 任务表、`npcs.yml` NPC 注册表和运行参数 `config.yml`。
- 管理任务状态机：未接取、进行中、已完成待领取、已领取。
- 支持 `KILL`、`COLLECT`、`TALK`、`REGION`、`DUNGEON` 五类目标；能力不足时隐藏相关任务。
- 处理 NPC 接取/交付、对话、任务菜单不可用时的文本兜底，以及右键问候防刷屏。
- 处理前置任务、章节、等级、每日重置、自动接取、放弃规则和任务奖励。
- 用 `packetevents` 把主线/支线任务同步到客户端 L 键成就页；每日任务不进入该页。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时不启用；命令注册表、经济、物品、待领取箱、菜单、等级、服务和玩家数据都来自核心。 |
| 软依赖 | `MythicMobs` | TALK 目标与 MythicMobs NPC 交互需要；缺失时含 `TALK` 的任务会隐藏、不能接。 |
| 软依赖 | `WorldGuard` | `REGION` 目标需要区域服务；缺失时含 `REGION` 的任务会隐藏、不能接。 |
| 软依赖 | `CustomRPG-Dungeon` | `DUNGEON` 目标通过通关事件推进；缺失事件类时含副本目标的任务会隐藏、不能接。 |
| 软依赖 | `packetevents` | 用于 L 键动态成就页；缺失时任务本体可运行，但成就页同步不可用。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 命令在拿到 `CoreApi` 后注册；与 Dungeon 是软协作，不要求谁先加载。 |
| `config.yml` 非法 | 只 WARN 并回落默认值 | 运行参数写坏不阻止启动。 |
| `quests.yml` / `npcs.yml` 非法 | 启动时对应表为空；重载保留旧表 | 启动会记录 SEVERE；`/crpg admin quest reload` 失败时不会替换正在使用的任务。 |
| 软能力缺失 | 任务级灰显/隐藏降级 | 含 `TALK`、`REGION`、`DUNGEON` 的任务在能力不可用时不会显示、不能接取。 |

## 命令

任务命令挂在核心 `/crpg` 下，`quest` 与 `admin quest` 都由 Quest 注册。中文子命令是正式别名，不是临时兼容。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg quest` | 打开任务列表界面 | `customrpg.quest` |
| `/crpg quest list`、`/crpg quest 列表` | 打开全部任务列表 | `customrpg.quest` |
| `/crpg quest main`、`/crpg quest 主线` | 只打开主线任务 | `customrpg.quest` |
| `/crpg quest side`、`/crpg quest 支线` | 只打开支线任务 | `customrpg.quest` |
| `/crpg quest daily`、`/crpg quest 每日` | 只打开每日任务 | `customrpg.quest` |
| `/crpg quest accept <任务id>`、`/crpg quest 接取 <任务id>` | 接取任务；若配置了 `start-npc`，会要求先与 NPC 对话 | `customrpg.quest` |
| `/crpg quest abandon <任务id>`、`/crpg quest 放弃 <任务id>` | 放弃允许放弃的任务；主线通常默认不可放弃 | `customrpg.quest` |
| `/crpg quest progress [任务id]`、`/crpg quest 进度 [任务id]` | 查看单个任务或全部进行中任务的目标进度 | `customrpg.quest` |
| `/crpg quest sync`、`/crpg quest 同步` | 强制重新同步自己的 L 键成就页 | `customrpg.quest` |
| `/crpg admin quest reload` | 重载 `quests.yml` 与 `npcs.yml`，并同步在线玩家成就页 | `customrpg.admin.quest` |
| `/crpg admin quest sync [玩家]` | 强制同步指定在线玩家的成就页；不写玩家时同步全部在线玩家 | `customrpg.admin.quest` |

行为要点：

- 有 `start-npc` 的任务不能直接从命令接取，命令只提示去找 NPC；没有 `start-npc` 时命令可直接接取。
- 有 `end-npc` 的任务目标达成后停在 `COMPLETED`，必须右键结束 NPC 交付才能领奖。
- NPC 菜单可用时右键会弹出接取/进行中/可交付菜单；菜单服务不可用时自动按“交付可交付任务、接取可接任务”的文本兜底。
- NPC 问候语对同一玩家有约 1.5 秒防刷屏。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.quest` | `true` | 查看列表、接取/放弃任务、查看进度和使用 NPC 任务菜单 | 给普通玩家组；没有该节点 `/crpg quest` 及全部玩家子命令不可用。 |
| `customrpg.admin.quest` | `op` | 重载任务/NPC 定义、强制同步成就页 | 只给任务运维；对应 `/crpg admin quest reload` 和 `sync`。 |

两个节点没有 `children`。NPC 任务菜单和命令接取都受 `customrpg.quest` 控制，不额外开“对话权限”。

## 配置

### `config.yml`

本文件只放运行参数。任何一项非法/缺失都只 WARN 并回落默认值，不阻止插件启动；它不会在 `/crpg admin quest reload` 时重新读取，修改后应重启或重新启用插件。

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `storage.folder` | `progress` | 进度文件目录，相对 `plugins/CustomRPG-Quest/` | 空白回落 `progress`；每玩家文件名为 `<uuid>.dat`。 |
| `collect.scan-interval-ticks` | `40` | 持有型 `COLLECT` 背包扫描间隔 | 整数 tick，最低 clamp 到 5；40 tick 约 2 秒。 |
| `payout.retry-ticks` | `200` | 已完成待领取奖励自动重试间隔 | 整数 tick，最低 clamp 到 20；默认约 10 秒。 |
| `item-fallbacks` | 五项新手装备映射 | 核心没有对应物品模板时，用原版材质兜底奖励物品 | 映射 `模板id: 材质名`；默认 `starter_sword_t1: IRON_SWORD` 等五项。 |
| `dungeon.clear-event-classes` | 候选事件类列表 | 用于反射订阅 Dungeon 通关事件 | 默认依次尝试 `com.customrpg.addon.dungeon.event.DungeonClearEvent`、`...api.DungeonClearEvent`、`...DungeonClearEvent`。 |

### `npcs.yml`

顶层必须是 `npcs` 配置段，NPC id 是 `npcs` 下的键。NPC id 必须匹配小写字母、数字、下划线和连字符，长度 2–64。

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `name` | NPC id | 界面上的中文显示名 | 字符串。 |
| `mythic-id` | NPC id | 绑定的 MythicMobs 内部名 | 字符串；可用于 `start-npc` / `end-npc` / `TALK` 匹配。 |
| `title` | 空串 | 头衔/职业描述 | 字符串。 |
| `location` | 空串 | 位置提示 | 字符串，例如“新手村广场”。 |
| `icon` | `VILLAGER_SPAWN_EGG` | 界面图标材质或物品 id | 非空字符串。 |
| `greeting` | 空列表 | 无任务交互时右键 NPC 的问候语 | 文本列表，可多行。 |

```yaml
npcs:
  npc_guide:
    name: 新手向导·林川
    mythic-id: mm_npc_guide
    title: 新手村向导
    location: 新手村广场
    icon: COMPASS
    greeting:
      - 欢迎来到这片大陆，冒险者！
      - 有需要帮忙的事情可以随时找我聊聊。
```

### `quests.yml`

顶层是 `quests` 配置段，任务 id 是 `quests` 下的键；必须是小写字母、数字、下划线、连字符，长度 2–64。

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `name` | 任务 id | 任务显示名 | 字符串。 |
| `description` | 空列表 | 列表/详情描述 | 文本列表。 |
| `repeat` | `ONCE` | 完成次数口径 | `ONCE` / `DAILY`；`DAILY` 按北京时间重置。 |
| `starter` | `false` | 是否新手起始任务 | 不能为 `DAILY`，不能包含 `DUNGEON` 目标。 |
| `category` | 依规则推断 | 主线/支线/每日分类 | `MAIN` / `SIDE` / `DAILY`；未写时：`DAILY` 的 repeat 归 DAILY，`starter: true` 归 MAIN，其余 SIDE。 |
| `chapter` | 空串 | 章节标签 | 字符串，用于任务列表分组/展示。 |
| `prerequisites` | 空列表 | 前置任务 id 列表 | 前置必须存在，不能自引或成环；必须处于 `CLAIMED`，仅有目标完成不算。 |
| `min-level` | `0` | 接取最低等级 | 整数；读取等级服务失败时按 0 处理。 |
| `auto-accept` | `false` | 完成后是否自动接取后续任务 | 布尔值；只对满足条件的新手/后续任务有效。 |
| `hidden-until-unlocked` | `false` | 未解锁前是否隐藏 | 布尔值；隐藏不等于永远不可见，解锁条件满足后出现。 |
| `abandonable` | 主线为 `false`，其他为 `true` | 是否允许放弃 | 布尔值；`MAIN` 默认不可放弃。 |
| `start-npc` | 空串 | 接取任务的 NPC | 支持 `npcs.yml` 的 NPC id 或 MythicMobs 内部名；配置后命令接取会转交 NPC。 |
| `start-dialogue` | 空列表 | 接取时的 NPC 对话 | 文本列表。 |
| `end-npc` | 空串 | 交付/领奖 NPC | 支持 NPC id 或 MythicMobs 内部名；配置后目标完成不会自动领奖。 |
| `end-dialogue` | 空列表 | 交付时的 NPC 对话 | 文本列表。 |
| `icon` | 空串 | 界面图标材质/物品 id | 字符串。 |
| `frame` | `TASK` | 成就框样式 | `TASK` / `GOAL` / `CHALLENGE`。 |
| `x` | 不设置 | 工坊画布/L 键横向坐标 | 可省略，自动排布。 |
| `y` | 不设置 | 工坊画布/L 键纵向坐标 | 可省略，自动排布。 |
| `objectives` | 无，必填 | 目标列表 | 必须非空；每项是一张目标映射。 |
| `reward` | 不配置 | 完成任务奖励 | 可选，见下表。 |

### `objectives[]`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `type` | 无，必填 | 目标类型 | `KILL` / `COLLECT` / `TALK` / `REGION` / `DUNGEON`。 |
| `target` | 无，必填 | 目标标识 | 见下方各类型说明。 |
| `amount` | `1` | 需要完成的数量 | 正整数；默认 1。 |
| `consume` | `false` | `COLLECT` 是否为“交出型” | 布尔值；默认是持有型，只检查背包数量。 |
| `fallback-target` | 不配置 | KILL 的原版兜底目标 | 只允许 KILL；非空字符串；按 `vanilla:<实体>` 解析。 |

各目标类型：

| 类型 | `target` 写法 | 推进方式 |
|---|---|---|
| `KILL` | MythicMobs 内部名，或 `vanilla:<实体类型名>` | 击杀匹配实体；可配 `fallback-target`，主目标未命中时按原版兜底。 |
| `COLLECT` | 核心物品模板 id，或 `vanilla:<材质名>` | 定时扫描背包；`consume: false` 为持有型，`true` 为交给 NPC/交付时消耗的收集型。 |
| `TALK` | MythicMobs 内部名或 `npcs.yml` 的 NPC id | 右键对应 MythicMobs NPC，推进一次。 |
| `REGION` | WorldGuard 区域 id | 玩家进入/处于指定区域时推进；缺 WorldGuard 或核心区域服务时任务不可用。 |
| `DUNGEON` | 副本 id | 收到 Dungeon 通关事件后推进；缺 Dungeon 事件类时任务不可用。 |

能力门槛：

- `TALK` 依赖 MythicMobs；`REGION` 依赖 WorldGuard 与核心 `RegionService`；`DUNGEON` 依赖可用的通关事件。
- 只要任务包含当前不可用的目标类型，任务就不会显示、不能接取，避免玩家接下一个永远无法完成的任务。
- `KILL`/`COLLECT` 的 `vanilla:` 目标不依赖对应软插件。

### `reward`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `gold` | `0` | 金币奖励 | 非负数字，按 0.01 单位保存；0 表示不发。 |
| `exp` | `0` | 等级经验奖励 | 非负有限数字；0 表示不发。 |
| `items` | 空列表 | 物品奖励 | 每项 `{template, amount}`；`template` 必填，`amount` 默认 1 且必须大于 0。 |

```yaml
quest_starter_supply:
  name: 新手补给
  category: MAIN
  chapter: 第一章·初入大陆
  repeat: ONCE
  starter: true
  abandonable: false
  icon: IRON_SWORD
  frame: GOAL
  x: 1.5
  y: 0.0
  objectives:
    - { type: KILL, target: "vanilla:ZOMBIE", amount: 8 }
    - { type: COLLECT, target: "vanilla:ROTTEN_FLESH", amount: 16 }
  reward:
    gold: 50
    exp: 20
    items:
      - { template: starter_sword_t1, amount: 1 }
```

## 数据与持久化

Quest 不写 MySQL 表，进度落文件：

| 路径 | 内容 | 写入/恢复方式 |
|---|---|---|
| `plugins/CustomRPG-Quest/progress/<uuid>.dat`（默认目录） | 每玩家全部任务进度 | 一行一条 `key=value`；先写临时文件再原子替换；单线程 I/O 队列。 |
| `plugins/CustomRPG-Quest/progress/progress-archive/<uuid>.jsonl` | 完成超过 30 天的归档记录 | 主文件超过 256KB 或已完成记录超过 300 条时触发；一行一个 JSON。 |

主文件字段：

```text
version=1
quest.quest_starter_supply.state=CLAIMED
quest.quest_starter_supply.daily-date=
quest.quest_starter_supply.completed-at=1733560000000
quest.quest_starter_supply.updated-at=1733560000000
quest.quest_starter_supply.progress.KILL|vanilla:ZOMBIE=8
```

- `state`：`ACTIVE` / `COMPLETED` / `CLAIMED`（以及内部可出现的其他状态）；玩家可见主链路是“未接取 → ACTIVE → COMPLETED → CLAIMED”。
- `daily-date`：每日任务的最近一次日期窗口。
- `completed-at` / `updated-at`：完成和最后更新时间，用于归档与诊断。
- `progress.<目标键>`：每个目标独立的计数；目标键由类型与 target 组成，升级配置时应保持 target 稳定，避免旧进度对不上。

运行机制：

- 登录时异步预加载；命令/事件缓存未命中时同步读一次，避免玩家看到“进度像丢了”。
- 所有进度写操作更新内存缓存后排队到名为 `CustomRPG-Quest-IO` 的单线程执行器，保证同一玩家写入顺序。
- 退出时 `flush()` 排队等待；关服最多等待 3 秒，超时会记录“可能有最后一次写丢失”。
- 文件损坏时记录 WARN、把文件改名为 `<uuid>.dat.corrupt-<时间戳>`，并按“无进度”继续，不阻塞玩家进入。
- 每日任务启动清一次、跨日每分钟检查一次；在线玩家走内存刷新，离线玩家文件由异步清理。
- 奖励成功发放后状态转 `CLAIMED`；奖励发放失败则停在 `COMPLETED`，由重试任务或 NPC 交互再次尝试。

## 与其他插件/API 的交互

- `CustomRPG-Core`：`EconomyService` 发金币、`ItemService` 发物品、`ClaimBoxService` 放入待领取箱、`MenuApi` 打开任务/NPC 界面、`LevelService` 读取等级并发放经验。
- `CustomRPG-Dungeon`：Quest 注册 `QuestProgressService` 供副本做 `requirements.quest`；Dungeon 的 `DungeonClearEvent` 推进 `DUNGEON` 目标。
- `MythicMobs`：NPC 识别、TALK 目标、MythicMobs 击杀目标；缺失时相关任务按能力降级。
- `WorldGuard`：REGION 目标通过核心 `RegionService`/WorldGuard 查询区域。
- `packetevents`：动态成就页同步；主线/支线在 L 键页展示，DAILY 不进入。`/crpg quest sync` 和 `/crpg admin quest sync` 是强制刷新入口。
- 奖励物品优先走核心模板解析；模板缺失时使用 `config.yml` 的 `item-fallbacks` 原版材质兜底。

## 运维与排错

- 重载：`/crpg admin quest reload` 只重读 `quests.yml` 与 `npcs.yml`，并同步在线玩家 L 键；`config.yml` 的运行参数改动需要重启/重新启用。
- 启动日志：`任务插件已启用：… 条任务、… 个 NPC`；软能力复核会显示副本、MythicMobs、区域是否可用。
- 常见日志关键字：`任务配置非法`、`NPC 配置非法`、`任务进度文件损坏`、`写入任务进度失败`、`预加载任务进度失败`、`每日任务记录清理`、`软依赖能力复核`。
- 任务不显示：检查分类、`hidden-until-unlocked`、`min-level`、前置任务是否 `CLAIMED`，以及任务是否含当前不可用的 TALK/REGION/DUNGEON 目标。
- 任务不能接：`start-npc` 任务必须右键 NPC；同时检查前置、等级和能力门槛。
- 目标完成后不能领奖：任务配了 `end-npc`，必须右键结束 NPC；没有结束 NPC 的奖励失败会留在 `COMPLETED` 等重试。
- L 键没有刷新：确认 `packetevents` 已加载，再执行 `/crpg quest sync`；每日任务本来就不在 L 键页。
- 每日任务不重置：检查 `repeat: DAILY`、北京日期，以及启动/跨日清理日志；在线玩家与离线文件的刷新路径不同。
- 奖励不到账：检查金币/物品/经验的服务状态和 `item-fallbacks`；奖励顺序是金币→物品→经验，前一步失败不会静默跳过。
- 进度疑似丢失：先看 `progress/<uuid>.dat.corrupt-*` 是否生成；损坏文件按空进度处理，不要直接覆盖正在运行的文件。
- 进度文件变大：30 天内完成记录不会归档；超过阈值才把超过 30 天的 `CLAIMED` 条目移到 `progress-archive`，这是预期行为。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
- [[内容与体验|内容与体验]]
- [[安全与运维|安全与运维]]
