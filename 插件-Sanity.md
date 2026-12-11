# 理智（Sanity）插件

> 插件名 `CustomRPG-Sanity`，类型为生存/心理状态增补插件。它维护玩家理智值、污染区扣除与安全区恢复、清醒/动摇/狂热三阶段、意志检定、美德预设和崩溃状态，并把阶段修正交给 Core 的属性与伤害管线。

## 职责

- 维护每名玩家的当前理智、最大值、阶段、美德预设和意志检定冷却。
- 按固定周期读取玩家所在 WorldGuard 区域：命中 `drain-regions` 时扣理智，不在任何污染区时视作安全区并缓慢恢复。
- 理智降到 0 时触发 `1d20 + 意志` 检定；成功触发美德爆发并恢复理智，失败进入 BOUND 崩溃。
- 崩溃期间挂载 `collapse` 状态、持续流血、施加原版负面效果；理智恢复到 30 及以上时自动脱离。
- 把阶段修正注册到 Core：理智伤害倍率、防御/格挡倍率、承伤倍率、攻击倍率、暴击伤害加成等。
- 对外提供理智读数、意志冷却读数和 `SanityChangeEvent`、`WillCheckEvent`，供 HUD、商店、物品与脚本使用。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不启用；理智需要 Core 的属性、生命、状态、菜单和区域服务。 |
| 软依赖 | `WorldGuard` | 经 Core 的 `RegionService` 访问；缺失时污染区扣除/安全区恢复暂停，崩溃巡检仍继续。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 阶段修正和读数组件在 Core 服务就绪后注册。 |
| 配置失败 | 整份拒绝并保留上一份 | `sanity.yml` 缺少非展示项、类型错或范围错时拒绝启动，不使用半份数值。 |
| 展示降级 | `vignette` 可省 | 狂热暗角属于展示能力，缺失/未接入时降级并告警，不阻断理智核心逻辑。 |

## 命令

所有命令挂在 `/crpg` 下，不注册独立 Bukkit 命令。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg admin sanity set <玩家> <数值>` | 将在线玩家的理智直接设为指定值，并触发相应的阶段/崩溃维护。 | `customrpg.admin.vital` |
| `/crpg admin sanity add <玩家> <增减值>` | 只调整理智（正数恢复、负数扣除），不直接净化崩溃。 | `customrpg.admin.vital` |
| `/crpg sanity virtue` | 查看当前美德预设和使用方法。 | `customrpg.use` |
| `/crpg sanity virtue <DAMAGE\|HEAL\|SHIELD>` | 切换美德预设；仅玩家、仅脱战时允许。 | `customrpg.use` |

`admin sanity set/add` 要求目标在线；`set` 的数值不合法会直接提示，`add` 的增减值可为负数。`sanity virtue` 在战斗中会返回 `IN_COMBAT`，不能靠反复点命令绕过脱战限制。

## 权限节点

Sanity 的 `plugin.yml` **没有自己的 `permissions` 段**；命令使用 Core 节点：

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.use` | `true` | 使用个人 RPG 功能。 | `/crpg sanity virtue`；由 Core 定义。 |
| `customrpg.admin.vital` | `op` | 调试修改玩家理智等生命状态。 | `/crpg admin sanity set/add`；由 Core 定义，且是 `customrpg.admin` 的 child。 |

不要给普通玩家授予 `customrpg.admin` 来“顺便”开放美德命令；美德命令只需要 `customrpg.use`。管理员节点是理智修正命令的额外限制。

## 配置

