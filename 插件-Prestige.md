# 头衔与成就（Prestige）插件

> 插件名 `CustomRPG-Prestige`，类型为玩法增补插件，一句话定位：用三个头衔槽、九个零散成就佩戴槽和十阶固定成就，把长期成长目标与可见身份、属性加成连接起来。

## 职责

- 管理主头衔与副头衔：槽 0 是主头衔，显示在聊天显示名和玩家列表；槽 1、2 是副头衔，只提供属性，不显示。
- 管理九个零散成就佩戴槽。成就本身永久解锁，是否提供属性取决于是否佩戴。
- 管理十阶固定成就。第 N 阶必须先解锁 1..N-1 阶；十阶只决定角色阶级，不占九个成就槽，也不提供佩戴属性。
- 接收核心伤害/死亡事件，累计击杀与伤害；按等级、任务完成状态和手工授予等条件自动检查解锁。
- 将已佩戴头衔/成就的属性修正注册到核心属性系统，并在解锁、佩戴、管理员撤销后立即刷新。
- 将解锁状态、佩戴槽位与统计计数器按玩家持久化到插件数据目录。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | `plugin.yml` 声明 `depend: [CustomRPG-Core]`；缺失时 Bukkit 不启用本插件。 |
| 软依赖 | `CustomRPG-Quest` | `softdepend: [CustomRPG-Quest]`；Quest 缺失时 `QUEST` 条件无法自动推进，其余条件与菜单照常工作。 |
| API 版本 | `26.3` | 与其余 CustomRPG 模块一致。 |
| 存档未就绪 | 玩家命令提示“头衔成就存档尚未就绪” | 玩家存档加载完成前不开放菜单与授予操作。 |
| 配置非法 | 启动失败或整次重载失败 | 启动期加载失败时不带半份目录运行；`reload` 失败会保留旧目录和在线状态。 |
| Quest 晚加载 | 下一次自动扫描重新检查 | 任务服务晚到后，在线玩家的 `QUEST` 条件会在维护扫描中重新判定。 |

## 命令

