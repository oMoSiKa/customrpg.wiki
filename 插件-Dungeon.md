# 副本（Dungeon）插件

> 插件名 `CustomRPG-Dungeon`，类型为玩法增补插件，一句话定位：把 YAML 副本定义、队伍进入条件、计时波次、战报和幂等奖励串成一套可恢复的副本框架。

## 职责

- 从 `plugins/CustomRPG-Dungeon/dungeons/*.yml` 读取副本定义；一个文件一本副本，代码不认识任何具体副本。
- 处理单人/组队进入、队伍人数、等级/阶/前置任务/权限门槛、同一副本同时只允许一队。
- 维护实例状态机、队长开始、倒计时、层与波次推进、Boss 判定、超时/退出/管理员结束。
- 采集伤害、承伤、治疗、死亡、用时和个人是否通关，生成战报与历史记录。
- 通关后按台账幂等发奖，支持每日次数、重试队列、人工补发入口。
- 重启时只做清理或 VOID 留痕，不尝试续跑上次副本。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不启用；命令、等级、经济、物品、权限与玩家服务由核心提供。 |
| 软依赖 | `WorldGuard` | 提供区域查询/边界判定；缺失时 `arena` 强制区域会跳过并只提示一次。 |
| 软依赖 | `MythicMobs` | 用于按内部名生成波次与 Boss；缺失时使用 `fallback-type` 原版实体降级。 |
| 软依赖（运行期） | `CustomRPG-Quest` | 副本 `requirements.quest` 通过核心 `QuestProgressService` 判断；服务缺失时按“未完成”拒绝进入。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后；与 Quest 双向软协作 | 副本可在 Quest 之后加载；Quest 通关事件按候选类名反射订阅。 |
| 配置失败 | `dungeons/*.yml` 整份拒绝并保留旧定义 | 启动期可无副本运行；重载失败时沿用上一次已加载目录，不装载半份文件。 |
| 缺失 WorldGuard | 区域能力降级 | `RegionService`/WorldGuard 不可用时跳过区域强制和越界处理，记录一次告警。 |
| 缺失 MythicMobs | 原版实体降级 | 波次/ Boss 有 `fallback-type` 就刷原版怪；没有则跳过该波/Boss 并提示，最终 Boss 缺失可能造成卡关。 |

## 命令

玩家与组队命令挂在 `/crpg` 下，权限统一使用 `customrpg.dungeon`；管理命令使用独立节点。`/crpg dungeon` 无参数等同 `list`。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg dungeon` | 等同 `/crpg dungeon list` | `customrpg.dungeon` |
| `/crpg dungeon list` | 列出可用副本 | `customrpg.dungeon` |
| `/crpg dungeon info <id>` | 查看进入条件、层数、人数与奖励 | `customrpg.dungeon` |
| `/crpg dungeon enter <id> [队友…]` | 进入副本；不带队友名时使用 `/crpg party` 当前队伍，带名字时按一次成型队伍处理 | `customrpg.dungeon` |
| `/crpg dungeon start` | 队长开始计时并启动刷怪；普通队员不能代替队长 | `customrpg.dungeon` |
| `/crpg dungeon leave` | 个人退出；整局是否结束取决于是否还有 `IN` 队员 | `customrpg.dungeon` |
| `/crpg dungeon report [runId或副本id]` | 不带参数看最近战报；带本局 id 看完整表格；带副本 id 看该副本最近战报 | `customrpg.dungeon` |
| `/crpg dungeon queue <id>` | 排队等待该副本当前队伍结束，空位出现后通知 | `customrpg.dungeon` |

组队命令也使用 `customrpg.dungeon`，不额外开节点：

| 命令 | 作用 | 备注 |
|---|---|---|
| `/crpg party create [副本id]` | 创建队伍 | 默认上限 8；带副本 id 时按该副本 `party-size.max` 建队。 |
| `/crpg party invite <玩家>` | 仅队长邀请在线玩家 | 被邀请者执行 `accept` 才入队。 |
| `/crpg party accept` | 接受邀请 | 过期/重复接受会返回原因。 |
| `/crpg party leave` | 离开队伍 | 队长离队/队伍变空后的清理由组队注册表处理。 |
| `/crpg party list` | 查看队员与人数上限 | 无队伍时给创建提示。 |

管理命令：

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg admin dungeon reload` | 重读 `dungeons/` 目录 | `customrpg.admin.dungeon` |
| `/crpg admin dungeon list` | 列出进行中的实例、状态、层数与人数 | `customrpg.admin.dungeon` |
| `/crpg admin dungeon end <runId>` | 以 `LOSE`/“管理员结束”强制结算一局 | `customrpg.admin.dungeon` |

