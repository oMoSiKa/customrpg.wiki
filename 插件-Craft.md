# 制作（Craft）插件

> 插件名 `CustomRPG-Craft`，类型为装备生产玩法增补插件。它负责制作配方、材料升阶、宝石打孔/合成/拆除、分解、炼药/锻造火候站台、站台委托、升阶委托与配方熟练；武器修理本体属于 Core，不在本插件内另外实现。

## 职责

- 从 `recipes/*.yml` 读取固定品质、固定词条的制作配方，按材料和成功率出成品；失败按比例扣材料、不扣金币。
- 从 `ascend.yml` 读取逐阶材料规则，配合物品模板 `upgrade.tiers` 做一次只升一阶的升阶，保留词条、宝石、UID 与归属。
- 维护宝石打孔、拆除、5 合 1 合成和孔位数量；拆除宝石有碎宝石概率。
- 从 `salvage.yml` 按阶级 × 模板品质分解装备，产出同阶同品质碎片和主体材料。
- 从 `stations.yml` 维护炼药台/锻造台的投影实体、火候节奏、容差、稳定度、三控按钮和站台放置规则。
- 从 `station-recipes/*.yml` 执行分阶段火候配方；完美控火可给额外成品或额外装等。
- 维护升阶委托与站台委托：托管材料/装备、状态流转、超时、取消、交付和退款。
- 记录配方熟练，每个玩家/站台类型/配方成功完成 10 次后解锁一键完成。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时不启用；物品、经济、待领取箱、菜单、等级阶位和命令注册全部依赖 Core。 |
| 软依赖 | `CraftEngine` | 用于自定义工作台外观/材质对接；缺失时保留菜单入口并记录提示。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 通过 Core 的 `ItemService`、`EconomyService`、`ClaimBoxService`、`MenuApi` 与 `LevelService` 接入。 |
| 配置失败 | 整份拒绝并保留上一份 | `craft.yml`、`ascend.yml`、`salvage.yml`、`stations.yml`、`recipes/**`、`station-recipes/**` 任一处非法都可能让本次装载失败，不运行半份配置。 |
| 无 CraftEngine | 降级 | 原版工作台仍不能替代 RPG 工作台；自定义外观/材质缺失时只保留可用入口与日志。 |

## 命令

### 玩家入口

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg craft` | 打开制作主菜单。 | `customrpg.craft` |
| `/crpg craft menu` | 打开制作主菜单。 | `customrpg.craft` |
| `/crpg craft profession` | 打开炼药/锻造副职业站台入口。 | `customrpg.craft` |
| `/crpg craft ascend` | 打开升阶界面。 | `customrpg.craft` |
| `/crpg gem` | 打开宝石界面。 | `customrpg.craft` |
| `/crpg craft gem` | 打开宝石界面，等价于 `/crpg gem`。 | `customrpg.craft` |
| `/crpg craft punch` | 对主手/已选装备执行打孔流程。 | `customrpg.craft` |
| `/crpg craft synth` | 打开宝石 5 合 1 合成界面。 | `customrpg.craft` |
| `/crpg salvage` | 打开分解界面。 | `customrpg.craft` |
| `/crpg craft salvage` | 打开分解界面，等价于 `/crpg salvage`。 | `customrpg.craft` |
| `/crpg craft recipes` | 打开/列出已加载配方。 | `customrpg.craft` |
| `/crpg craft preview <配方>` | 只读预览材料、基础成功率、全局加成和产出。 | `customrpg.craft` |
| `/crpg craft claim` | 领取制作交付箱中的待领取成品。 | `customrpg.craft` |
| `/crpg ascend` | 打开升阶界面，等价于 `/crpg craft ascend`。 | `customrpg.craft` |
| `/crpg forge` | 打开附近锻造台；附近没有站台时只有 `customrpg.craft.station.remote` 可远程打开。 | `customrpg.craft` |
| `/crpg alchemy` | 打开附近炼药台；附近没有站台时只有 `customrpg.craft.station.remote` 可远程打开。 | `customrpg.craft` |
| `/crpg craft forge` | 打开附近锻造台。 | `customrpg.craft` |
| `/crpg craft alchemy` | 打开附近炼药台。 | `customrpg.craft` |

`customrpg.craft` 由 Core `plugin.yml` 定义，Craft 不重复注册。

### 火候站台管理

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg station` | 站台管理入口；子命令各自再检查权限。 | `customrpg.craft.station` |
| `/crpg station place <alchemy\|forge>` | 看向 6 格内的方块，在命中面的相邻空气格放置对应投影站台；目标格必须为空气。 | `customrpg.craft.station.place` |
| `/crpg station remove [id\|here]` | 移除指定站台；`here` 表示当前看向/命中的站台。 | `customrpg.craft.station.remove` |
| `/crpg station list` | 列出已登记站台。 | `customrpg.craft.station.list` |
| `/crpg station info [id\|here]` | 查看站台详情。 | `customrpg.craft.station.info` |
| `/crpg station rebuild` | 重建已加载区块的站台投影实体。 | `customrpg.craft.station.rebuild` |

