# 抽奖（Lottery）插件

> 插件名 `CustomRPG-Lottery`，类型为玩法增补插件，一句话定位：以公开权重、可跨重启的批次流水和保底/每日限额，承载金币池与点券池。

## 职责

- 从 `plugins/CustomRPG-Lottery/lotteries/*.yml` 读取多个独立奖池，一个文件一个奖池。
- 展示奖池列表、单抽/多抽、公开概率、今日已抽数量与保底进度。
- 按权重抽取 `ITEM`、`CURRENCY`、`EMPTY` 三类结果，支持档位公告。
- 执行每日抽数限制、冷却和保底规则；每日限额按抽数计，不按“操作次数”计。
- 先固定结果并写入 journal，再扣款和逐项发放；异常批次可在重启后恢复或进入人工核对。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不启用本插件；经济、物品、待领取箱和菜单均依赖核心服务。 |
| 软依赖 | 无 | `plugin.yml` 没有声明额外软依赖。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 配置与本地奖池可以先装配，核心 API、命令注册表、经济、物品、待领取箱和菜单采用晚绑定。 |
| 晚绑定 | 每秒重试一次 | `CoreApi`、`EconomyService`、`ItemService`、`ClaimBoxService`、`MenuApi` 未就绪时插件不崩，就绪后自动接入。 |
| 配置失败 | 启动期停用本插件 | `lotteries/*.yml` 任一项非法时按“不带着半份配置运行”处理。 |
| 重载失败 | 保留上一份生效配置 | `/crpg admin lottery reload` 遇到非法配置只报告失败，不替换正在使用的奖池。 |
| 恢复批次 | 启动和每 30 秒扫描 | 只在核心经济/物品/待领取箱已经就绪后开始；未完成 journal 不会被重新摇奖。 |

## 命令

命令均挂在核心 `/crpg` 下，没有独立 Bukkit 命令别名。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg lottery` | 玩家打开奖池列表界面 | `customrpg.lottery.use` |
| `/crpg lottery info <奖池id>` | 查看单抽价格、货币、一次抽数、每日上限、概率、今日已抽、保底进度和待核对条数 | `customrpg.lottery.use` |
| `/crpg lottery draw <奖池id> [抽数]` | 直接抽取；省略抽数时使用该池的 `draws-per-use`，显式抽数限制在 1–100 | `customrpg.lottery.use` |
| `/crpg admin lottery reload` | 重读 `lotteries/` 目录；成功替换奖池，失败保留旧配置 | `customrpg.lottery.admin` |

补充行为：

- 控制台不能打开抽奖界面；`lottery` 根命令会要求玩家身份。
- `draw` 的抽数不是合法整数时退回该池的 `draws-per-use`，不是退回 1。
- 单次操作最多 100 抽；即使配置或命令尝试超过该值也会被截断。
- 未知子命令会回落到打开奖池列表，而不是执行交易。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.lottery.use` | `true` | 打开抽奖界面、查看概率、抽取 | 给普通玩家组；没有该节点无法使用 `/crpg lottery`。 |
| `customrpg.lottery.admin` | `op` | 重读奖池配置 | 只给抽奖运维；对应 `/crpg admin lottery reload`。 |

两个节点没有 `children`。管理节点的权限不会自动授予普通抽奖权限，若希望管理员同时能抽奖，需要在权限组中同时授予或建立继承。

## 配置

奖池定义位于 `plugins/CustomRPG-Lottery/lotteries/`。随包样例是 `abyss_scar.yml`（点券、十连、可反复保底）和 `golden_wish.yml`（金币、单抽、只保底一次）。