配置文件是 `plugins/CustomRPG-Sanity/sanity.yml`，这是本插件的唯一玩法 YAML。

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `default-max` | `100.0` | 新玩家理智上限。 | `1–100000`。 |
| `respawn-reset-value` | `100.0` | 死亡复活后的理智值。 | `0–default-max`。 |
| `drain-interval-seconds` | `15` | 区域判定/安全区恢复周期。 | `1–3600` 秒。 |
| `drain-regions` | `abyss_layer1: 1.0` | WorldGuard 区域名到每次扣除值的映射。 | 值必须非负且不超过上限；区域名按 WorldGuard 实际名称填写。 |
| `safe-recover-per-check` | `1.0` | 不在任何污染区时每次恢复的理智。 | `0–default-max`。 |
| `stages.sane.min` | `70` | 清醒阶段下限（含边界）。 | 必须大于动摇下限、且大于 0。 |
| `stages.sane.sanity-dmg-mult` | `0.9` | 清醒阶段受到的理智伤害倍率。 | 数字；默认减免 10%。 |
| `stages.shaken.min` | `30` | 动摇阶段下限。 | 必须介于清醒与狂热之间。 |
| `stages.shaken.def-mult` | `0.9` | 动摇阶段防御倍率。 | 数字。 |
| `stages.shaken.block-mult` | `0.9` | 动摇阶段格挡词条倍率。 | 数字；乘在百分比与固定格挡值上，触发概率不变。 |
| `stages.shaken.fake-sound-chance` | `0.05` | 动摇阶段单发假脚步声概率。 | `0–1`。 |
| `stages.frenzied.min` | `0` | 狂热阶段下限。 | 代码要求恰好为 0。 |
| `stages.frenzied.def-mult` | `0.7` | 狂热阶段防御倍率。 | 数字。 |
| `stages.frenzied.taken-dmg-mult` | `1.2` | 狂热阶段承伤倍率。 | 数字；默认增加 20% 承伤。 |
| `stages.frenzied.atk-mult` | `1.15` | 狂热阶段攻击倍率。 | 数字。 |
| `stages.frenzied.crit-dmg-add` | `0.25` | 狂热阶段暴击伤害加值。 | 与基础暴击伤害相加。 |
| `stages.frenzied.vignette` | `true` | 狂热阶段屏幕边缘暗角。 | 展示类布尔值；未接入屏幕效果时可省/降级。 |
| `will-check.dice` | `20` | 意志检定骰面数。 | 默认 d20。 |
| `will-check.dc` | `16` | 检定难度。 | 整数。 |
| `will-check.max-success-chance` | `0.70` | 意志堆叠后的成功率上限。 | `0–1`。 |
| `will-check.cooldown-seconds` | `300` | 检定成败统一冷却。 | 非负秒；冷却期内理智归零直接崩溃。 |
| `will-check.pass-reward.restore-sanity` | `70.0` | 检定成功后恢复的理智。 | 数字。 |
| `will-check.pass-reward.burst-damage-mult` | `1.50` | 美德 `DAMAGE` 的单次增伤倍率。 | 只给第一个命中目标。 |
| `will-check.pass-reward.burst-heal-percent` | `0.35` | 美德 `HEAL` 立即回复的最大生命比例。 | 百分比。 |
| `will-check.pass-reward.burst-shield-percent` | `0.30` | 美德 `SHIELD` 获得的护盾比例。 | 百分比。 |
| `fail-collapse.purify-tier` | `BOUND` | 崩溃的净化等级。 | 必须恰为 `BOUND`；其他值拒绝启动。 |
| `fail-collapse.vanilla-effects` | `["SLOWNESS:2", "NAUSEA:1"]` | 崩溃时套用的原版效果。 | 字符串列表，格式 `效果:等级`。 |
| `fail-collapse.bleed-max-hp-percent` | `0.03` | 崩溃流血每次占最大生命比例。 | 百分比。 |
| `fail-collapse.bleed-interval-ticks` | `40` | 崩溃流血间隔。 | Tick。 |
| `fail-collapse.duration-seconds` | `600` | 崩溃状态刷新时长。 | 秒。 |

完整骨架示例：

```yaml
default-max: 100.0
respawn-reset-value: 100.0
drain-interval-seconds: 15
drain-regions:
  abyss_layer1: 1.0
safe-recover-per-check: 1.0
stages:
  sane:     { min: 70, sanity-dmg-mult: 0.9 }
  shaken:   { min: 30, def-mult: 0.9, block-mult: 0.9, fake-sound-chance: 0.05 }
  frenzied: { min: 0, def-mult: 0.7, taken-dmg-mult: 1.2, atk-mult: 1.15, crit-dmg-add: 0.25, vignette: true }
will-check:
  dice: 20
  dc: 16
  max-success-chance: 0.70
  cooldown-seconds: 300
  pass-reward: { restore-sanity: 70.0, burst-damage-mult: 1.50, burst-heal-percent: 0.35, burst-shield-percent: 0.30 }
fail-collapse:
  purify-tier: BOUND
  vanilla-effects: ["SLOWNESS:2", "NAUSEA:1"]
  bleed-max-hp-percent: 0.03
  bleed-interval-ticks: 40
  duration-seconds: 600
```

校验规则：