移除他人站台还需要 `customrpg.craft.station.admin`。站台删除时若存在进行中的站台委托，会被拒绝而不是静默丢单。

### 升阶委托与站台委托

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg commission` | 打开可接委托列表。 | `customrpg.craft.commission` + `customrpg.craft.commission.list` |
| `/crpg commission list` | 打开可接委托列表。 | `customrpg.craft.commission.list` |
| `/crpg commission mine` | 打开我提交/我接下的委托。 | `customrpg.craft.commission.mine` |
| `/crpg commission create <手续费>` | 提交一张升阶委托；不带参数时打开提交界面。 | `customrpg.craft.commission.create` |
| `/crpg commission submit <手续费>` | `create` 的别名。 | `customrpg.craft.commission.create` |
| `/crpg commission accept <单号>` | 接单。 | `customrpg.craft.commission.accept` |
| `/crpg commission deliver <单号>` | 受托人提交完成。 | `customrpg.craft.commission.deliver` |
| `/crpg commission complete <单号>` | `deliver` 的别名。 | `customrpg.craft.commission.deliver` |
| `/crpg commission cancel <单号>` | 取消委托并按规则退款。 | `customrpg.craft.commission.cancel` |
| `/crpg commission info <单号>` | 查看委托详情；有菜单时打开详情页。 | `customrpg.craft.commission.info` |
| `/crpg craft commission ...` | 与 `/crpg commission` 共用玩家侧动作分发；具体动作仍检查对应子节点。 | `customrpg.craft` + 具体动作节点 |
| `/crpg commission admin list [OPEN\|ACCEPTED\|COMPLETED\|CANCELLED\|EXPIRED\|all]` | 管理员列出委托，默认最多显示 20 行。 | `customrpg.craft.commission` + `customrpg.admin` |
| `/crpg commission admin info <单号>` | 管理员查看单张委托。 | `customrpg.craft.commission` + `customrpg.admin` |
| `/crpg commission admin cancel <单号> [原因]` | 管理员强制取消并退款。 | `customrpg.craft.commission` + `customrpg.admin` |

`/crpg commission` 的根路径先要求 `customrpg.craft.commission`，再按动作节点检查；因此管理员执行 `admin` 子命令时，除了 `customrpg.admin`，还需要能通过委托根节点。`create/submit` 的手续费必须是 0 或正整数，最终受 `commission.fee-min`/`fee-max` 限制。

站台委托没有额外的独立聊天命令：放置者本人右键/执行 `/crpg forge|alchemy` 进入直接炼制，其他玩家与站台交互时进入站台委托界面。配方熟练也没有命令入口，按成功交付自动累计。

## 权限节点

Craft 的 `plugin.yml` 权限如下。`customrpg.craft` 来自 Core，本页不重复列入 Craft 自有节点。

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.craft.commission` | `true` | 升阶委托总入口。 | children 全部为 `true`；覆盖列表、详情、下单、接单、交付、取消。 |
| `customrpg.craft.commission.list` | `true` | 查看可接委托列表。 | `/crpg commission list`。 |
| `customrpg.craft.commission.mine` | `true` | 查看我提交/接下的委托。 | `/crpg commission mine`。 |
| `customrpg.craft.commission.create` | `true` | 提交一张升阶委托（提交即托管）。 | `create` / `submit`。 |
| `customrpg.craft.commission.accept` | `true` | 接单。 | `accept`。 |
| `customrpg.craft.commission.deliver` | `true` | 提交完成；只有受托人可用。 | `deliver` / `complete`。 |
| `customrpg.craft.commission.cancel` | `true` | 取消委托并整单退回。 | `cancel`。 |
| `customrpg.craft.commission.info` | `true` | 查看单张委托详情。 | `info`。 |
| `customrpg.craft.station` | `op` | 管理投影火候站台。 | children 为 place/remove/list/info/rebuild。 |
| `customrpg.craft.station.place` | `op` | 放置投影站台。 | 默认仅 OP；受 placement 规则限制。 |
| `customrpg.craft.station.remove` | `op` | 移除投影站台。 | 移除他人站台另需 admin。 |
| `customrpg.craft.station.list` | `op` | 列出投影站台。 | 管理/排错入口。 |
| `customrpg.craft.station.info` | `op` | 查看站台详情。 | 管理/排错入口。 |
| `customrpg.craft.station.rebuild` | `op` | 重建已加载区块的站台投影实体。 | 区块重新加载或投影异常时使用。 |
| `customrpg.craft.station.admin` | `op` | 管理他人放置的站台。 | 如移除他人站台。 |
| `customrpg.craft.station.unlimited` | `false` | 绕过单人站台数量上限。 | 默认包括 OP 都受限，必须显式授权。 |
| `customrpg.craft.station.remote` | `op` | 附近没有站台时远程打开 `/crpg forge\|/crpg alchemy`。 | 默认 OP；普通玩家需要附近站台。 |

