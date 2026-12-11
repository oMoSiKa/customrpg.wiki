# 核心（Core）插件

> 插件名 `CustomRPG-Core`，是整个服务器的**必装基础插件**。它负责属性、等级、生命/护盾/精力、伤害管线、物品模板与实例、套装、结算账本、待领取箱、菜单、修理、审计和增补插件 API，是其余 CustomRPG 增补的共同底座。

## 职责

- 提供 `com.customrpg.api` 公共接口；所有增补插件都通过它访问经济、物品、等级、属性、生命、菜单、结算和审计服务，不得直接改 Core 的内部数据。
- 维护属性基线、装备/套装/词条汇总和九阶段伤害管线；同一套管线同时服务普通攻击、武器技能、动作与增补插件。
- 维护等级、经验曲线、阶位、入阶和升阶要求、装备阶位门槛及经验来源开关。
- 维护生命、自然回血、护盾、精力、战斗标记、环境伤害、状态与流血等基础生命规则。
- 从 `items/**/*.yml` 加载物品模板，生成带 PDC 实例数据的物品；处理绑定、可交易、耐久、宝石孔、随机词条、格挡/最终加减伤、武器技能和升阶表。
- 维护金币/点券余额、资金流水、托管、直接成交记录、物品流水、唯一 ID 审计和待领取箱。
- 提供 `/crpg` 命令骨架、菜单时钟、属性面板、RPG 总菜单、修理菜单、等级查询和跨插件待办检查。
- 提供管理员物品发放、属性修正、等级修正、经验倍率、伤害管线调试、审计查询与配置热重载。

## 依赖与加载

| 项目 | 值 | 行为 |
|---|---|---|
| 硬依赖 | 无 | Core 自身不依赖任何增补；增补反过来依赖 `CustomRPG-Core`。 |
| 软依赖 | `CraftEngine`、`MythicMobs`、`WorldGuard`、`packetevents`、`PlaceholderAPI`、`LuckPerms`、`BetterModel` | 缺失时相关对接能力降级，Core 仍应加载；具体模块会按需提供日志和回退。 |
| `load` | 未声明 | 使用 Bukkit 默认的 `POSTWORLD` 加载顺序。 |
| 运行库 | `com.mysql:mysql-connector-j:9.4.0` | 由 Paper `libraries` 解析；没有 JDBC 驱动时数据库能力关闭，经济、仓库、交易、结算等依赖数据库的功能会失效。 |
| 配置入口 | `plugins/CustomRPG-Core/` | 首次启动只落盘不存在的模板，已有文件不覆盖。 |
| 配置失败 | 拒绝相应模块/保留上一份 | 大部分 YAML 校验失败会拒绝加载，不会静默使用随包的 DRAFT 数值。 |

`config.yml` 还带有发布门禁：`configuration-status` 必须是 `APPROVED`，否则 `CoreConfigurationParser` 会抛出“草案未批准”，所有 `modules` 都不会启用。随包文件当前是 `DRAFT`，部署前必须人工审核并显式改为 `APPROVED`。

## 命令

Core 的 Bukkit 命令只有 `crpg`，别名 `rpg`；增补插件注册的子命令也挂在同一棵 `/crpg` 命令树上。

### 玩家与通用命令

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg help` | 显示主命令帮助和当前可见的子命令。 | 无额外检查 |
| `/crpg version` | 显示 Core 插件版本。 | 无额外检查 |
| `/crpg menu` | 打开 RPG 冒险总菜单（菜单时钟右键同入口）。 | `customrpg.use` |
| `/crpg menu [clock\|give\|get]` | 补领菜单时钟；三个参数在代码中都映射到“补领时钟”。 | `customrpg.use` |
| `/crpg stats` | 打开属性面板，左侧基础值、右侧装备/套装后的最终值。 | `customrpg.use` |
| `/crpg claimbox` | 打开全服待领取箱，领取离线到账或背包放不下的物品/货币。 | `customrpg.use` |
| `/crpg repair` | 打开自己的武器修理菜单。 | `customrpg.repair` |
| `/crpg level` | 查看自己的等级、经验、阶、下一阶要求和缺失项。 | `customrpg.level` |
| `/crpg level up` | 在满足要求且配置为 `CONFIRM` 时手动突破阶位。 | `customrpg.level` |

### 管理员命令

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg admin reload` | 热重载 Core 与已注册模块的配置。 | `customrpg.admin.reload` |
| `/crpg admin check [source] [页码]` | 汇总各模块上报的待人工处理/待重试条目；不写 source 时列出全部。 | `customrpg.admin` |
| `/crpg admin check retry <source> <id>` | 对指定来源的条目执行一次受控重试。 | `customrpg.admin` |
| `/crpg admin item give <玩家> <模板id> [数量 1–64]` | 发放 RPG 物品；在线玩家优先塞背包，放不下转待领取箱。 | `customrpg.admin.item` |
| `/crpg admin item list [关键字] [页码]` | 分页列出已加载模板（每页 20 条）。 | `customrpg.admin.item` |
| `/crpg admin item probe <模板id>` | 不发给玩家，构造一件物品用于检查模板、Lore 与实例数据。 | `customrpg.admin.item` |
| `/crpg admin stats <玩家> [cached]` | 查看玩家最终属性汇总；`cached` 使用缓存快照。 | `customrpg.admin.item` |
| `/crpg admin stats set <玩家> <属性键> <目标值>` | 持久化设置该玩家的属性修正总量；设置 `max-energy` 时会补满精力。 | `customrpg.admin.item` |
| `/crpg admin stats add <玩家> <属性键> <增量>` | 在管理员修正上叠加数值。 | `customrpg.admin.item` |
| `/crpg admin stats reset <玩家> [属性键]` | 清除该玩家全部或指定属性的管理员修正。 | `customrpg.admin.item` |
| `/crpg admin debug damage <在线攻击者> [目标名或UUID\|last]` | 输出一次九阶段伤害报告的逐阶段数值。 | `customrpg.admin.debug` |
| `/crpg admin level set <玩家> <等级> [当前等级内经验]` | 设置玩家等级和可选的经验值。 | `customrpg.admin.level` |
| `/crpg admin level add <玩家> <等级增量>` | 增减玩家等级；结果受等级配置约束。 | `customrpg.admin.level` |
| `/crpg admin level explain [实体类型\|玩家名]` | 解释击杀经验或玩家的等级/经验/阶/下一阶要求。 | `customrpg.admin.level` |
| `/crpg admin expboost start <倍率 1.0–10.0> <分钟 1–1440> [KILL\|QUEST\|DUNGEON\|ITEM\|ALL]` | 启动限时经验倍率；不写来源时使用 `ALL`。 | `customrpg.admin` |
| `/crpg admin expboost list` | 列出当前生效的限时倍率。 | `customrpg.admin` |
| `/crpg admin expboost stop <id\|ALL>` | 停止指定倍率或全部倍率。 | `customrpg.admin` |
| `/crpg admin audit [页码] [--actor <uuid\|玩家名>] [--action <动作>]` | 查询管理员操作审计，页码范围 1–100000。 | `customrpg.admin.audit` |