### 顶层字段

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `id` | 无，必填 | 奖池唯一 id，也是命令参数与进度文件的池键 | 必须匹配 `[a-z0-9_-]{1,48}`。 |
| `display-name` | `id` | 奖池显示名 | 字符串，可含颜色代码。 |
| `currency` | `POINTS` | 本池唯一结算货币 | 仅 `GOLD` / `POINTS`；一个池不能混币。 |
| `cost` | 无，必填 | 单抽消耗 | 大于 0，最多两位小数；按 0.01 单位存储。 |
| `draws-per-use` | `1` | 一次操作默认抽数 | 1–100 的整数；界面上的十连通常写 10。 |
| `cooldown-seconds` | `0` | 两次抽取之间的冷却 | 非负整数秒；扣费前检查。 |
| `daily-limit` | `0` | 每人每日最多抽数 | 非负整数；0 表示不限；按实际抽数累计，北京时间跨日。 |
| `open` | `true` | 奖池是否开放 | 布尔值。 |
| `announce-tiers` | 空列表 | 命中哪些 `tier` 时进行全服公告 | 字符串列表；与奖池条目里的 `tier` 做匹配，空列表不公告。 |
| `pool` | 无，必填 | 奖池条目列表 | 非空，所有条目权重合计必须大于 0。 |
| `pity` | 不配置 | 保底规则 | 可选配置段，见下表。 |

### `pool[]`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `type` | 无，必填 | 产出类型 | `ITEM` / `CURRENCY` / `EMPTY`。 |
| `id` | 无，必填 | 物品模板 id 或货币 id | `ITEM` 用物品模板；`CURRENCY` 只用 `GOLD` / `POINTS`；`EMPTY` 仍需一个标识。 |
| `weight` | 无，必填 | 相对权重 | 非负整数；0 表示该条目不参与抽选；概率按 `weight / 总权重` 计算。 |
| `tier` | 空串 | 档位标签，用于公告和保底同档识别 | 字符串；可自定义 `COMMON`、`RARE`、`EPIC` 等。 |
| `amount` | 依类型 | `ITEM` 数量或 `CURRENCY` 金额 | `ITEM` 必须大于等于 1 的整数；`CURRENCY` 代码允许非负金额（0 也可通过解析，实际配置应写大于 0）；`EMPTY` 不使用金额。 |

概率计算是纯权重制：所有 `weight > 0` 的条目共同分摊 100%，`weight: 0` 的条目不进入抽取；`EMPTY` 也占权重，因此“空奖”会真实降低物品/货币的出现概率。

### `pity`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `enable` | `false` | 是否启用保底 | 布尔值。 |
| `after` | 无（启用后必填） | 累计多少抽触发保底 | 大于等于 1 的整数。 |
| `reset` | `true` | 触发后是否清零并允许反复保底 | `true`：每次触发后重置计数；`false`：只保底一次，触发后标记已用尽。 |
| `force` | 无（启用后必填） | 保底强制产出的条目 | 与 `pool[]` 同结构；`type` 不能是 `EMPTY`。 |

保底判定与自然抽取共用同一份池配置。自然抽到与 `force` 同类型且同 `id`，或相同非空 `tier` 时，也会把累计计数清零；在 `reset: false` 下还可能将该池标记为“保底已用完”。这意味着自然命中高档次结果不是“额外再送一次保底”，而是提前结束当前保底周期。

### 完整示例

```yaml
id: abyss_scar
display-name: "&5深渊裂痕"
currency: POINTS
cost: 100
draws-per-use: 10
cooldown-seconds: 3
daily-limit: 20
open: true
announce-tiers: [EPIC, LEGENDARY]
pool:
  - { type: EMPTY, id: none, weight: 5500, tier: COMMON }
  - { type: ITEM, id: abyss_core, weight: 2500, tier: COMMON, amount: 1 }
  - { type: ITEM, id: abyss_shard, weight: 1200, tier: UNCOMMON, amount: 2 }
  - { type: CURRENCY, id: GOLD, weight: 600, tier: UNCOMMON, amount: 800 }
  - { type: ITEM, id: abyss_blade, weight: 180, tier: EPIC, amount: 1 }
  - { type: ITEM, id: abyss_greaves, weight: 20, tier: LEGENDARY, amount: 1 }
pity:
  enable: true
  after: 30
  reset: true
  force: { type: ITEM, id: abyss_blade, tier: EPIC, amount: 1 }
```

上例概率为：空奖 55%、`abyss_core` 25%、`abyss_shard` 12%、800 金币 6%、`abyss_blade` 1.8%、`abyss_greaves` 0.2%。保底每累计 30 抽强制给一次 `abyss_blade`，并可反复触发。

## 数据与持久化

本模块不使用 MySQL 表；玩家进度、批次 journal 和人工核对都落文件：