所有命令都挂在核心 `/crpg` 下；核心根命令别名 `/rpg` 同样可用（`/rpg prestige ...` 与 `/crpg prestige ...` 等价），Prestige 没有独立 Bukkit 命令或子命令别名。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg prestige` | 打开头衔与成就总菜单，等同 `menu` | `customrpg.prestige` |
| `/crpg prestige menu` | 打开总菜单 | `customrpg.prestige` |
| `/crpg prestige titles` | 打开头衔佩戴与选择界面 | `customrpg.prestige` |
| `/crpg prestige achievements` | 打开零散成就佩戴与选择界面 | `customrpg.prestige` |
| `/crpg prestige ranks` | 查看十阶成就与顺序解锁进度 | `customrpg.prestige` |
| `/crpg admin prestige reload` | 完整校验并重载 `prestige.yml` | `customrpg.admin.prestige` |
| `/crpg admin prestige grant <在线玩家> <ID>` | 手工授予一个头衔、零散成就或十阶成就 | `customrpg.admin.prestige` |
| `/crpg admin prestige revoke <在线玩家> <ID>` | 撤销一个头衔、零散成就或十阶成就 | `customrpg.admin.prestige` |

说明：

- 命令没有额外子命令别名；`menu` 是唯一显式菜单动作，缺省无参数也进入菜单。
- `grant`/`revoke` 的目标必须在线，ID 必须是 `prestige.yml` 中存在的定义 ID。
- `/crpg prestige ...` 只允许玩家执行；`/crpg admin prestige reload|grant|revoke` 可以由控制台执行，`grant`/`revoke` 仍然要求目标玩家在线。
- `/crpg admin prestige` 权限检查的是精确节点 `customrpg.admin.prestige`，不是只给 `customrpg.admin` 就自动继承。
- `grant` 一个阶级成就时仍要求前一阶已解锁；`revoke` 一个阶级成就时会同时撤销更高阶，避免出现“高阶在、低阶缺失”的非法状态。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---:|---|---|
| `customrpg.prestige` | `true` | 打开头衔、零散成就与十阶成就菜单 | 给普通玩家组；没有该节点时 `/crpg prestige` 全部子命令不可用。 |
| `customrpg.admin.prestige` | `op` | 重载目录、授予或撤销定义 | 只给活动管理员；它不在 `customrpg.admin` 的默认 children 中，必须单独授予 `customrpg.admin.prestige`，只给总节点不会自动获得。 |

`plugin.yml` 只有以上两个自定义节点，没有父节点 `children`；`customrpg.prestige` 与 `customrpg.admin.prestige` 是彼此独立的两条权限。

## 配置

配置文件只有一个：`plugins/CustomRPG-Prestige/prestige.yml`。`schema-version` 实际按数值 `1` 判断，`1` 和 `1.0` 都可接受；缺失或其它值拒绝整份配置。

### 文件结构

| 顶层键 | 默认形态 | 作用 | 校验/说明 |
|---|---|---|---|
| `schema-version` | `1` | 配置结构版本 | 数值必须等于 `1`；`1.0` 也通过，缺失或其它值拒绝整份配置。 |
| `titles` | 3 项默认头衔 | 可解锁、可佩戴的头衔目录 | 列表；每项必须带 `id`、`name`、`requirements`，可带 `description`、`stats`；不能带 `rank`。 |
| `ranks` | 10 项默认阶级 | 固定十阶成就目录 | 必须恰好 10 项，`rank` 完整覆盖 1..10；每项必须带 `id`、`name`、`requirements`；`stats` 只能为空映射，非空属性会被拒绝。 |
| `achievements` | 12 项默认零散成就 | 可佩戴的零散成就目录 | 列表；每项必须带 `id`、`name`、`requirements`，可带 `description`、`stats`；不能带 `rank`。 |

`titles`、`ranks`、`achievements` 内的 `id` 在三个列表中必须全局唯一，长度为 1..64，只允许小写英文字母、数字、下划线和连字符。

### 条目字段

| 键 | 适用列表 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|---|
| `id` | titles / ranks / achievements | 无，必填 | 定义 ID、持久化键、管理员命令参数 | 小写 `[a-z0-9_-]{1,64}`，全文件唯一。 |
| `name` | 全部 | 无，必填 | 显示名，可含颜色代码 | 必须是非空文本；缺失或空白会使整份配置加载失败，不会回退显示 `id`。 |
| `description` | 全部 | 空列表 | 菜单说明行 | 必须是文本列表，不能混入数字或对象。 |
| `requirements` | 全部 | 无，必填 | 解锁条件列表 | 非空列表；所有条件按 AND 计算。 |
| `stats` | titles / achievements；ranks 仅空映射 | 空映射 | 属性乘区 | 键必须是核心 `StatType` 合法键；值可以是数字简写，或 `flat`/`percent`/`multiplier` 对象。ranks 允许写 `stats: {}`，但非空属性会被拒绝。 |
| `rank` | 仅 ranks | 无，必填 | 阶级序号 | 整数 1..10；十个条目必须各出现一次。 |

### 条件类型

| `type` | `amount` 规则 | `target` 规则 | 数据来源 |
|---|---|---|---|
| `LEVEL` | 大于 0 的整数 | 不允许 | 核心等级服务的角色等级。 |
| `KILLS` | 大于 0 的整数 | 可选，非空文本；自动转小写 | 核心真实伤害/死亡事件，只统计非玩家击杀；同一目标击杀去重。配置层不校验它是否为 Bukkit `EntityType`，拼错只会无法命中对应进度。 |
| `DAMAGE` | 大于 0 的有限小数 | 可选，非空文本；自动转小写 | 核心真实伤害、非预览伤害；同时累计总伤害与目标专属伤害。配置层不校验实体类型，未知目标不会匹配。 |
| `QUEST` | 必须为 `1` | 必填，任务 ID | 通过软依赖 Quest 的完成状态判断；只支持“完成一次”。 |
| `MANUAL` | 大于 0 的整数 | 不允许 | 只由管理员 `grant` 或活动授予，不会自动完成。 |

配置中任一条件出现未知字段、非法 `type`、非法 `amount` 或不符合 `target` 规则，都会使整份 `prestige.yml` 被拒绝；`KILLS`/`DAMAGE` 的 `target` 只要求为非空文本，不会校验是否真实存在于服务端实体类型表。

### 属性乘区

`stats` 的简写 `attack: 2` 等价于 `attack: {flat: 2}`。完整写法：

```yaml
stats:
  attack: {flat: 3, percent: 0.02, multiplier: 1.05}
  max-health: 5
  defense: {percent: 0.10}