站台放置权限和数量上限是两层：拥有 `customrpg.craft.station.place` 不代表能无限放置；没有 `customrpg.craft.station.unlimited` 时仍受 `placement.max-per-type-per-player` 与 `max-per-player` 约束。

## 配置

配置目录是 `plugins/CustomRPG-Craft/`。

### `craft.yml`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---:|---|---|
| `recipe.failure-material-ratio` | `0.5` | 制作失败时扣除的材料比例。 | `0–1`；默认扣一半。 |
| `recipe.cooldown-millis` | `1000` | 同一玩家两次制作的最小间隔。 | `0–600000` 毫秒。 |
| `recipe.success-bonus` | `0.0` | 全局成功率加成。 | `0–1`；叠加在配方基础成功率上，最终封顶 100%。 |
| `gem.remove-break-chance` | `0.2` | 拆除宝石时宝石碎裂概率。 | `0–1`。 |
| `gem.punch-cost-gold-base` | `1500` | 第 1 个附加孔的基准金币费用。 | 整数/金额。 |
| `gem.punch-cost-gold-step` | `1000` | 每多打 1 个孔的递增金币。 | 整数/金额。 |
| `gem.punch-cost-item` | `""` | 可选打孔消耗道具模板 ID。 | 空串表示纯金币打孔。 |
| `gem.synthesis-cost-gold` | `0` | 宝石 5 合 1 合成费用。 | 金额；默认免费且成功。 |
| `salvage.return-ratio` | `0.3` | 旧版分解返还比例。 | **兼容保留，当前业务不读取**；实际规则看 `salvage.yml`。 |
| `commission.fee-min` | `0` | 委托最低手续费。 | `0` 允许免费委托。 |
| `commission.fee-max` | `2147483647` | 单笔手续费上限。 | 整数上限。 |
| `commission.max-open-per-submitter` | `5` | 每个提交者同时挂单上限。 | `1–100`。 |
| `commission.max-open-per-broker` | `10` | 每个受托人同时接单上限。 | `1–100`。 |
| `commission.expiry-hours` | `72` | 委托超时自动退款小时数。 | `1–720`。 |
| `commission.cancel-penalty-ratio` | `0.5` | 已接单后取消时手续费赔给受托人的比例。 | `0–1`；余款退委托人。 |
| `menu.rows` | `6` | 制作主菜单行数。 | `1–6`。 |
| `craftengine.workbench-block` | `CRAFTING_TABLE` | 绑定 RPG 工作台的 Bukkit Material。 | 合法 Material；CraftEngine 缺失时只保留入口/日志。 |
| `claim.deliver-on-join` | `true` | 玩家进服时自动投递待领取箱中放得下的物品。 | 布尔值。 |