> `/crpg admin stats` 的**实际权限是 `customrpg.admin.item`**，这是代码现状，不是文档笔误；不要只给管理员配置 `customrpg.admin.stats`，该节点并不存在。

### Core 命名空间下由增补实现的管理员入口

`/crpg admin` 是一个共享命名空间；下列命令由增补插件注册，Core `plugin.yml` 只负责其中部分权限节点。排错时不要把它们当作 Core 内部命令：

| 入口 | 实际归属 | 权限/备注 |
|---|---|---|
| `/crpg admin eco ...` | Economy | `customrpg.admin.eco`；具体 give/take/set/show 语法见 Economy 页。 |
| `/crpg admin redeem ...` | Redeem | Redeem 实际使用 `customrpg.admin.redeem`；Core `plugin.yml` 声明的是 `customrpg.admin.code`，两者存在跨插件命名差异。 |
| `/crpg admin sanity ...` | Sanity | `customrpg.admin.vital`；见本套插件-Sanity 页面。 |
| `/crpg hud inspect/set ...` | HUD | `customrpg.admin`；见插件-HUD 页面。 |
| `/crpg commission admin ...` | Craft | `customrpg.craft.commission` + `customrpg.admin`；见插件-Craft 页面。 |

## 权限节点

下表逐项覆盖 Core `plugin.yml` 的全部权限节点。默认值严格按 `true`、`false`、`op` 书写。

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.use` | `true` | 使用个人 RPG 面板、HUD、待领取箱与流水查询。 | 玩家基础节点；菜单、属性面板、待领取箱默认开放。 |
| `customrpg.craft` | `true` | 使用制作、升阶、镶嵌与分解。 | Craft 插件使用；Craft 不重复注册该节点。 |
| `customrpg.repair` | `true` | 打开武器修理界面。 | `/crpg repair`、修理 NPC、铁砧/铁匠台入口。 |
| `customrpg.repair.profession` | `false` | 修理副职：折扣并替附近玩家修理。 | 需要运维显式授权；对应 `repair.yml` 的 `profession` 段。 |
| `customrpg.storage` | `true` | 打开个人仓库。 | Storage 插件使用。 |
| `customrpg.shop` | `true` | 旧版商店节点，仅由 Core 声明。 | **不是 Shop 的实际检查节点**；Shop 使用 `customrpg.shop.use`。 |
| `customrpg.trade` | `true` | 发起面对面交易。 | Trade 插件使用。 |
| `customrpg.market` | `true` | 使用交易行。 | Market 插件使用。 |
| `customrpg.pay.gold` | `true` | 转账金币。 | Economy 插件使用。 |
| `customrpg.trade.points` | `false` | 在转账、面对面交易与交易行中使用点券（双方均需持有）。 | 默认关闭，适合作为付费权限。 |
| `customrpg.redeem` | `true` | 核销兑换码。 | Redeem 插件使用。 |
| `customrpg.dungeon` | `true` | 进入副本。 | Dungeon 插件使用。 |
| `customrpg.combo.edit` | `true` | 编辑自己武器的连招编排。 | Actions 插件的 `/crpg combo` 根命令。 |
| `customrpg.lottery` | `true` | 旧版抽奖节点，仅由 Core 声明。 | **不是 Lottery 的实际检查节点**；Lottery 使用 `customrpg.lottery.use`。 |
| `customrpg.storage.vip1` | `false` | 解锁仓库第 6 号权限背包槽。 | 需要显式授权。 |
| `customrpg.storage.vip2` | `false` | 解锁仓库第 7 号权限背包槽。 | 需要显式授权。 |
| `customrpg.level` | `true` | 查看等级、经验与阶突破进度。 | `/crpg level`、`/crpg level up`。 |
| `customrpg.admin` | `op` | CustomRPG 管理员权限总节点。 | children 全部为 `true`；具体命令仍按子节点复核。 |
| `customrpg.admin.reload` | `op` | 热重载配置。 | `/crpg admin reload`。 |
| `customrpg.admin.item` | `op` | 发放 RPG 物品、查看/修改属性。 | `admin item` 与 `admin stats` 子树。 |
| `customrpg.admin.eco` | `op` | 调整玩家金币或点券余额。 | Economy 插件使用。 |
| `customrpg.admin.code` | `op` | 生成与管理兑换码。 | Core 仅声明节点；当前 Core 命令类中未发现独立 `admin code` 实现。 |
| `customrpg.admin.debug` | `op` | 开关调试输出。 | `admin debug damage`。 |
| `customrpg.admin.vital` | `op` | 修改玩家理智等生命状态。 | Sanity 插件的 `admin sanity` 使用。 |
| `customrpg.admin.audit` | `op` | 查询管理员操作审计。 | `/crpg admin audit`。 |
| `customrpg.admin.level` | `op` | 调整玩家等级、经验与阶。 | `admin level set/add/explain`。 |
| `customrpg.admin.lottery` | `op` | 管理奖池的旧版节点。 | **不是 Lottery 的实际管理节点**；Lottery 使用 `customrpg.lottery.admin`。 |

`customrpg.admin` 的 children 只是权限继承关系，不等于绕过具体命令的二次判断。例如 `customrpg.admin` 的 children 包含 `customrpg.admin.item`，但执行 `admin item` 时仍需检查该子节点；给组配置父节点时请确认权限插件按预期展开 children。

> **旧节点提醒**：`customrpg.shop`、`customrpg.lottery`、`customrpg.admin.lottery` 和 `customrpg.admin.code` 仍出现在 Core `plugin.yml` 中，但当前没有命令按这些节点做实际判定。授权时请使用 Shop 的 `customrpg.shop.use` / `customrpg.shop.admin`、Lottery 的 `customrpg.lottery.use` / `customrpg.lottery.admin`、Redeem 的 `customrpg.admin.redeem`。

## 配置

### 计数口径

“Core 的 9 个玩法配置”指 `config.yml`、`combat.yml`、`vitals.yml`、`levels.yml`、`stats.yml`、`sets.yml`、`settle.yml`、`repair.yml`、`item-aliases.yml`。此外还有：

- `menus/config.yml`：GUI 框架参数，独立于上述 9 个；
- `items/**/*.yml`：物品模板目录，按文件加载；
- `plugin.yml`：插件描述，不是玩法配置，也不应让运维随意改 `name`、`main`、`depend`。

### `config.yml`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `format-version` | `1` | 配置文件格式版本。 | 必须明确为数字 `1`；否则整份拒绝。 |
| `configuration-status` | `DRAFT` | 配置审核状态/模块启用的发布门禁。 | 只有 `APPROVED` 才允许任何模块激活；缺失或 `DRAFT` 都不启用模块。 |
| `modules` | 全部 `false` | 18 个核心模块开关。 | 必须恰好包含 `core`、`gui`、`level`、`stat`、`settle`、`vital`、`item`、`combat`、`craft`、`economy`、`storage`、`trade`、`shop`、`dungeon`、`lottery`、`quest`、`audit`、`hook`；缺键、未知键、非布尔值均整份失败。 |
| `audit.retention-days` | `180` | 管理员审计保留天数。 | `1–3650`；越界回落默认值。 |
| `audit.purge-interval-hours` | `24` | 过期审计清理周期（小时）。 | `1–720`；越界回落默认值。清理任务只在启动或重新启用 audit 时创建，热重载不会重建。 |

最小结构示例：

```yaml
format-version: 1
configuration-status: APPROVED
modules:
  core: true
  gui: true
  level: true
  stat: true
  settle: true
  vital: true
  item: true
  combat: true
  craft: true
  economy: true
  storage: true
  trade: true
  shop: true
  dungeon: true
  lottery: true
  quest: true
  audit: true
  hook: true
