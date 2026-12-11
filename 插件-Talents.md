# 武器天赋（Talents）插件

> 插件名 `CustomRPG-Talents`，类型为成长/构筑增补插件。它按 Core 的等级阶级发放天赋点，在单手剑、双手剑、双手锤、大镰、匕首五棵树中学习和洗点；天赋效果只在该类武器处于主手且可用时生效。

## 职责

- 从 Core `LevelService` 读取玩家的当前阶级，按“每阶 3 点”计算天赋预算。
- 提供五类武器各自的树状天赋：共享一个点数池，每棵树最多 15 点，最高 10 阶时可持有 30 点。
- 维护根节点、两条互斥路线、前置点满、节点等级和可学习性校验。
- 将攻击伤害、精力上限、精力消耗减免和战斗精力恢复注册到 Core 的属性/生命服务。
- 提供天赋 GUI、学习、确认洗点、阶级下降后的选择暂停/恢复，以及管理员平衡报告。
- 持久化每名玩家的五树选择，保证原子写入并拒绝覆盖损坏文件。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不启用；等级、武器模板、属性、生命和菜单全部来自 Core。 |
| 软依赖 | 无 | 插件本身不声明额外软依赖。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 通过 Core 的服务与事件钩子接入。 |
| 无独立 YAML | 是 | 不生成 `config.yml`；天赋树与效果硬编码在 `TalentCatalog.java`。 |
| 数据未就绪 | 不发布效果 | 等级、物品、属性、生命或玩家文件未加载时，天赋快照不可用或效果为空，不会用 0 阶数据覆盖玩家。 |
| 文件损坏 | 拒绝覆盖 | 玩家 `.properties` 损坏时拒绝把新数据写回，避免把原始选择彻底冲掉。 |

## 命令

玩家命令有两种等价入口：

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg talent` | 打开天赋界面；默认当前武器类别或第一棵树。 | `customrpg.talents.use` |
| `/crpg talent <one_hand_sword\|greatsword\|warhammer\|scythe\|dagger>` | 打开指定武器树。 | `customrpg.talents.use` |
| `/talent [类别]` | 独立 Bukkit 命令入口，等同于 `/crpg talent`。 | `customrpg.talents.use` |
| `/talents [类别]` | `talent` 的别名。 | `customrpg.talents.use` |
| `/天赋 [类别]` | `talent` 的中文别名。 | `customrpg.talents.use` |
| `/crpg talent balance` | 生成 `balance-report.json` 平衡报告。 | `customrpg.talents.use` + `customrpg.talents.admin` |
| `/talent balance` | 生成平衡报告；同样先经过 Bukkit 命令的 `customrpg.talents.use` 权限。 | `customrpg.talents.use` + `customrpg.talents.admin` |

类别也支持中文显示名：单手剑、双手剑、双手锤、大镰、匕首。学习节点与洗点没有额外的聊天命令，操作都在天赋 GUI 中完成；洗点需要二次确认并全部清空五棵树。

`/crpg talent balance` 的根路径先检查 `customrpg.talents.use`，内部再检查 `customrpg.talents.admin`；只给管理员节点而没有普通使用节点，仍无法从该命令进入。`balance` 不是游戏内天赋操作，只是生成诊断文件。

## 权限节点

`plugin.yml` 的全部权限节点如下（没有父节点 `children` 声明）：

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.talents.use` | `true` | 使用武器天赋界面。 | `/crpg talent`、`/talent`、`/talents`、`/天赋` 的 Bukkit 命令权限。 |
| `customrpg.talents.admin` | `op` | 生成天赋平衡报告。 | `balance` 子命令的内部权限。 |

`talent` 的 Bukkit 命令本身声明了 `customrpg.talents.use`，所以即使是控制台/管理员执行 `balance`，也建议保留该节点；不要把 `admin` 当成绕过所有命令权限的万能钥匙。

## 配置

### 无独立 YAML

Talents **没有独立 YAML**，也没有可热改的 `plugins/CustomRPG-Talents/config.yml`。天赋节点、前置、每级效果、最大等级和互斥路线都内置于：

```text
addons/talents/src/main/java/com/customrpg/addon/talents/shard/model/TalentCatalog.java
```

因此运维改不了“每级 +1%”等数值；如需调整，必须改代码并重新构建/发布。修改后可用的运行时数据仍以玩家 `.properties` 与 Core 阶级为准。

### 点数预算

| 阶级 | 预算 |
|---:|---:|
| 0 | 0 |
| 1 | 3 |
| 2 | 6 |
| 3 | 9 |
| 4 | 12 |
| 5 | 15 |
| 6 | 18 |
| 7 | 21 |
| 8 | 24 |
| 9 | 27 |
| 10 | 30 |

五类武器共用一个点数池；不是每棵树各送 3 点。每棵树全部节点合计 15 点，所以 10 阶的理论上限是点满两棵树（或把点数分散到多棵树）。

### 树结构

| 节点 | 中文名 | 需求阶级 | 最大等级 | 前置 | 路线 | 每点效果 |
|---|---|---:|---:|---|---|---|
| `mastery` | 武器基础 | 1 | 3 | 无 | 无 | 对应武器伤害 +1% |
| `power` | 力量掌握 | 2 | 3 | `mastery` 3/3 | 力量 | 伤害 +1% |
| `edge` | 刃锋淬炼 | 4 | 3 | `power` 3/3 | 力量 | 伤害 +1% |
| `focus` | 致命专注 | 6 | 3 | `edge` 3/3 | 力量 | 伤害 +1% |
| `master` | 武器宗师 | 9 | 3 | `focus` 3/3 | 力量 | 伤害 +1% |
| `rhythm` | 节奏掌握 | 2 | 3 | `mastery` 3/3 | 续航 | 精力消耗 -2% |
| `reserve` | 精力储备 | 4 | 3 | `rhythm` 3/3 | 续航 | 精力上限 +3% |
| `breath` | 战斗呼吸 | 6 | 3 | `reserve` 3/3 | 续航 | 战斗精力恢复 +3% |
| `flow` | 绵延战意 | 9 | 3 | `breath` 3/3 | 续航 | 精力上限与战斗恢复各 +1% |