### `ascend.yml`

结构：

```yaml
rules:
  2_to_3:
    from-tier: 2
    to-tier: 3
    success-rate: 1.0
    cost-gold: 5000
    materials:
      - { item: abyss_core, amount: 4 }
      - { item: refined_steel, amount: 12 }
```

| 键 | 作用/校验 |
|---|---|
| `rules.<id>.from-tier` | 源装备阶位。 |
| `rules.<id>.to-tier` | 目标阶位；必须等于 `from-tier + 1`，一次只升一阶。 |
| `rules.<id>.success-rate` | 预留成功率；当前只能为 `1.0`。 |
| `rules.<id>.cost-gold` | 升阶金币费用。 |
| `rules.<id>.materials` | `item` 模板 ID + `amount` 数量的列表；材料不足则拒绝。 |

随包规则：

| 规则 | 费用 | 材料 |
|---|---:|---|
| `2_to_3` | 5000 | `abyss_core×4`、`refined_steel×12` |
| `3_to_4` | 12000 | `abyss_core×8`、`refined_steel×20` |
| `4_to_5` | 30000 | `abyss_core×16`、`refined_steel×32` |

同一个 `from-tier` 不得出现重复规则。物品模板的 `upgrade.tiers` 决定该装备能升到哪些阶，本文件只提供每阶的费用与材料；两者都满足才允许升阶。升阶只改阶级/装等，保留随机词条、宝石、UID 与归属。

### `salvage.yml`

| 键 | 默认值 | 作用/校验 |
|---|---:|---|
| `fragment.min` | `1` | 每次分解最少碎片数。 |
| `fragment.max` | `3` | 每次分解最多碎片数。 |
| `main-material.amount` | `1` | 返还主体材料数量。 |
| `fragment-id-pattern` | `"frag_{family}_t{tier}_{quality}"` | 碎片模板 ID 模板；必须保留 `{family}`、`{tier}`、`{quality}` 占位符。 |
| `main-material-id-pattern` | `"main_material_t{tier}"` | 主体材料模板 ID 模板；必须保留 `{tier}`。 |
| `fallback-family` | `universal` | 没有命中任何标签时的类别。 |
| `max-tier` | `5` | 可分解的最高阶级。 |
| `families.universal` | `[universal]` | 通用类标签。 |
| `families.sword` | `[sword, greatsword, dagger, blade]` | 剑类匹配标签。 |
| `families.axe` | `[axe, hammer, polearm, spear, scythe]` | 斧/钝器类匹配标签。 |
| `families.bow` | `[bow, crossbow]` | 弓类匹配标签。 |
| `families.staff` | `[staff, wand, scepter]` | 法杖类匹配标签。 |

`families` 的书写顺序就是匹配优先级；通用类放在最前，让同时带 `universal` 和 `sword` 的装备归入通用碎片。只允许分解 `WEAPON`、`ARMOR`、`ACCESSORY`、`SHIELD`，材料、宝石和消耗品一律拒绝。

### `stations.yml`

`stations.alchemy` 与 `stations.forge` 使用同一套结构：