audit:
  retention-days: 180
  purge-interval-hours: 24
```

### `combat.yml`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `mythic-mobs` | `HAND_OVER` | MythicMobs 敌人由谁结算伤害。 | `HAND_OVER`：MM 接管；`CORE`：Core 强制结算；未知值回落 `HAND_OVER` 并告警。 |
| `mortal-gear-restriction.enabled` | `true` | 开启凡器/超凡目标限制。 | 布尔值。 |
| `mortal-gear-restriction.transcendental-targets` | `[RPG_MOB, PLAYER_PVP]` | 视为超凡目标的类型。 | 列表；支持 `RPG_MOB`、`PLAYER_PVP`。 |
| `mortal-gear-restriction.allow-vanilla-targets` | `true` | 普通原版生物是否继续走原版战斗。 | 布尔值；与等级经验无关。 |
| `mortal-gear-restriction.strip-vanilla-weapon-and-enchants` | `true` | 超凡战斗中剥离原版武器与附魔加成。 | 布尔值。 |
| `mortal-gear-restriction.disable-vanilla-shield-block` | `true` | 禁用原版盾牌格挡。 | 布尔值。 |
| `mortal-gear-restriction.bare-hand-base-attack` | `1.0` | 空手/凡器基础攻击。 | 非负数；默认对齐原版空手 1 点。 |
| `mortal-gear-restriction.mortal-attack-tier` | `0` | 凡器攻击按几阶计算。 | 整数，通常为 0。 |
| `mortal-gear-restriction.mortal-defense-tier` | `0` | 原版防具按几阶计算。 | 整数，通常为 0。 |
| `mortal-gear-restriction.warning-message` | `"&c凡器无法抵御超凡单位"` | 凡器警告文本。 | 字符串。 |
| `mortal-gear-restriction.warning-display` | `ACTION_BAR` | 警告显示位置。 | 代码接受的通知位置枚举。 |
| `mortal-gear-restriction.warning-cooldown-seconds` | `3` | 同一玩家警告冷却。 | 非负整数。 |
| `defense-formula.k-constant` | `100.0` | 防御减伤公式 `DEF/(DEF+K)` 的 K。 | 正数。 |
| `defense-formula.penetration-order` | `PERCENT_FIRST` | 百分比穿透与固定穿透的结算顺序。 | `PERCENT_FIRST` 为先百分比后固定。 |
| `block.percent-cap` | `0.90` | 同类百分比减伤合计上限。 | 百分比；默认 90%。 |
| `block.percent-floor` | `-1.00` | 百分比减伤下限。 | 百分比；`-1.00` 表示最多把伤害翻倍。 |
| `block.skill-chance-cap` | `0.75` | 单条技巧格挡触发概率上限。 | 百分比；默认 75%。 |
| `tier-suppression.enabled` | `true` | 开启阶级压制。 | 布尔值。 |
| `tier-suppression.mode` | `GEAR_SCORE` | 阶级压制按装等映射。 | 默认 `GEAR_SCORE`。 |
| `tier-suppression.apply-to-true-damage` | `1.0` | 真实伤害吃多少阶级压制。 | `0–1`；`0.5` 表示吃一半。 |
| `tier-suppression.high-vs-low-bonus` | `0.0` | 高打低时额外增伤。 | 默认 0；用于禁止或调整“下克上”外的反向加成。 |
| `tier-suppression.gear-tier-boundaries` | `[0,20,30,40,50,60,70,80,90,101]` | 装等到阶位的边界。 | 单调递增边界；默认 0–19 为 1 阶，90–100 为 9 阶。 |
| `tier-suppression.within-tier.per-point` | `0.01` | 同阶装等差每点减伤。 | 百分比。 |
| `tier-suppression.within-tier.cap` | `0.10` | 同阶装等差减伤上限。 | 百分比。 |
| `tier-suppression.table` | `0→0.00, 1→0.60, 2→0.85, 3→0.95, 4→0.99` | 跨阶减伤锚点。 | 以防守阶减攻击阶为键；≥4 阶按 0.99。 |
| `status.bleed.expiration-ticks` | `100` | 流血总时长。 | Tick；1 tick = 50ms。 |
| `status.bleed.tick-interval-ticks` | `20` | 每层流血扣血间隔。 | Tick。 |
| `status.bleed.max-stacks` | `5` | 流血最大层数。 | 正整数。 |

`combat.yml` 已移除旧的 `vanilla-override` 段；环境伤害改由 `vitals.yml` 的 `vanilla-override.environment-damage` 读取。不要继续把旧开关当作可调项。

### `vitals.yml`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `health.natural-regen.mode` | `VANILLA` | 自然回血模式。 | `VANILLA` / `PERCENT` / `OFF`。 |
| `health.natural-regen.vanilla.min-food-level` | `18` | 原版式回血的最低饱食度。 | 整数。 |
| `health.natural-regen.vanilla.interval-ticks` | `80` | 原版式回血间隔。 | Tick。 |
| `health.natural-regen.vanilla.heal-amount` | `1.0` | 每次回血量。 | 数字。 |
| `health.natural-regen.vanilla.exhaustion-per-heal` | `6.0` | 每次回血消耗的疲劳值。 | 数字；0 表示不消耗饥饿。 |
| `health.natural-regen.percent-per-sec` | `0.0125` | `PERCENT` 模式每秒回血比例。 | 百分比；仅 `PERCENT` 模式读取。 |
| `status-control.disable-milk-clear` | `true` | 牛奶不能清除负面状态。 | 布尔值。 |
| `status-control.disable-honey-clear` | `true` | 蜂蜜不能清除负面状态。 | 布尔值。 |
| `status-control.disable-totem-clear` | `true` | 图腾不消除负面状态。 | 布尔值。 |
| `status-control.regen-blocking-statuses` | `["collapse"]` | 阻止自然回血的状态 ID。 | 字符串列表。 |
| `shield.max-hp-ratio` | `0.5` | 护盾上限占最大生命的比例。 | 百分比。 |
| `shield.decay-per-sec-out-of-combat` | `0.10` | 脱战后每秒消失的护盾上限比例。 | 百分比。 |
| `combat-tag-seconds` | `10` | 造成/受到伤害后的战斗标记时长。 | `0–600`。 |
| `energy.regen-per-second` | `1.0` | 战斗中每秒精力恢复。 | `0–1000`。 |
| `energy.out-of-combat-multiplier` | `4.0` | 脱战后的精力恢复倍率。 | `0–100`。 |
| `vanilla-override.environment-damage.fall-max-hp-percent-per-block` | `0.03` | 摔落每格扣除最大生命比例。 | 百分比。 |
| `vanilla-override.environment-damage.fall-free-blocks` | `3` | 摔落免伤格数。 | `0–256`。 |
| `vanilla-override.environment-damage.fire-dot-max-hp-percent` | `0.02` | 火焰每次伤害比例。 | 百分比。 |
| `vanilla-override.environment-damage.fire-dot-interval-ticks` | `20` | 火焰伤害间隔。 | Tick，`1–72000`。 |
| `vanilla-override.environment-damage.poison-dot-max-hp-percent` | `0.02` | 中毒每次伤害比例。 | 百分比。 |
| `vanilla-override.environment-damage.poison-dot-interval-ticks` | `20` | 中毒伤害间隔。 | Tick，`1–72000`。 |
| `vanilla-override.environment-damage.lava-max-hp-percent` | `0.06` | 岩浆单次伤害比例。 | 百分比。 |
| `vanilla-override.environment-damage.drowning-max-hp-percent` | `0.02` | 溺水单次伤害比例。 | 百分比。 |
| `vanilla-override.environment-damage.void-max-hp-percent` | `1.00` | 虚空单次伤害比例。 | 百分比；默认 100%。 |
| `vanilla-override.environment-damage.explosion-max-hp-percent` | `0.20` | 爆炸单次伤害比例。 | 百分比。 |

`vitals.yml` 允许缺项并使用内置默认值，但显式写出的类型/范围错误会让整份配置失败并保留上一份。旧键 `health.natural-regen-percent-per-sec` 仍被识别，等价于 `health.natural-regen.percent-per-sec`，新配置应使用后者。

### `levels.yml`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `max-level` | `100` | 等级总上限。 | 正整数；满级后经验停止累积。 |
| `exp-curve.base` | `100` | 升级曲线基础值。 | 正数。 |
| `exp-curve.growth` | `1.15` | 每级经验增长系数。 | 数字。 |
| `tiers.1` … `tiers.9` | `1:0–19`、`2:20–29`、`3:30–39`、`4:40–49`、`5:50–59`、`6:60–69`、`7:70–79`、`8:80–89`、`9:90–100` | 阶位区间。 | 每阶写 `min-level` / `max-level`；0 阶由代码推导，不在表内单独配置。 |
| `tiers.<n>.advance.mode` | 2 阶 `CONFIRM`，3 阶 `AUTO` | 离开该阶的方式。 | `AUTO` / `CONFIRM`。 |
| `tiers.<n>.advance.exp-at-cap` | `PAUSE` | 到上限但未满足升阶要求时的经验行为。 | `PAUSE` 等由解析器支持的策略。 |
| `tiers.<n>.advance.requirements` | 2 阶击杀 `mm_ash_warden×1` 或物品 `tier3_sigil×1`；3 阶任务 `quest_dungeon_intro` | 升阶要求列表。 | 元素类型至少支持 `KILL`、`ITEM`、`QUEST`；默认任一满足，可配置全满足。 |
| `unranked.enter-tier-1.by-level` | `1` | 达到该等级自动进入 1 阶。 | `0` 关闭该入口。 |
| `unranked.enter-tier-1.by-quest` | `""` | 完成指定任务自动进入 1 阶。 | 空串关闭；多个任务可用逗号分隔。 |
| `item-tier.enforce-item-tier` | `true` | 装备阶位不足时禁止使用。 | `true` 禁止；`false` 允许但按超阶惩罚。 |
| `item-tier.over-tier-stat-multiplier` | `0.75` | `enforce-item-tier: false` 时每超 1 阶的属性倍率。 | 数字；超 4 阶归 0。 |
| `kill-exp.default` | `10` | 未单独配置的 RPG 怪物击杀经验。 | 数字。 |
| `kill-exp.vanilla.enabled` | `false` | 原版生物是否给等级经验。 | 布尔值；非法值回落 `false` 并告警。 |
| `kill-exp.vanilla.by-type` | `ZOMBIE: 5`、`SKELETON: 6` | 原版实体类型经验覆盖。 | 实体类型到数值的映射。 |
| `kill-exp.mythic-mobs` | `mm_mob_abyss_spawn: 25` | MythicMobs 实体 ID 经验覆盖。 | 实体 ID 到数值的映射。 |
| `exp-sources.kill` | `{ enabled: true }` | 刷怪经验开关与基础倍率。 | `enabled` 布尔；可选 `multiplier` 默认 `1.0`。 |
| `exp-sources.quest` | `{ enabled: true }` | 任务经验开关与基础倍率。 | 同上。 |
| `exp-sources.dungeon` | `{ enabled: true }` | 副本经验开关与基础倍率。 | 同上；副本独立记账。 |
| `exp-sources.item` | `{ enabled: true }` | 道具经验开关与基础倍率。 | 同上；必须由道具模块显式传入 `ITEM`。 |

升阶要求最小示例：

```yaml
tiers:
  2:
    min-level: 20
    max-level: 29
    advance:
      mode: CONFIRM
      exp-at-cap: PAUSE
      requirements:
        - { type: KILL, mythic-id: mm_ash_warden, amount: 1 }
        - { type: ITEM, id: tier3_sigil, amount: 1 }