| 路径 | 内容 | 写入/恢复方式 |
|---|---|---|
| `plugins/CustomRPG-Lottery/players/<uuid>.yml` | 每个奖池的保底计数、保底是否已用、今日窗口、今日抽数、上次抽取时间 | YAML，先写 `.tmp` 再原子替换；读失败按空进度处理并告警。 |
| `plugins/CustomRPG-Lottery/draw-journal/<batchId>.properties` | 未完成批次的固定结果、扣费状态、已发放索引、回滚状态 | 批次开始即写入；完成或取消后删除；启动与每 30 秒扫描恢复。 |
| `plugins/CustomRPG-Lottery/manual-review.log` | 发放失败且回滚未完成的待人工核对条目 | 持续追加、不会自动轮转；启动回读和内存展示只保留最近最多 500 行，只有其中的“未回滚”条目算待办。 |

玩家进度文件结构：

```yaml
pools:
  abyss_scar:
    pity-count: 12
    pity-consumed: false
    day-start: 1765000000000
    day-draws: 4
    last-draw-at: 1765000123000
```

- `pity-count`：当前保底周期累计抽数。
- `pity-consumed`：`reset: false` 的池触发保底后置为 true，表示该池保底已用完。
- `day-start` / `day-draws`：北京时间当日 0 点的窗口键和今日已抽数量；启动与跨日会主动清零，读取时也有懒清零兜底。
- `last-draw-at`：冷却判断使用的时间戳。

批次流程：

1. 在玩家锁内固定本批次的全部结果，写入 `PREPARED` journal。
2. 扣款成功后转为 `CHARGED`；扣款失败则取消批次。
3. 按固定结果逐项发放，每成功一项就把 `delivered` 写回 journal。
4. 全部发放完成后删除 journal；确定失败时进入 `ROLLING_BACK`，按相反顺序回滚已发产出并退款。
5. 启动/定时恢复使用同一 batch id 和同一组业务单号重放，不重摇、不重复发放；恢复失败时保留批次并阻止该玩家开新批次。

## 与其他插件/API 的交互

- `CustomRPG-Core`：`EconomyService` 处理扣款/退款，`ItemService` 发放物品，`ClaimBoxService` 承接背包满时的待领取，`MenuApi` 提供奖池与抽取界面。
- `OpsFeed`：插件向核心运维入口上报待人工核对条目，可通过 `/crpg admin check lottery` 查看。
- 公告：命中 `announce-tiers` 的结果由插件广播，不会改变实际发放结果。
- 物品模板：`ITEM` 条目的 `id` 必须能在核心物品模板中解析；模板缺失会导致发放失败和回滚/人工核对。
- 货币：`CURRENCY` 条目与奖池 `currency` 是两件事；前者是“抽到后发什么”，后者是“抽一次扣什么”。

## 运维与排错

- 重载：`/crpg admin lottery reload` 只重读奖池目录；非法配置保留旧池，不要靠删除全部文件强行重载。
- 常见日志：`[lottery]`、`扣费前写 journal 失败`、`抽奖结算异常`、`待人工核对`、`journal 恢复`、`历史待人工核对`。
- 玩家扣款后没收到奖励：先看 `manual-review.log` 和 `/crpg admin check lottery`，再按 journal 的批次 id 查 Core 账本；不要手工重摇。
- `draw-journal` 里有文件不是普通残留：它代表尚未完成的批次，删除会把可恢复交易变成人工对账。
- 保底进度异常：检查 `pity-count`、`pity-consumed` 和该池 `pity.reset`；自然命中同类型同 id/同非空 tier 会清零计数。
- 每日限额异常：确认 `daily-limit` 按抽数计，而不是按一次十连操作计；跨日按北京时间，不是服务器 JVM 默认时区。
- 冷却不生效：检查 `cooldown-seconds`，并确认玩家没有并发打开多个菜单；服务端按玩家串行批次。
- 菜单打不开但命令错误提示：先确认 `MenuApi` 是否已晚绑定；查看启动日志中的“服务状态”。
- 发放长期失败：检查对应物品模板是否存在、玩家背包/待领取箱服务是否可用；反复失败会进入人工核对。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
- [[经济与流通|经济与流通]]
- [[安全与运维|安全与运维]]