| 键 | 炼药台默认 | 锻造台默认 | 作用 |
|---|---:|---:|---|
| `enabled` | `true` | `true` | 是否启用该站台。 |
| `display` | `"&d炼药台"` | `"&6锻造台"` | 显示名。 |
| `menu-icon` | `CAULDRON` | `ANVIL` | 菜单图标 Material。 |
| `display-block` | `CAULDRON` | `ANVIL` | 投影显示方块。 |
| `hitbox.width` / `height` | `1.0` / `1.0` | `1.0` / `1.0` | Interaction 命中箱尺寸。 |
| `blocks` | 炼药锅四种 | 三种铁砧 | 关联的原版方块类型；投影本身不替换真实方块。 |
| `heat.min` | `-2` | `-2` | 火候下限。 |
| `heat.max` | `10` | `10` | 火候上限。 |
| `heat.initial` | `2` | `2` | 初始火候。 |
| `heat.per-second` | `1` | `1` | 自然升温速率。 |
| `heat.interval-millis` | `2500` | `2000` | 升温判定间隔；炼药慢、锻造快。 |
| `heat.tolerance` | `1` | `1` | 阶段目标容差；默认 ±1。 |
| `heat.wrong-penalty` | `20` | `20` | 偏离确认扣除的稳定度百分比。 |
| `controls.stoke-cooldown-millis` | `1500` | `1500` | 煽风加柴冷却。 |
| `controls.vent-cooldown-millis` | `1500` | `1500` | 撤火洒水冷却。 |
| `controls.vent-pause-millis` | `2500` | `2500` | 撤火后暂停升温时间。 |
| `controls.stabilize-duration-millis` | `5000` | `5000` | 稳火锁定时间。 |
| `controls.stabilize-cooldown-millis` | `8000` | `8000` | 稳火冷却。 |
| `tags.equipment-bonus` | `heat-bonus` | `heat-bonus` | 装备词条标签，用于火候偏移。 |
| `tags.adjust` | `heat-adjust` | `heat-adjust` | 调火道具标签，零冷却调温。 |
| `action-bar` | `true` | `true` | 是否用 ActionBar 显示火候。 |
| `sounds` | `true` | `true` | 是否播放控火音效。 |

`placement` 段：

| 键 | 默认值 | 作用/校验 |
|---|---:|---|
| `enabled` | `true` | 站台放置总开关。 |
| `allowed-worlds` | `[world]` | 允许放置/使用的世界；空表示不限制。 |
| `allowed-regions` | `[]` | WorldGuard 区域白名单；空表示不限制。 |
| `require-region` | `false` | 是否必须位于 WorldGuard 区域内。 |
| `enforce-on-use` | `false` | 每次打开站台是否重新校验区域。 |
| `max-per-type-per-player` | `1` | 每人每种站台上限；0 表示不限。 |
| `max-per-player` | `2` | 每人站台总数上限；0 表示不限。 |
| `min-distance` | `2.0` | 站台之间最小距离（格）。 |

区域白名单非空且 WorldGuard/RegionService 不可用时，站台检查会拒绝而不是当作“不限”。站台是 `BlockDisplay + Interaction` 纯投影，不替换真实方块；放置者本人直接炼制，其他玩家与站台交互进入站台委托。

### `recipes/*.yml`

顶层为 `recipes:`，键为配方 ID：

| 键 | 作用/校验 |
|---|---|
| `output` | 产物模板 ID，必须已加载。 |
| `amount` | 产出数量。 |
| `quality` | 固定品质；不能靠制作重摇。 |
| `affixes` | 固定词条列表；与模板/实例规则一致。 |
| `cost-gold` | 制作金币费用。 |
| `success-rate` | 基础成功率；叠加 `craft.success-bonus`，封顶 100%。 |
| `materials` | `item` + `amount` 列表；同一配方内材料不得重复。 |

同一产物只能有一条配方；同一文件的任一条配方非法会让整份失败。随包 `recipes/abyss_greatsword.yml` 有 2 条样例，`recipes/universal_gear.yml` 有 25 条通用装备配方。失败时按 `recipe.failure-material-ratio` 扣材料、不扣金币。

### `station-recipes/*.yml`

顶层为 `recipes:`，每条是分阶段火候配方：

| 键 | 作用/校验 |
|---|---|
| `station` | `alchemy` 或 `forge`。 |
| `output` | 产物模板 ID。 |
| `amount` | 产出数量；`1–64`。 |
| `quality` | 产物品质。 |
| `display-name` | 配方显示名。 |
| `menu-icon` | 菜单图标 Material。 |
| `perfect-bonus-amount` | 完美评级额外产出数量；炼药/材料类常用。 |
| `perfect-bonus-level` | 完美评级额外装等；装备类常用，`0–20`。 |
| `steps` | 阶段列表，最多 12 阶。 |
| `steps[].label` | 阶段名称。 |
| `steps[].target-heat` | 目标火候。 |
| `steps[].within-seconds` | 阶段限时；`1–600`。 |
| `steps[].materials` | 阶段材料，最多 9 种；每种数量 `1–64`。 |