```

### `stats.yml`

`stats.yml` 的注释称“15 项”，但样例实际包含 **16 个键**；以实际键为准：

| `base` 下的键 | 默认值 | 作用/说明 |
|---|---|---|
| `max-health` | `20.0` | 最大生命；最低会被抬到 1。 |
| `attack` | `1.0` | 基础攻击；默认对齐原版空手。 |
| `defense` | `0.0` | 防御减伤基数。 |
| `flat-penetration` | `0.0` | 固定穿透。 |
| `percent-penetration` | `0.0` | 百分比穿透；上限 0.80。 |
| `crit-chance` | `0.0` | 暴击率；上限 1.00。 |
| `crit-damage` | `0.0` | 暴击伤害加成；最终暴击为 1.5 + 本值。 |
| `lifesteal` | `0.0` | 吸血比例；上限 1.00。 |
| `regen` | `0.0` | 每秒额外回血点数。 |
| `will` | `0.0` | 意志检定加值。 |
| `sanity-resistance` | `0.0` | 理智伤害减免比例。 |
| `frenzy-bonus` | `0.0` | 狂热时计入攻击的百分比加成。 |
| `kill-sanity` | `0.0` | 每次击杀恢复的理智。 |
| `max-energy` | `20.0` | 精力上限。 |
| `shield` | `0.0` | 进战斗时获得的一次性护盾。 |
| `attack-speed` | `0.0` | 攻击速度百分比加成；范围 `-0.50–2.00`。 |

未写属性按 0 计算；未知属性、`NaN`、无穷和非法类型会让整份配置失败。

### `sets.yml`

```yaml
sets:
  abyss_knight:
    name: "深渊骑士"
    pieces: [abyss_helmet_t1, abyss_chestplate_t1, abyss_leggings_t1, abyss_boots_t1, abyss_sword_t1]
    bonuses:
      2: { defense: 10 }
      3: { attack: 8 }
      4: { max-health: 10 }
      5: { flat-penetration: 10, percent-penetration: 0.10, crit-chance: 0.10 }