- 阶段必须满足 `sane.min > shaken.min > 0`，且 `frenzied.min == 0`。
- `respawn-reset-value` 不得超过 `default-max`，区域扣除不得为负。
- 缺少任意非展示项、出现非法枚举或越界都会整份拒绝；展示类字段可以省略。
- 污染区命中的同名区域会相加；不在任何污染区即视为安全区并执行恢复。

## 数据与持久化

### 玩家数据

| 文件 | 键 | 说明 |
|---|---|---|
| `plugins/CustomRPG-Sanity/playerdata/<uuid>.yml` | `sanity` | 当前理智值。 |
| 同上 | `virtue_preset` | 美德预设：`DAMAGE` / `HEAL` / `SHIELD`。 |
| 同上 | `will_cd_until` | 意志检定冷却截止时刻：Unix 毫秒时间戳（由 `System.currentTimeMillis()` 计算并写入）；`0` 表示无冷却。 |

玩家数据采用单线程异步写入，关服 `flush` 最多等待 5 秒。写入队列/内存快照不替代磁盘文件；不要在服务器运行中直接编辑 playerdata。

### MySQL 迁移登记

插件登记了迁移版本 1000 和表：

```sql
CREATE TABLE IF NOT EXISTS crpg_sanity (
  uuid CHAR(36) PRIMARY KEY,
  sanity DOUBLE NOT NULL DEFAULT 100.0,
  virtue_preset VARCHAR(16) NOT NULL DEFAULT 'DAMAGE',
  will_cd_until BIGINT NOT NULL DEFAULT 0
);
```

**当前实现实际读写 `playerdata/*.yml`；MySQL 出口尚未开放，`crpg_sanity` 只是迁移 DDL 登记。** 不要把修改表内容当作理智持久化的生效方式。

### 内存状态

- 已加载玩家的理智、阶段、美德、崩溃状态、检定冷却保存在内存快照中。
- 区域判定按 `drain-interval-seconds` 调度；崩溃流血按 `bleed-interval-ticks` 调度。
- 玩家退出后由存储层异步落盘；服务器关闭时执行 flush。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| Core `RegionService` | 获取玩家所在 WorldGuard 区域集合；WorldGuard 未安装/适配器不可用时区域扣除与安全恢复暂停。 |
| Core `StatService` | 注册阶段属性乘区：防御、攻击、暴击伤害等。 |
| Core `CombatModifierService` | 应用承伤倍率与格挡倍率；阶段变化会重新汇总战斗修正。 |
| Core `VitalService` | 恢复生命、添加护盾、读取最大生命、执行崩溃流血。 |
| Core `StatusService` | 挂载/维护 `collapse` 状态；崩溃解除时清理相关状态。 |
| Core 物品使用 | 消耗品 `use.sanity-restore` 走理智恢复入口；未安装 Sanity 时物品跳过该效果。 |
| HUD | 通过 `PlayerReadoutSource` 提供 `sanity` 与 `will_cooldown` 读数，HUD 不需要直接依赖 Sanity 的内部类。 |
| 其他插件 | 监听 `SanityChangeEvent`、`WillCheckEvent`；商店等模块通过理智读数实现门槛。 |

## 运维与排错

- **重载**：`/crpg admin reload` 会触发 Sanity 配置重读；失败时保留上一份，检查日志中的 `sanity.yml` 键路径。
- **区域不扣/不回**：确认 WorldGuard 已安装、Core 的 `RegionService` 已注册、`drain-regions` 的区域名与 WG 中的实际 ID 完全一致。无 `RegionService` 时会明确打印“污染区扣除与安全区恢复暂停”。
- **一直崩溃**：检查理智是否维持在 30 以下、`fail-collapse.duration-seconds` 是否过长、`bleed-interval-ticks` 是否过密；用 `/crpg admin sanity add` 恢复后再观察。
- **美德无法切换**：确认玩家已脱战（10 秒内无造成/承受伤害）、数据已加载，并使用 `DAMAGE` / `HEAL` / `SHIELD` 三个枚举。
- **暗角没有出现**：这是展示降级，不是理智阶段失效；检查 `stages.frenzied.vignette` 与屏幕效果适配器日志。
- **日志关键字**：`CustomRPG-Sanity`、`sanity.yml`、`RegionService`、`crpg_sanity`、`collapse`、`WillCheckEvent`、`SanityChangeEvent`。

## 相关页面

- [[模块总览|模块总览]]
- [[战斗与成长|战斗与成长]]
- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