随包 `station-recipes/samples.yml` 有 4 条样例：`forge_universal_sword_t1`、`alchemy_rejuvenation_pill`、`alchemy_sanity_potion`、`forge_refined_steel`。完美评级要求全程零失误、各阶段在目标容差内且稳定度不低于 90%；普通合格产出不触发 `perfect-bonus-*`。

### 配方熟练

配方熟练**没有独立 YAML**，由插件运行时维护：

- 键空间是“玩家 UUID × 站台类型 × 配方 ID”。
- 每次成功完成站台配方累计 1 次；累计 10 次解锁该配方的一键完成。
- 一键完成仍扣除该配方全部阶段材料，产出合格成品，但**不触发完美奖励**。
- 失败、超时、取消、投递失败不计数；委托中的熟练归实际制作者。
- 文件为 `recipe-mastery.tsv`，版本行 `schema-version\t1`。

### 修理站台（实现在 Core，不在 Craft）

“修理站台”不是 `forge` 火候锻造台。实际入口是 Core 的 `/crpg repair`、修理 NPC 和修理方块，配置在 Core `repair.yml`。

| 项目 | 实际内容 |
|---|---|
| 命令 | `/crpg repair`，权限 `customrpg.repair`。 |
| NPC | `repair.yml.npc.ids` 默认 `[repair_smith]`；默认必须潜行。 |
| 方块 | `repair.yml.workbench.block` 默认 `SMITHING_TABLE`；默认必须潜行。 |
| 副职 | `customrpg.repair.profession`，默认 `false`；折扣 `profession.fee-multiplier: 0.8`。 |
| 费用 | `cost.per-missing-point: 5.0`、`minimum: 1.0`、`maximum: 500.0`、`tier-multiplier: 0.15`。 |
| 范围 | 只修理背包 0–40 格中的 RPG 武器；只整件修满；费用由实际操作者支付。 |

`repair.yml` 全量键：

| 键 | 默认值 | 作用 |
|---|---:|---|
| `enabled` | `true` | 修理功能总开关。 |
| `currency` | `GOLD` | 修理货币，`GOLD` 或 `POINTS`。 |
| `cost.per-missing-point` | `5.0` | 每缺失 1 点耐久的基准价，必须大于 0。 |
| `cost.minimum` | `1.0` | 普通修理最低价。 |
| `cost.maximum` | `500.0` | 普通修理最高价。 |
| `cost.tier-multiplier` | `0.15` | 每提升 1 个装备阶增加的系数。 |
| `npc.ids` | `[repair_smith]` | 允许打开修理菜单的 NPC ID。 |
| `npc.require-sneak` | `true` | 与修理 NPC 交互是否必须潜行。 |
| `workbench.block` | `SMITHING_TABLE` | 右键打开修理菜单的方块 Material。 |
| `workbench.require-sneak` | `true` | 与修理方块交互是否必须潜行。 |
| `profession.permission` | `customrpg.repair.profession` | 修理副职权限节点。 |
| `profession.fee-multiplier` | `0.8` | 副职折扣。 |
| `profession.require-sneak` | `true` | 副职替别人修理时是否必须潜行。 |
| `profession.allow-other-players` | `true` | 是否允许副职替其他玩家打开修理菜单。 |

`/crpg forge` 打开的是锻造火候站台；不要把“修理站台”配置写进 `stations.yml`，也不要用 Craft 权限替代 `customrpg.repair`。

## 数据与持久化