```

| 键 | 样例值 | 作用/校验 |
|---|---|---|
| `sets.<id>.name` | `"深渊骑士"` | 显示名。 |
| `sets.<id>.pieces` | 深渊四件防具 + `abyss_sword_t1` | 计件模板 ID 列表。只比较模板 ID，不看实例装等、词条或强化。 |
| `sets.<id>.bonuses.<件数>` | `2/3/4/5` | 达到件数时追加属性；四档会累加，不是只取最高档。 |
| `sets.<id>.bonuses.<件数>.<属性>` | 见上方样例 | 必须使用 `stats.yml` 的合法属性键；百分比类写小数，`0.10` 即 10%。 |

### `settle.yml`

| 键 | 默认值 | 作用/校验 |
|---|---|---|
| `tax.enabled` | `true` | 交易税总开关。 |
| `tax.face-to-face` | `0.05` | 面对面交易税率。 | 
| `tax.market` | `0.10` | 交易行/拍卖成交税率。 |
| `tax.system-shop` | `0.00` | 系统商店税率；默认商店只卖不收。 |
| `tax.exempt-in-dungeon-party` | `true` | 同副本小队成员分配是否免税。 |
| `tax.rounding` | `CEILING` | 税额取整；默认向上取整到 0.01。 |
| `scenes.face-to-face` | `true` | 面对面场景是否收税。 |
| `scenes.market` | `true` | 交易行场景是否收税。 |
| `scenes.system-shop` | `false` | 系统商店场景是否收税。 |
| `alarm.cross-owner-window-minutes` | `30` | 同一唯一 ID 跨 owner 易手的告警窗口。 |
| `alarm.cross-owner-threshold` | `2` | 窗口内出现多少个不同 owner 时告警。 |

税率允许写小数或百分数字符串；越界会回落安全默认值，不会阻止启动。

### `repair.yml`

| 键 | 默认值 | 作用/校验 |
|---|---|---|
| `enabled` | `true` | 修理功能总开关。 |
| `currency` | `GOLD` | 修理货币；`GOLD` 或 `POINTS`。 |
| `cost.per-missing-point` | `5.0` | 每缺失 1 点耐久的基准价；必须大于 0。 |
| `cost.minimum` | `1.0` | 普通修理最低价。 |
| `cost.maximum` | `500.0` | 普通修理最高价。 |
| `cost.tier-multiplier` | `0.15` | 每提升 1 个装备阶增加的系数；3 阶为 `1 + 3×0.15`。 |
| `npc.ids` | `[repair_smith]` | 可打开修理菜单的 NPC ID；留空不启用 NPC 入口。 |
| `npc.require-sneak` | `true` | 与修理 NPC 交互是否必须潜行。 |
| `workbench.block` | `SMITHING_TABLE` | 右键打开修理菜单的方块 Material。 |
| `workbench.require-sneak` | `true` | 与修理方块交互是否必须潜行。 |
| `profession.permission` | `customrpg.repair.profession` | 修理副职权限节点。 |
| `profession.fee-multiplier` | `0.8` | 副职折扣；`0.8` 表示八折。 |
| `profession.require-sneak` | `true` | 副职替别人修理时是否必须潜行。 |
| `profession.allow-other-players` | `true` | 是否允许副职替其他玩家打开修理菜单。 |

修理只扫描背包 `0–40` 格中的 RPG 武器，只支持整件修满，不支持部分修理；费用由实际操作者支付。

### `item-aliases.yml`

| 键 | 默认值 | 作用/校验 |
|---|---|---|
| `aliases` | `{}` | 旧模板 ID → 新模板 ID 的映射。允许链式映射，禁止自映射和循环；目标不存在时启动日志告警。 |

旧装备在登录、背包扫描或物品写回时会把 PDC 中的旧模板 ID 原位迁移为新 ID。只改模板属性、不改 ID 时无需登记别名。

### `menus/config.yml`

| 键 | 默认值 | 作用/校验 |
|---|---|---|
| `configuration-status` | `DRAFT` | GUI 模块发布门禁；只接受 `APPROVED`，否则拒绝启用 GUI。 |
| `click-debounce-millis` | `50` | 同一玩家点击防抖窗口（毫秒）。 |
| `display-sweep-interval-ticks` | `20` | 背包展示物兜底清扫间隔（tick）。 |

缺任意一个键，GUI 模块会拒绝启动；热重载失败时保留上一份生效配置。

### `items/**/*.yml`

物品模板是 Core 的物品配置目录，不是 `config.yml` 的内嵌段。支持单文件一个模板，也支持文件内 `templates:` 列表。

| 字段 | 必要性/默认 | 作用/校验 |
|---|---|---|
| `id` | 必填 | 模板唯一 ID。 |
| `type` | 必填 | `WEAPON` / `ARMOR` / `CONSUMABLE` / `BAG` / `MATERIAL` / `ACCESSORY` / `GEM` / `SHIELD`。 |
| `name` | 必填 | 显示名，可含颜色代码。 |
| `craftengine-id` | 可选 | CraftEngine 外观 ID。 |
| `quality` | 可选 | 品质枚举；未知品质拒绝。 |
| `tier` | 可选 | 模板阶位；与 `item-level` 的映射应一致。 |
| `item-level` | `0` | 初始装等；用于阶位映射、阶级压制和使用门槛展示。 |
| `use-tier` | 可选 | 使用阶级门槛；0 为无门槛。 |
| `growable` | `false` | 是否允许升阶。 |
| `max-tier` | `0` | 可升到的最高阶；`growable: true` 时必须配置。 |
| `upgrade.tiers` | 空 | 键为目标阶，值可写 `item-level` 和相对当前模板的属性增量；一次只升一阶。 |
| `stackable` | 由类型/可选值决定 | 是否可堆叠；容器和灵魂绑定物品不能可堆叠。 |
| `tags` | 空 | 业务标签列表；背包必须有 `customrpg:bag`。 |
| `bind-on-pickup` | `false` | 拾取即绑定。 |
| `gem-slots` | `0` | 初始宝石孔数量。 |
| `max-gem-slots` | 未写时回退 | 创建时锁定的最大可打孔数。 |
| `set-id` | 可选 | 套装 ID，对应 `sets.yml`。 |
| `base-stats` | 空 | 属性键到数值；只能使用 `stats.yml` 的合法属性。 |
| `affix-pool` | 空 | `pool-id` + `roll-count`；池不存在时不摇词条。 |
| `block` | 空列表 | 防守方格挡词条，元素含 `kind`、`stage`、`percent`、`flat`、`chance`。 |
| `final-bonus` | 空列表 | 攻击方最终加伤词条，元素含 `kind`、`percent`、`chance`。 |
| `durability` | 空 | `max` + `per-hit`；0 耐久只失效，不碎。 |
| `weapon-skill` | 可选 | 严格字段：`id`、`energy-cost`、`cooldown-seconds`、`power-multiplier`。 |
| `bag-capacity` | 无 | 背包容量，只能为 9 的倍数且范围 `9–54`。 |
| `soulbound` | 老模板不写为 `false` | 是否永不可转移。 |
| `tradable` | 老模板不写为 `true` | 是否允许正规通道交易。 |
| `use` | 仅 `CONSUMABLE` | 严格字段：`heal`、`exp`、`sanity-restore`、`cooldown-seconds`、`consume`；至少写一个效果，未知键拒绝整份。 |

`use.heal` 范围 `(0,1000]`、`use.exp` 范围 `(0,100000]`、`use.sanity-restore` 范围 `(0,1000]`、冷却 `0–3600` 秒。未知顶层键会保留到 `extras`，不参与核心属性计算，也不会自动变成可用功能。

## 数据与持久化

### 物品 PDC

Core 的物品实例键名统一带 `item_` 前缀。Bukkit 按插件名 `CustomRPG-Core` 生成的实际 PDC 命名空间是 `customrpg-core`；旧版/手工物品可能仍使用兼容命名空间 `customrpg`，读取方应同时识别两者。下表只列键名，实际访问时为 `<命名空间>:<键名>`：

| PDC 键 | 含义 |
|---|---|
| `item_template` | 模板 ID；存在即代表 CustomRPG 物品。 |
| `item_uid` | 不可堆叠物品的唯一 ID。 |
| `item_format` | 实例数据格式版本。 |
| `item_template_version` | 成装时的模板配置版本，用于刷新判断。 |
| `item_level` / `item_tier` / `item_use_tier` | 当前装等、当前阶位、使用门槛。 |
| `item_bound_owner`（语义别名 `owner`） | 当前归属玩家 UUID；绑定物品不可随意转手。 |
| `item_soulbound` / `item_tradable` | 灵魂绑定与可交易标记。 |
| `item_affixes` | 随机词条实例。 |
| `item_gems` | 已镶宝石。 |
| `item_gem_slots_open` / `item_gem_slots_max` | 当前已开孔数/创建时锁定的最大孔数。 |
| `item_block` / `item_final_bonus` | 实例化的格挡与最终加伤词条。 |
| `item_durability` | 自定义当前耐久；旧物品缺键按满耐久处理。 |

模板本身只在 `items/**/*.yml` 和内存注册表；物品实例不在数据库里，实例数据随 `ItemStack` 的 PDC 保存。

### 数据库

数据库连接**只从环境变量读取**，没有硬编码地址、账号或密码。

| 环境变量 | 说明 |
|---|---|
| `CUSTOMRPG_DB_HOST` | 主机名/IP。 |
| `CUSTOMRPG_DB_PORT` | 端口。 |
| `CUSTOMRPG_DB_NAME` | 数据库名。 |
| `CUSTOMRPG_DB_USER` | 用户。 |
| `CUSTOMRPG_DB_SECRET` | 密码/密钥。 |
| `CUSTOMRPG_DB_SCHEMA_TABLE` | 迁移版本表名，必须以 `crpg_` 开头。 |
| `CUSTOMRPG_DB_POOL_SIZE` | 连接池大小。 |
| `CUSTOMRPG_DB_ACQUIRE_TIMEOUT_MS` | 获取连接超时（毫秒）。 |
| `CUSTOMRPG_DB_MIGRATION_LOCK_TIMEOUT_SECONDS` | 迁移锁等待（秒）。 |
| `CUSTOMRPG_DB_SCHEMA_APPROVED` | 必须显式为 `true` 才应用表结构迁移。 |

实际建表：

| 表 | 用途 |
|---|---|
| `crpg_players` | 玩家名/UUID 快照。 |
| `crpg_balances` | 金币/点券余额。 |
| `crpg_ledger` | 资金流水；后增补 `actor`、`idem_key`。 |
| `crpg_claim_box` | 待领取箱物品/货币；后增补 `reason`。 |
| `crpg_claim_deposits` | 待领取投递幂等记录。 |
| `crpg_settle_escrow` | 旧式结算托管待处理记录。 |
| `crpg_escrow_hold` | 多物品/金额托管头表；后增补 `debited`。 |
| `crpg_escrow_item` | 托管物品子表。 |
| `crpg_settle_delivery` | 直接成交幂等记录。 |
| `crpg_item_flow` | 可堆叠物品流水。 |
| `crpg_item_uid_audit` | 唯一物品 ID 审计/重复防护。 |
| `crpg_levels` | 玩家等级、经验、阶与升阶进度缓存。 |
| `crpg_exp_awards` | 幂等经验入账记录。 |
| `crpg_player_status` | 玩家状态持久化。 |
| `crpg_admin_audit` | 管理员操作审计，默认保留 180 天。 |

当 `CUSTOMRPG_DB_SCHEMA_APPROVED` 不为 `true` 时，数据库能力不会建表/启用；Core 仍可加载，但依赖数据库的经济、仓库、交易和结算会降级或不可用。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| 增补插件 | 通过 `com.customrpg.api` 的等级、属性、生命、物品、经济、菜单、结算、审计和命令注册接口接入；禁止直接依赖 Core 内部包。 |
| `CraftEngine` | 物品模板 `craftengine-id` 与外观桥接；缺失时使用原版材质/名称回退。 |
| `MythicMobs` | `combat.yml` 的 `mythic-mobs` 决定 MM 敌人是否由 MythicMobs 接管；非 MM 的 RPG 怪仍走 Core 管线。 |
| `WorldGuard` | Sanity、Dungeon、Quest、Craft 等通过 Core 的 `RegionService` 查询区域。 |
| `LuckPerms` | Core 只使用 Bukkit 权限接口；权限默认值由 `plugin.yml` 注册，LuckPerms 负责实际分配。 |
| `PlaceholderAPI` | 通过 hook 模块提供 RPG 占位符；缺失时只失去占位符输出。 |
| `packetevents` | 供需要包体级表现/交互的增补使用；Core 不强制安装。 |
| `BetterModel` | 供动作/模型表现使用；缺失时模型动画降级。 |

Core 对外事件/服务包括 `LevelService`、`StatService`、`VitalService`、`ItemService`、`EconomyService`、`SettlementService`、`ClaimBoxService`、`MenuApi`、`RegionService`、`AuditService` 等；增补的具体事件与字段以对应页面为准。

## 运维与排错

- **先检查 `config.yml` 的审核状态**：`configuration-status` 不是 `APPROVED` 时，所有模块都不会启动；不要只盯着某个玩法模块。
- **热重载**：`/crpg admin reload` 会重读 Core 与已注册模块；审计清理任务不会因热重载重建，修改 `audit.purge-interval-hours` 后需重启或重新启用 audit 模块。
- **配置拒绝**：YAML 类型/范围/未知键错误通常会保留上一份生效配置，并在日志中给出完整键路径；修复后再次 reload。
- **缺省默认值**：`vitals.yml` 与 `settle.yml` 对缺项较宽容；`config.yml`、`menus/config.yml` 的模块开关/状态字段则严格。
- **数据库不可用**：检查 9 个必要环境变量和 `CUSTOMRPG_DB_SCHEMA_APPROVED=true`；没有 JDBC 驱动时 Paper 日志会提示库解析失败。
- **物品模板问题**：先用 `/crpg admin item list` 查模板是否加载，再用 `/crpg admin item probe <模板id>` 检查生成结果；模板非法通常是整个文件/目录加载失败，不是单件静默跳过。
- **属性/伤害问题**：用 `/crpg admin stats <玩家>` 看最终值，用 `/crpg admin debug damage` 看九阶段报告，用 `/crpg admin check` 查跨插件待办。
- **权限差异**：`customrpg.admin.code` 在 Core `plugin.yml` 中存在，但 Core 当前没有独立 code 命令；Redeem 插件使用自己的权限设计时，不要仅凭 Core 节点推断其实际命令权限。

## 相关页面

- [[快速开始|快速开始]]
- [[模块总览|模块总览]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[开发者指南|开发者指南]]
- [[安全与运维|安全与运维]]