约束：

- `mastery` 点满 3/3 后，才可以在力量路线和续航路线中选一条。
- 两条路线互斥：一条路线已有任意点数时，另一条路线的任何节点都不能学习，反之亦然。切换路线必须先洗点。
- 每个节点都必须把前置点满 3/3 才能继续；不能“点 1 点跳过”。
- 力量路线满点为 `mastery 3 + power 3 + edge 3 + focus 3 + master 3 = 15`，伤害合计上限 15%。
- 续航路线满点为 `mastery 3 + rhythm 3 + reserve 3 + breath 3 + flow 3 = 15`；最高效果是耗能 -6%、战斗回精 +12%、精力上限 +12%。
- 每棵树独立计算自己的已点节点；点数池由五棵树共享。

### 武器与生效条件

天赋效果只在该武器类别的主手物品上生效：

1. 主手必须是有效的 RPG 武器模板，且主手槽允许该类武器；
2. 物品未损坏、未耗尽；
3. 玩家阶级满足该物品的 `item-tier` / `use-tier` 门槛；
4. 当前武器类别能解析为 `one_hand_sword`、`greatsword`、`warhammer`、`scythe` 或 `dagger`。

空手、损坏、耗尽或越阶武器不会提供天赋效果；玩家仍可以打开界面查看树，但快照效果为空。学习节点和洗点都要求脱战；战斗标记与 Core `VitalService.inCombat` 同一口径。

阶级下降时，存储中的原始选择不会被删除；运行时只重放当前阶级允许的合法前缀，越阶/不合法选择暂时失效。恢复足够阶级后，原先合法的选择重新生效。

## 数据与持久化

| 数据 | 存储位置/方式 |
|---|---|
| 玩家选择 | `plugins/CustomRPG-Talents/players/<uuid>.properties`，UTF-8。 |
| 文件格式 | `version=1`、`count=N`、`choice.0=weapon:node`、`choice.1=weapon:node`…… |
| 写入方式 | 串行单线程写入临时文件，再原子替换目标文件；保存成功后才发布内存结果。 |
| 关闭 | `TalentStore.close()` 最多等待 IO 10 秒。 |
| 损坏处理 | 文件无法解析时拒绝覆盖；先备份/人工检查原始文件，再决定修复或删除。 |
| 内存 | 节点等级、快照、效果、加载状态与待处理写入队列。 |
| 数据库 | 无独立数据库表；不直接写 Core 账本或其他模块表。 |
| 平衡报告 | `/crpg talent balance` 在插件数据目录生成 `balance-report.json`。 |

`.properties` 的 `choice` 顺序就是原始学习顺序；洗点会清空全部选择但保留阶级。恢复被暂停的越阶选择时，解析器按原始顺序重放，直到遇到当前阶级不允许的节点为止。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| Core `LevelService` | `cachedProgress(uuid).levelTier()` 提供当前阶级，进而决定预算和节点需求。 |
| Core `StatService` | `registerProvider("talents:weapon")` 注册攻击乘区和最大精力乘区。 |
| Core `VitalService` | `registerEnergyModifier("talents:weapon")` 注册精力消耗倍率、战斗精力恢复倍率；同时用 `inCombat` 判断学习/洗点限制。 |
| Core `ItemService` | 判断主手是否武器、是否损坏/耗尽、模板武器类别、主手槽位和阶位门槛。 |
| Core `MenuApi` | 打开树状天赋 GUI、学习按钮和洗点二次确认。 |
| Core 配置重载 | 订阅 `onConfigurationReload`，重新绑定服务并 `pulse` 在线玩家。 |

## 运维与排错

- **重载**：`/crpg admin reload` 后，Talents 会重新绑定服务并脉冲在线玩家；不会重写玩家选择。
- **看不见效果**：先确认主手是可用的对应武器、未损坏/耗尽、未越阶；再看 `/crpg admin stats <玩家>` 是否已经重算。
- **无法学习**：检查当前阶级、共享点数是否足够、前置是否 3/3、是否误点了另一条路线，以及是否处于战斗。
- **无法洗点**：确认已脱战；洗点是全五棵树清空，不是只清当前树，确认窗口需二次确认。
- **降阶后部分天赋失效**：这是暂停而非删除；恢复阶级后合法选择重新生效。若玩家在暂停期间想改路线，先确认/洗点。
- **玩家文件损坏**：不要直接让插件覆盖；备份 `players/<uuid>.properties` 后检查 `version`、`count` 与 `choice.N` 是否连续合法。
- **平衡报告**：`/crpg talent balance` 生成 `balance-report.json`，用于检查 30 秒模型偏差；它不是运行时天赋配置。
- **日志关键字**：`CustomRPG-Talents`、`TalentCatalog`、`TalentStore`、`talents:weapon`、`balance-report.json`、`请脱战后学习天赋`。

## 相关页面

- [[模块总览|模块总览]]
- [[战斗与成长|战斗与成长]]
- [[玩家命令|玩家命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[开发者指南|开发者指南]]