```

属性汇总公式：

```text
(基础值 + Σ flat) × (1 + Σ percent) × Π multiplier
```

- `percent: 0.05` 表示 `+5%`；`multiplier: 1.05` 表示最终再乘 `1.05`。
- 同一属性的多个来源先累加 `flat`、累加 `percent`，再把各来源的 `multiplier` 相乘。
- 解锁本身不产生属性：主头衔、两个副头衔和九个已佩戴零散成就是唯一生效来源。
- 十阶没有 `stats`，不会直接改变属性。

### 默认头衔

| ID | 显示名 | 解锁条件 | 属性 |
|---|---|---|---|
| `adventurer` | `§a初行冒险者` | `LEVEL 1` | `max-health: 5`、`attack: 1` |
| `monster_hunter` | `§c百战猎手` | `KILLS 100` | `attack: {flat: 3, percent: 0.02}`、`crit-chance: 0.01` |
| `honored_guardian` | `§6荣誉守护者` | `MANUAL 1` | `defense: 5`、`max-health: {flat: 10, percent: 0.03, multiplier: 1.01}` |

### 默认十阶

| ID | 阶 | 显示名 | 解锁条件 |
|---|---:|---|---|
| `rank_1` | 1 | 第一阶 · 初醒 | `LEVEL 1` |
| `rank_2` | 2 | 第二阶 · 锻体 | `LEVEL 10`，且第 1 阶已解锁 |
| `rank_3` | 3 | 第三阶 · 凝意 | `LEVEL 20`，且第 2 阶已解锁 |
| `rank_4` | 4 | 第四阶 · 破境 | `LEVEL 30`，且第 3 阶已解锁 |
| `rank_5` | 5 | 第五阶 · 超凡 | `LEVEL 40`，且第 4 阶已解锁 |
| `rank_6` | 6 | 第六阶 · 守望 | `LEVEL 50`，且第 5 阶已解锁 |
| `rank_7` | 7 | 第七阶 · 统御 | `LEVEL 60`，且第 6 阶已解锁 |
| `rank_8` | 8 | 第八阶 · 传奇 | `LEVEL 70`，且第 7 阶已解锁 |
| `rank_9` | 9 | 第九阶 · 圣域 | `LEVEL 80`，且第 8 阶已解锁 |
| `rank_10` | 10 | 第十阶 · 巅峰 | `LEVEL 90`，且第 9 阶已解锁 |

### 默认零散成就

| ID | 显示名 | 解锁条件 | 属性 |
|---|---|---|---|
| `first_step` | 启程 | `LEVEL 1` | `max-health: 3` |
| `novice_fighter` | 初试锋芒 | `DAMAGE 100` | `attack: 1` |
| `first_hunt` | 第一次狩猎 | `KILLS 1` | `defense: 1` |
| `ten_hunts` | 狩猎新手 | `KILLS 10` | `attack: 2` |
| `zombie_hunter` | 亡灵清扫者 | `KILLS 20, target: ZOMBIE` | `kill-sanity: 1` |
| `growing_stronger` | 日渐强大 | `LEVEL 10` | `max-energy: 3` |
| `seasoned_adventurer` | 历练有成 | `LEVEL 20` | `will: 1` |
| `thousand_damage` | 破阵者 | `DAMAGE 1000` | `attack: {percent: 0.02}` |
| `hundred_hunts` | 百战之证 | `KILLS 100` | `crit-chance: 0.01` |
| `iron_will` | 坚定意志 | `LEVEL 30` | `sanity-resistance: 0.01` |
| `community_honor` | 伙伴之证 | `MANUAL 1` | `regen: 0.2` |
| `event_champion` | 庆典冠军 | `MANUAL 1` | `max-health: 5`、`defense: {multiplier: 1.02}` |

## 数据与持久化

| 路径 | 内容 | 写入方式 |
|---|---|---|
| `plugins/CustomRPG-Prestige/players/<uuid>.properties` | 解锁集合、头衔槽 0..2、成就槽 0..8、杀敌/伤害计数器 | 单线程 IO；临时文件写完后优先原子替换。若文件系统不支持 `ATOMIC_MOVE`，会退化为普通 `REPLACE_EXISTING`，此时仍有极小的崩溃窗口。 |

属性行结构：

```text
schema-version=1
unlocked.count=...
unlocked.0=...
titles.0=...
titles.1=...
titles.2=...
achievements.0=...
achievements.8=...
counters.count=...
counters.0.key=kills
counters.0.value=...
```

- 解锁状态与佩戴状态分离：解锁只表示有资格佩戴，佩戴槽才决定是否生效。
- 十阶解锁状态不写入独立表，和其他定义共用 `unlocked.*` 集合。
- 任一玩家存档解析失败都会中止整批加载，服务保持 `ready=false`，所有玩家的头衔/成就功能都会不可用，而不只是坏档玩家；插件不会覆盖原文件，修复前应整体备份 `players/`。
- 维护任务每 100 tick（约 5 秒）对所有在线玩家执行一次全量 `scan`。玩家登录只做 `refresh`（重算显示/属性），菜单点击只尝试解锁所点击的单个条目，管理员 `grant`/`revoke` 只更新目标，并不会额外触发全量扫描。

## 与其他插件/API 的交互

- `CustomRPG-Core`：等级读取、真实伤害/死亡事件、属性重算与 `StatType` 定义均来自核心；插件只依赖公开 API。
- `CustomRPG-Quest`：通过软依赖读取任务完成状态；未安装时 `QUEST` 条件不会自动满足，管理员仍可手工授予。
- 显示层：主头衔写入 Bukkit 的 `displayName` 和 `playerListName`，插件停用时会尝试恢复原始显示名。
- 属性层：只有已佩戴项参与属性注册；撤销或脱下后立即重新计算。
- 管理员/审计：授予、撤销、重载属于运维动作；执行后应结合核心审计与插件日志核对。

## 运维与排错

- 重载入口：`/crpg admin prestige reload`。它会先完整解析和校验新文件，成功后才替换在线目录；失败会保留旧目录。
- 日志关键字：`头衔成就存档保存失败`、`头衔成就存档加载失败，保持锁定且不覆盖旧数据`、`头衔成就插件启动失败`、`等待 Core 等级与属性服务完成初始化`。`头衔成就存档尚未就绪`、`重载失败，保留原配置`、`未更新，请检查定义ID...` 是发给命令执行者的聊天文案，不会写入控制台日志。
- 玩家看不到菜单：确认玩家有 `customrpg.prestige`，并等待存档加载完成；刚进服时出现“存档尚未就绪”属于正常时序。
- 条件达到但不解锁：检查条件是否全为 AND、`KILLS/DAMAGE` 是否来自真实伤害、目标名是否正确、Quest 是否安装并完成对应任务。
- 属性不生效：只解锁不等于佩戴；检查主/副头衔槽与九个成就槽是否实际放入。
- 修改 ID 会破坏已有存档引用；生产环境不要随意改名。需要改名时先备份 `players/`，并提供迁移方案。
- 十阶数量、序号或 `stats` 写错会使整份配置被拒绝；修好后再次执行重载，不要用空列表强行启动。
- 手动撤销阶级会级联撤销更高阶；这是为防止阶级断层，不要用撤销低阶的方式“只降一阶”。
- `server-key` 之类的全局密钥不属于本插件；头衔存档损坏时应从 `players/` 备份恢复，而不是改配置绕过。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