### 进入与计时流程

1. 校验全队在线、人数在 `party-size.min` 与 `party-size.max` 之间，并确认同一副本没有另一支进行中的队伍。
2. 逐个检查 `min-level`、`min-tier`、`requirements.quest`、`requirements.permission`；任何一个队员不满足则整队不能进入。
3. 创建 `WAITING` 实例，把队伍传送到 `entry` 坐标；此时尚未开始计时和刷怪。
4. 队长执行 `/crpg dungeon start` 后实例转为 `RUNNING`，心跳开始推进计时、区域、波次和超时判定。
5. `WAITING` 超过 `waiting-timeout-seconds` 自动解散；开打后超时按失败处理，不停表等待。

### 退出、死亡与通关

- 死亡不会暂停计时，只记录死亡数；`respawn-on-death: false` 时正常死亡流程，`true` 时复活并回到入口继续。
- 单人离开不会自动结束整局；当没有任何队员仍处于 `IN` 状态时整局判 `LOSE`。
- 跑出 WorldGuard `arena` 区域会触发退出/越界处理，具体受 `arena.enforce` 和 `arena.eject-outsiders` 控制。
- 有 `final: true` 的 Boss 时，必须全部击杀这些 Boss；最后一层清空且满足 Boss 条件才判 `WIN`。
- 没有 Boss 的层需要该层波次全部刷完且场上本局实体清空，才允许推进。
- 通关和超时发生在同一心跳时，由先完成的状态转移决定，不会“超时后又补发通关奖励”。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.dungeon` | `true` | 进入副本、使用 `/crpg dungeon` 与 `/crpg party` | 定义在核心 `plugin.yml`，副本模块不重复注册。 |
| `customrpg.admin.dungeon` | `op` | 重载副本定义、查看与强制结束实例 | 管理主节点，`children` 包含 `customrpg.dungeon.admin: true`。 |
| `customrpg.dungeon.admin` | `op` | 与 `customrpg.admin.dungeon` 等价的兼容节点 | 兼容旧配置；新配置优先用 `customrpg.admin.dungeon`。 |

注意：`customrpg.dungeon` 不是本模块 `plugin.yml` 里注册的节点；如果只查看本插件自己的权限表会漏掉它，务必和核心页面的权限表一起核对。

## 配置

### `config.yml`

运行参数与副本内容分离：`config.yml` 只放全局运维口径，副本定义在 `dungeons/*.yml`。

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---|---|---|
| `report-keep` | `500` | 战报文件与内存中保留的最近条数 | 整数，clamp 到 20–20000。 |
| `tick-interval-ticks` | `20` | 心跳间隔，负责超时、区域、波次推进和晚绑定重试 | 整数 tick，clamp 到 5–200。 |
| `waiting-timeout-seconds` | `300` | 队伍创建后等待队长开始的上限 | 整数秒，clamp 到 30–7200。 |
| `spawn-radius` | `8.0` | 没有 `spawn-points` 时以入口为中心的随机刷怪半径 | 数字，clamp 到 1–64。 |
| `recovery.mode` | `DISBAND` | 重启后处理未结束实例 | 仅 `MARK_EXPIRED` 会写 VOID 战报；其他任何值统一回落 `DISBAND`。 |
| `arena.enforce` | `true` | 是否启用战斗区域判定 | 布尔值；依赖 WorldGuard/RegionService。 |
| `arena.eject-outsiders` | `true` | 非本局队员进入区域是否被传出 | 布尔值；只在区域能力可用时执行。 |
| `reward.exp-source` | `DUNGEON` | 副本经验奖励入账来源 | 允许 `DUNGEON` / `QUEST` / `KILL`；`ITEM`、`ADMIN` 和未知值回落 `DUNGEON` 并告警。 |

```yaml
report-keep: 500
tick-interval-ticks: 20
waiting-timeout-seconds: 300
spawn-radius: 8.0
recovery:
  mode: DISBAND
arena:
  enforce: true
  eject-outsiders: true
reward:
  exp-source: DUNGEON
```

### `dungeons/*.yml` 顶层字段

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `id` | 无，必填 | 副本 id，用于命令、排队、奖励和战报 | 小写 `[a-z0-9_-]{1,48}`。 |
| `display-name` | 无，必填 | 副本显示名 | 非空字符串。 |
| `difficulty` | `NORMAL` | 难度标签 | 字符串，供展示/战报使用。 |
| `entry` | 无，必填 | 入口世界与坐标 | 必须含 `world`；`x` 默认 0、`y` 默认 64、`z` 默认 0，并受坐标范围校验。 |
| `arena` | 不配置 | WorldGuard 区域名 | 可选；用于区域强制、越界退出和非队员传出。 |
| `party-size.min` | `1` | 最少人数 | 1–8。 |
| `party-size.max` | `8` | 最多人数 | 1–8；进本时还会用副本上限收紧队伍。 |
| `time-limit-ticks` | `72000` | 副本时限，默认 60 分钟 | 1–216000 tick（最多 3 小时）。 |
| `respawn-on-death` | `false` | 死亡后是否原地/入口复活继续 | 布尔值。 |
| `record` | `true` | 是否写战报 | 布尔值；关闭后该局不进入战报文件与历史列表。 |
| `daily-reward-limit` | `3` | 每人每天在该副本可领奖励次数 | 0–100；0 表示不限。 |
| `requirements` | 不配置 | 进入条件 | 可选配置段，见下表。 |
| `layers` | 不配置 | 分层副本定义 | 与顶层 `trash-mobs` / `bosses` 二选一；分层写法每层可有 `display-name`、`waves`、`bosses`。 |
| `trash-mobs` | 空列表 | 单层写法的波次列表 | 与 `layers` 互斥；没有 `layers` 时使用。 |
| `bosses` | 空列表 | 平铺写法的顶层 Boss 列表 | 仅在不存在 `layers` 时参与解析；存在 `layers` 时顶层 `bosses` 会被忽略。 |
| `rewards` | 空列表 | 通关奖励条目 | 三选一：金币、物品、经验；副本不允许点券。 |

### `requirements`

| 键 | 默认值 | 作用 | 校验/降级 |
|---|---|---|---|
| `min-level` | `0` | 全队最低等级 | 0–100；未接入 LevelService 时按 0 处理。 |
| `min-tier` | `0` | 全队最低阶 | 0–10；未接入 LevelService 时按 1 处理。 |
| `quest` | 不配置 | 前置任务 id | 通过 Quest 的 `QuestProgressService` 判定；服务缺失时 fail-closed。 |
| `permission` | 不配置 | 全队需要持有的权限节点 | 每个队员都要通过；优先走核心 Permissions 服务，否则使用 Bukkit `hasPermission`。 |

### 波次与小怪

`waves[]` 与顶层的 `trash-mobs[]` 使用同一套字段：

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `id` | 无，必填 | MythicMobs 内部名或原版实体名 | 作为主刷怪目标。 |
| `count` | `1` | 该波数量 | 1–500。 |
| `interval-ticks` | `0` | 波次内/推进间隔 | 0–72000；0 表示按即时推进。 |
| `max-alive` | `30` | 该波在场最多存活数量 | 1–200；达到上限后暂停继续生成。 |
| `fallback-type` | 不配置 | MythicMobs 缺失时的原版实体类型 | 字符串如 `ZOMBIE`、`HUSK`；不写则没有降级。 |
| `health-multiplier` | `1.0` | 小怪血量倍率 | 0.1–10.0；MythicMobs 在场时其自身血量规则仍可能接管。 |
| `spawn-points` | 不配置 | 逐波刷怪坐标列表 | 每项 `{x,y,z}`，可选 `world` 但必须等于 `entry.world`；否则整份拒绝。 |

### Boss

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `id` | 无，必填 | MythicMobs 内部名或原版实体名 | 主目标。 |
| `display-name` | `id` | Boss 显示名 | 字符串。 |
| `health-multiplier` | `1.0` | Boss 血量倍率 | 0.1–10.0。 |
| `final` | `false` | 是否为最终 Boss | 全部 `final: true` 的 Boss 死亡才可能通关。 |
| `fallback-type` | 不配置 | MythicMobs 缺失时的降级实体 | 字符串；缺失且没有 fallback 会导致该 Boss 无法生成。 |

### 奖励

每个奖励条目只能使用以下三种形式之一：

| 形式 | 必填键 | 说明 |
|---|---|---|
| 金币 | `currency: GOLD`、`amount` | `amount` 必须大于 0；不允许 `POINTS`。 |
| 物品 | `item-id`、`amount` | 物品模板 + 整数数量，源码校验为 1–64。 |
| 经验 | `exp` | 通过等级服务入账，来源见 `reward.exp-source`。 |

示例：

```yaml
rewards:
  - currency: GOLD
    amount: 3000
  - item-id: abyss_core
    amount: 3
  - exp: 500
```

## 数据与持久化

本模块不使用 MySQL 表；数据全部落在 `plugins/CustomRPG-Dungeon/data/`：

| 文件 | 内容 | 说明 |
|---|---|---|
| `instances.txt` | 未结束实例快照 | 启动恢复读取；重启后按 `recovery.mode` 清理。 |
| `reports.txt` | 战报历史 | 由 `report-keep` 截断；`record: false` 的副本不写。 |
| `reward-ledger.txt` | 奖励台账 | 键为 `runId` 与 `playerId`，状态为 `PENDING` / `DONE`，保证不重复发奖。 |
| `daily-counter.txt` | 每日奖励次数 | 按北京日期和副本/玩家计数。 |
| `parties.txt` | 轻量队伍与队长信息 | 每次变更后排入独立单线程异步写；关服同步落最终快照。 |

补充：

- 战报保留是“最近 N 条”口径；命令只读内存中的最近战报，不扫描大文件。
- 奖励台账幂等键由 `runId` 与 `playerId` 组成；失败会保留 `PENDING` 并进入重试队列，成功后写 `DONE`。
- 奖励重试最多 5 次，首次间隔 60 秒，之后指数增长，单次等待上限 600 秒。超过后提示玩家联系管理员并保留人工补发入口。
- 刷怪实体带 `crpg_dungeon_run` 标记；结束、重启和关服都按标记清理，防止残留实体干扰下一局。

### 重启恢复

| `recovery.mode` | 行为 | 是否写战报 |
|---|---|---|
| `DISBAND` | 解散并清理，不续跑、不发奖 | 否 |
| `MARK_EXPIRED` | 写一条 `VOID` 战报，原因“重启过期（VOID）”，再清理 | 是 |

无论哪种模式，重启都不会继续上次的波次、计时或奖励；这是为了避免“恢复不完整导致白送奖励或卡死副本”。

## 与其他插件/API 的交互

- `CustomRPG-Core`：`LevelService` 读等级/阶，`EconomyService` 发金币，`ItemService` 发物品，`Permissions` 服务检查额外权限，`OpsFeed` 展示奖励待补发。
- `WorldGuard` / 核心 `RegionService`：`arena` 区域判定、非队员传出；缺失时跳过并只告警一次。
- `MythicMobs`：按内部名生成波次与 Boss；缺失时使用 `fallback-type`，不会调用 MythicMobs API 之外的内部实现。
- `CustomRPG-Quest`：通过 `QuestProgressService` 做 `requirements.quest`；副本通关派发 `com.customrpg.addon.dungeon.event.DungeonClearEvent`，Quest 用它推进 `DUNGEON` 目标。事件只在 `WIN` 且每局一次。
- `TaxExemption`：同队副本内交易免税判定以高优先级注册，覆盖核心的“永不免税”兜底；插件禁用后自动回落到照常收税。
- 奖励经验：按 `reward.exp-source` 记录来源，默认 `DUNGEON`，不会冒充任务或击杀来源。

## 运维与排错

- 重载：`/crpg admin dungeon reload` 重读副本定义；非法文件会保留上一次目录，不会清空已加载副本。
- 查看运行局：`/crpg admin dungeon list`；强制结束：`/crpg admin dungeon end <runId>`，结果记为 `LOSE`，不会补发奖励。
- 战报查询：`/crpg dungeon report [runId或副本id]`；完整明细需要 runId，副本 id 只返回最近若干条。
- 常见日志：`[dungeon]`、`副本定义加载失败`、`重启恢复`、`尚未开始的组队`、`启动发现未完成的发奖记录`、`奖励暂未全部到账`。
- 玩家进不去：核对在线、人数、等级/阶、前置任务、权限和“该副本是否已有队伍”；前置任务服务缺失时是拒绝，不是放行。
- 开打后不刷怪：检查 MythicMobs 与 `fallback-type`、`entry.world` 是否加载、`spawn-points` 世界是否一致，以及 `max-alive` 是否达到上限。
- 副本卡住：若最终 Boss 无法生成或 `final` Boss 未全部死亡，实例不会通关；查 `[dungeon]` 与 MythicMobs 日志。
- 奖励未到账：先查 `/crpg admin check dungeon` 与 `reward-ledger.txt` 的 `PENDING`；不要手工重复执行通关。
- 重启后实例消失：这是预期行为；`DISBAND` 不写战报，`MARK_EXPIRED` 只留 VOID 证据，不续跑、不发奖。
- 区域无效：确认 WorldGuard 已安装、区域名存在且已加载；没有 RegionService 时副本仍可运行，但竞技区域保护不生效。
- 队伍残留：`parties.txt` 持久化队伍和队长；异常时先重启让恢复流程重载，不要直接删除实例文件而不清实体。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
- [[内容与体验|内容与体验]]
- [[安全与运维|安全与运维]]