| 数据 | 存储位置/方式 |
|---|---|
| 升阶委托日志 | `plugins/CustomRPG-Craft/commissions.log`，v2 为 18 列、`\|` 分隔；兼容读取 v1 的 17 列格式。 |
| 待处理委托记录 | `commissions.pending.log`，保存 DP41 待处理记录。 |
| 手续费日志 | `commissions.fee.log`；超过约 8 MB 轮转为 `commissions.fee-<timestamp>.log`，保留最近 3 份。 |
| 已放置站台 | `placed-stations.yml`，`schema-version: 1`；整表重写，损坏时隔离，不阻塞其他数据。 |
| 站台委托 | `station-commissions.yml`，含托管材料/退款 blob。 |
| 配方熟练 | `recipe-mastery.tsv`，版本行 `schema-version\t1`。 |
| 物品宝石 | 物品 PDC 键 `item_gems`，格式 `槽位/宝石ID;槽位/宝石ID`，孔序号从 0 开始；优先沿用物品已有的同名键（Core 当前实际写 `customrpg-core:item_gems`，旧物品可能为 `customrpg:item_gems`），都没有才回落到 `customrpg:item_gems`。 |
| 成品/退回 | 通过 Core `ClaimBoxService` 进入待领取箱，不直接丢弃在地面。 |
| 货币 | 通过 Core `EconomyService` 扣款/退款/收取手续费。 |
| 装备实例 | 通过 Core `ItemInstanceService` 升阶、改装等、保留 UID/词条/宝石。 |
| 数据库 | 插件没有独立玩法表；持久化与账本能力复用 Core。 |

所有物品投递都要考虑背包已满的情况：待领取箱/交付箱是正常兜底，不要把“没有进入背包”误判为物品消失。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| Core `ItemService` / `ItemInstanceService` | 读取模板、生成实例、升阶、修改装等、判断武器/装备、保留 UID/词条/宝石。 |
| Core `EconomyService` | 制作费用、打孔费用、合成费用、委托手续费、退款与赔偿。 |
| Core `ClaimBoxService` | 成品、退回材料、委托交付与失败兜底。 |
| Core `LevelService` | 装备/使用阶级门槛，影响制作预览与升阶/委托可用性。 |
| Core `MenuApi` | 制作、宝石、分解、站台、委托界面。 |
| Core `RegionService` | `stations.yml.placement` 的世界/区域校验。 |
| `CraftEngine` | 工作台外观/材质对接；缺失时回退入口提示。 |
| 其他增补 | 产出物品可能带 Sanity/战斗等使用效果，但 Craft 不直接计算理智或伤害。 |

## 运维与排错

- **重载**：`/crpg admin reload`；重载后先看 `craft.yml`、`ascend.yml`、`salvage.yml`、`stations.yml` 与配方目录的加载日志。
- **配方找不到**：确认产物模板已加载、配方文件在 `recipes/`、产物唯一且材料模板存在；用 `/crpg craft preview <配方>` 验证实际成功率。
- **站台不出现**：检查 `stations.yml.placement` 的允许世界/区域、距离、数量上限；用 `/crpg station rebuild` 重建投影，再确认区块已加载。
- **玩家无法远程打开**：附近没有站台时，普通玩家会被拒绝；只有 `customrpg.craft.station.remote`（默认 OP）可远程打开。
- **委托卡住**：检查单号状态、提交者/受托人是否在线、托管装备是否仍在、`/crpg admin check` 是否有待处理条目；管理员取消会走退款路径。
- **分解产物不对**：检查装备 `tags`、当前阶级/品质、`families` 顺序、`fragment-id-pattern` 与主体材料模板是否存在。
- **打孔/拆宝石异常**：检查 `max-gem-slots`、`item_gems` PDC、孔序号和 `gem.remove-break-chance`；不要用 Craft 的权限跳过 Core 的物品归属规则。
- **CraftEngine 缺失**：制作逻辑仍可用，只影响自定义工作台外观/材质；不要把软依赖缺失误判为配方加载失败。
- **日志关键字**：`CustomRPG-Craft`、`recipes/`、`station-recipes/`、`placed-stations.yml`、`station-commissions.yml`、`recipe-mastery.tsv`、`commissions.log`。

## 相关页面

- [[模块总览|模块总览]]
- [[装备与制作|装备与制作]]
- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[战斗与成长|战斗与成长]]
