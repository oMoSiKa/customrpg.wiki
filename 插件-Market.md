# 交易行（Market）插件

> 插件名 `CustomRPG-Market`，类型为玩家交易增补插件，一句话定位：把一口价、拍卖、收购单和供货集中到同一个交易行，并以物品托管、资金托管、核心交易税和文件日志保证钱货可对账。

## 职责

- 提供统一的交易行浏览入口，可按 RPG/原版来源、分类、关键词、装备槽位和双手武器过滤。
- 管理一口价挂单：冻结卖家物品，买家按标价购买，成交时由核心税务服务向卖家扣税。
- 管理拍卖挂单：收取金币上架服务费；出价即扣款托管，被超过自动退款；支持一口价提前成交、最低加价和临近结束自动延时。
- 管理玩家收购单：按“单价 × 申报量”预先冻结求购者的钱，玩家交付匹配物品后向供货人支付税后货款。
- 提供“我的挂单”“我的出价”、取消、点券挂单权限检查和到期扫描。
- 不自行保存余额或计算税率；钱只走 Core 的 `EconomyService`，税只走 `TaxService`，物品交付走背包或 Core 待领取箱。
- 提供管理员待收尾清单、单条重跑对账、成交作废、强制下架，以及 `/crpg admin check market` 运维条目。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | `plugin.yml` 声明 `depend: [CustomRPG-Core]`；Core 缺失时 Bukkit 不启用本插件。 |
| 软依赖 | 无 | 原 `LuckPerms` 软依赖已删除；权限最终由服务端/Bukkit 权限提供者判定，Market 不直接调用 LuckPerms API。 |
| 加载顺序 | Core 之后 | 增补插件通常早于 Core 的异步服务发布，命令绑定会每 2 秒重试，最多 60 次（约 2 分钟）。 |
| 经济服务缺失 | 需资金的动作失败 | 拍卖、出价、购买、收购单和供货返回“经济服务未就绪”，不会自行改余额。 |
| 物品/待领取箱缺失 | 不能上架或交付 | 一口价、拍卖、收购目标解析和最终物品交付依赖 `ItemService`；放不下或玩家离线时依赖 `ClaimBoxService`。 |
| 税服务缺失 | 成交 fail-closed | 一口价成交、拍卖结拍/一口价、收购单供货全部拒绝；绝不按 0 税继续。 |
| 菜单引擎缺失 | 浏览/表单不可用 | 返回“菜单引擎未就绪”；底层命令与已有挂单数据不会被清空。 |
| 配置非法 | 逐键回落，矛盾时整套回落 | 单键缺失/类型错误使用默认值；价格或天数区间自相矛盾时整份设置回落到内置默认值。 |

## 命令

核心根命令别名 `/rpg` 同样可用；所有 `/crpg market …` 子命令只能由玩家执行，`/crpg admin market …` 允许玩家和控制台执行。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg market` | 无参数打开交易行浏览页，等同 `browse` | `customrpg.market` |
| `/crpg market browse [类别]` | 浏览全部来源；`open` 为隐藏兼容别名 | `customrpg.market` |
| `/crpg market rpg [类别]` | 只浏览 RPG 物品 | `customrpg.market` |
| `/crpg market vanilla [类别]` | 只浏览原版物品 | `customrpg.market` |
| `/crpg market slot <主手\|副手\|头部\|胸部\|腿部\|脚部> [类别]` | 按装备生效槽位筛选 RPG 物品 | `customrpg.market` |
| `/crpg market twohanded [类别]` | 只浏览双手占用装备 | `customrpg.market` |
| `/crpg market search <关键词>` | 按显示名、分类或挂单编号搜索，多词按 AND 匹配 | `customrpg.market` |
| `/crpg market mine` | 查看自己的在售挂单并可取消 | `customrpg.market` |
| `/crpg market sell` | 无参数打开一口价表单；`list` 为隐藏兼容别名 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market sell <总价> <天数> [gold\|points]` | 手持主手物品一口价上架；带参数时必须同时给出总价和天数 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market auction` | 无参数打开拍卖表单 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market auction <起拍价> <天数> [一口价]` | 金币拍卖上架；省略一口价表示不设 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market order` | 无参数打开收购单表单；`wanted` 为隐藏兼容别名 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market order <单价> <数量> <天数> [gold\|points]` | 用主手样品发布收购单；带参数时必须同时给出单价、数量和天数 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market order vanilla <物品编号> <单价> <数量> <天数> [gold\|points]` | 无需手持样品，显式求购原版物品 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market order rpg <模板编号> <单价> <数量> <天数> [gold\|points]` | 无需手持样品，显式求购 RPG 模板 | `customrpg.market` + `customrpg.market.sell` |
| `/crpg market supply <编号>` | 打开指定收购单的供货表单 | `customrpg.market` |
| `/crpg market supply <编号> <数量>` | 从背包（主手优先）向收购单供货 | `customrpg.market` |
| `/crpg market bid <编号>` | 打开指定拍卖的出价表单 | `customrpg.market` |
| `/crpg market bid <编号> <金额>` | 对拍卖出价并立即托管金额 | `customrpg.market` |
| `/crpg market bids` | 查看自己仍在托管中的出价；`mybids` 为别名 | `customrpg.market` |
| `/crpg market cancel <编号>` | 取消自己的在售挂单 | `customrpg.market` |
| `/crpg market info` | 输出挂单统计、待收尾数、资金策略与税源诊断 | `customrpg.admin.market` |
| `/crpg admin market pending` | 列出成交但未收尾的挂单；`list` 为别名 | `customrpg.admin` |
| `/crpg admin market settle <挂单id>` | 对一条 `SOLD` 挂单重跑幂等收尾 | `customrpg.admin` |
| `/crpg admin market void <挂单id> [原因]` | 作废尚未给卖家入账的成交，退买家钱、退卖家货 | `customrpg.admin` |
| `/crpg admin market cancel <挂单id> [原因]` | 强制下架 `ACTIVE` 挂单 | `customrpg.admin` |

命令行上架默认托管主手整组物品；表单可选择只卖该组的一部分。价格可写 `12` 或 `12.34`，也接受千位逗号；内部统一换算成 0.01 单位整数。拍卖命令没有币种参数，当前拍卖挂单一律按金币计价，服务费也一律扣金币。

## 权限节点

| 节点 | 默认值 | 来源 | 说明 | 使用场景/备注 |
|---|---:|---|---|---|
| `customrpg.market` | `true` | Core `plugin.yml` | 交易行基础入口 | 浏览、搜索、我的挂单、取消、出价、我的出价、供货都先经过此命令权限。 |
| `customrpg.market.sell` | `true` | Market `plugin.yml` | 上架一口价、拍卖和收购单 | 只控制“发布”；不含点券币种的额外权限。 |
| `customrpg.market.currency.points` | `false` | Market `plugin.yml` | 使用点券挂单/点券交易 | 点券一口价、点券收购单、购买点券挂单、向点券收购单供货时检查；当前拍卖固定金币，不存在点券拍卖或点券出价。节点可被 `market.points-permission` 改名。 |
| `customrpg.admin.market` | `op` | Market `plugin.yml` | 管理员诊断 | **只控制 `/crpg market info`**，不控制 `/crpg admin market …`。该命令还要求执行者是玩家。 |
| `customrpg.admin` | `op` | Core `plugin.yml` | Core 管理员总节点 | **实际控制全部 `/crpg admin market pending\|settle\|void\|cancel`**，并允许控制台执行。 |

权限差异必须注意：`customrpg.admin.market` 不是 `customrpg.admin` 的默认 children；反过来，只给 `customrpg.admin` 也不能使用 `/crpg market info`。需要两类入口时，分别授予两个节点。

Core `plugin.yml` 另有 `customrpg.trade.points`（默认 `false`），它的 description 写到“交易行”，但 Market 源码的点券判定只读取 `market.points-permission`（默认 `customrpg.market.currency.points`）。只授予 `customrpg.trade.points` 不会解锁 Market 的点券挂单；反过来只授予 Market 节点也不会解锁转账与面对面交易的点券功能。两组权限必须分别配置。

点券权限是“使用点券交易”的通用门禁，不继承自 `customrpg.market`。失去该节点后，已激活的点券一口价/点券收购单会在卖家在线并被定时扫描时自动下架并退回；当前拍卖固定金币，不涉及点券挂单。

## 配置

配置文件：`plugins/CustomRPG-Market/market.yml`。文件里没有 `tax` 段；旧 `tax.percent`、`tax.enabled` 已废弃，即使手写也不会读取。

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---:|---|---|
| `market.max-listings-per-player` | `20` | 每名玩家在售挂单上限 | 正整数；业务硬上限仍为 20，配置只能调低，不能突破。 |
| `market.min-price` | `1` | 挂单最低单价（元） | 必须大于 0 且最多两位小数；换算成 0.01 单位后不得超过单笔上限。 |
| `market.max-price` | `2147483647` | 挂单最高单价（元） | 必须大于 0 且最多两位小数，并应大于等于 `min-price`；超过 `2147483647` 的金额无法表示。 |
| `market.min-days` | `1` | 普通挂单/收购单最短天数 | 正整数，默认设计区间 1..7；实际以配置的 min/max 共同校验。 |
| `market.max-days` | `7` | 普通挂单/收购单最长天数 | 正整数且不小于 `min-days`；生产环境应保持 1..7。 |
| `market.scan-interval-seconds` | `60` | 到期、点券权限和收尾扫描间隔 | 正整数秒；重载后会重新安排任务周期。 |
| `market.points-permission` | `customrpg.market.currency.points` | 点券挂单使用的权限节点 | 非空文本；留空/非文本回落默认节点。 |
| `auction.enable` | `true` | 是否允许创建新拍卖 | 布尔值；关闭后新上架失败，已有拍卖仍进入到期收尾。 |
| `auction.bidding-enabled` | `true` | 是否开放竞价 | 布尔值；关闭时竞价入口拒绝，但拍卖一口价仍按既有逻辑运行。 |
| `auction.min-days` | `1` | 拍卖最短天数 | 正整数；默认设计区间 1..7。 |
| `auction.max-days` | `7` | 拍卖最长天数 | 正整数且不小于 `auction.min-days`；生产环境应保持 1..7。 |
| `auction.fee-percent-per-day` | `0.005` | 拍卖每天服务费率（0.5%/天） | 非负小数；0 表示免服务费。 |
| `auction.min-increment-percent` | `0.05` | 最低加价按起拍价计算的比例（5%） | 非负小数；结果向上取整到 0.01。 |
| `auction.min-increment-absolute` | `1.0` | 最低加价的绝对下限（金币） | 必须大于 0 且最多两位小数；默认 1.00 金币。 |
| `auction.extend-window-seconds` | `300` | 触发延时的最后窗口（秒） | 非负整数；0 表示关闭延时触发。 |
| `auction.extend-seconds` | `300` | 每次触发后从原到期时间延长的秒数 | 非负整数；默认每次增加 5 分钟。 |

完整示例：

```yaml
market:
  max-listings-per-player: 20
  min-price: 1
  max-price: 2147483647
  min-days: 1
  max-days: 7
  scan-interval-seconds: 60
  points-permission: "customrpg.market.currency.points"

auction:
  enable: true
  bidding-enabled: true
  min-days: 1
  max-days: 7
  fee-percent-per-day: 0.005
  min-increment-percent: 0.05
  min-increment-absolute: 1.0
  extend-window-seconds: 300
  extend-seconds: 300
```

配置解析是逐键容错的：单键缺失、类型错误或非正数会使用该键默认值；但如果最终出现 `min-price > max-price`、`min-days > max-days` 等相互矛盾的区间，整套 `MarketSettings` 回落到内置默认值。价格上下限和加价绝对值都不能为 0。

## 交易类型与结算规则

### 一口价 `FIXED`

- 上架时从玩家背包指定槽位托管物品，可以只卖一部分；绑定、失效、带唯一 UID 且数量不为 1 的物品禁止上架。
- 一口价上架不收服务费；成交时买家支付整单标价，卖家承担 Core `TaxScene.MARKET` 交易税。
- 卖家收到的净额为 `成交额 - 税额`；余额满时货款进入 Core 待领取箱。
- 到期未售出时退物品；取消时退物品；交付失败会保留待处理标记，由对账补发。

### 拍卖 `AUCTION`

- 上架先扣金币服务费：`起拍价 × 每天费率 × 天数`，向上取整到 0.01 金币，不设最低服务费。成交、流拍、取消都不退服务费；只有上架托管本身失败才回滚服务费。
- 首口出价不得低于起拍价；之后最低出价为 `max(当前最高价 + 最低加价, 起拍价)`。最低加价取“起拍价 × 加价比例（向上取整）”与绝对下限中的较大值。
- 出价即扣款托管；被更高价超过后立即退旧金额；同一玩家加价采用“先扣新价、再退旧价”，峰值会短暂占用新旧两笔，但净托管只保留最新出价。
- 拍卖可设置一口价，必须高于起拍价；买家可提前买断。买断或结拍后，赢家不再二次扣款。
- 在最后 `extend-window-seconds` 内出价，会把到期时间从原到期时间向后延长 `extend-seconds`；可被多次触发。
- 有出价结拍时物品交给赢家，卖家获得扣税净额；无出价则流拍退物。物品放不下或赢家不在线时进入待领取箱。

### 点券挂单 `POINTS`

- 一口价和收购单支持金币/点券两种结算；拍卖命令没有币种参数，只能按金币计价，因此不存在点券拍卖或点券出价。
- 点券挂单的发布者与对手方都要持有当前 `market.points-permission`：发布点券一口价/收购单、购买点券一口价、向点券收购单供货时都会检查。
- 点券挂单的押金、货款与退款全部走 `EconomyService` 的 `POINTS` 余额；税额仍由 `TaxService` 的 `MARKET` 场景按挂单币种金额计算，Market 不另设点券税率。
- 卖家/求购者失去节点后，后台扫描会下架在售点券挂单；收购单按剩余量退押金，一口价退回托管物。当前拍卖固定金币，不会出现点券拍卖。

### 收购单与供货 `BUY_ORDER`

- 发布者用手持物作样品，或显式指定原版物品/RPG 模板；样品只用于生成目标预览和匹配，不会被扣走。
- 发布时按申报量冻结 `单价 × 申报量` 的全款（之后托管额随剩余量递减），单条申报量最多 2304 件；冻结额超过单笔金额上限时拒绝发布。
- 匹配按“材质 + RPG 模板 + 装备阶”，不是按完整物品二进制全等；绑定、失效、非本人所有物品不能供货。
- 供货方可从整个背包寻找匹配物，主手优先，可跨格合并，但单次供货量受一组最大堆叠量约束（带唯一 UID 的物品单次最多 1 件）；不能给自己供货，也不能超过剩余量。
- 供货人收到的是扣除 MARKET 交易税后的净额；求购者收到实际货物。收满后状态转为 `FILLED`。
- 取消或到期时只按“剩余量 × 单价”退押金；已经完成的供货不会再退。
- 付款失败时先退还原物并还原剩余量；成功路径通过 `supply-journal` 保证重启后不会重复付款或重复发货。

### 税务与托管边界

- 税率、取整、场景开关和副本小队免税全部来自 Core 的 `settle.yml`，经 `TaxService.quote(..., TaxScene.MARKET, ...)` 唯一入口报价。Market 只做“成交额 − 核心返回税额”的减法。
- Core 发行版 `settle.yml` 的交易行示例税率为 `0.10`（10%），场景开关为 `true`，取整口径默认 `CEILING`；实际生效值以当前服务器的 `settle.yml` 为准。
- 税费由卖方承担：一口价/拍卖由物品卖家承担，收购单供货由供货人承担。
- 税服务缺失、报价异常、税额不低于成交额时整笔拒绝，不扣新钱、不发货；绝不按 0 税放行。
- 一口价和拍卖托管物品；拍卖出价与收购单托管资金；上架服务费是独立金币支出，不与成交税混为一笔。

## 数据与持久化

运行期权威是 `plugins/CustomRPG-Market/` 下的文件，不是数据库。

| 路径 | 内容 | 写入/恢复方式 |
|---|---|---|
| `market-data.yml` | `schema-version: 2`、`snapshot-version`、`listings`、`bids` | 单线程写不可变快照，临时文件替换；含卖家、Base64 物品、币种、类型、价格、服务费、状态、到期、托管标记、成交买家/成交价/收尾进度、收购总量/剩余量、来源。 |
| `bid-funds.journal` | 拍卖出价资金流水 | 追加写且每条 `fsync`，记录 `CHARGE_INTENT`、`CHARGED`、退款意图/结果、`SETTLED` 等；启动时对账孤儿扣款。 |
| `supply-journal/<listingId>-<version>.properties` | 收购单每批供货事务 | 保存实际货物 Base64、双方 UUID、数量、净额与阶段；支持重启幂等续跑。 |
| `delivery-payloads/<sha256>.blob` | 首次投递时的物品快照 | 后续重试复用同一份内容，避免交付重试时物品内容漂移。 |

关键状态：

- 挂单状态：`ACTIVE`、`SOLD`、`EXPIRED`、`CANCELLED`、`FILLED`。
- 成交收尾：`NONE`、`PENDING_SELLER`、`SELLER_PAID`、`DONE`。
- 供货阶段：`PREPARED`、`TAKEN`、`PAID`、`DELIVERED`、`ROLLBACK`、`DONE`、`RETURNED`。

`schema-version` 缺失或不等于 `2` 时进入保守模式，不会复活并出售旧文件中的在售拍卖。文件写入失败会进入粘性失败状态，后续关键写入继续拒绝，直到重启或人工修复；这比带着未知磁盘状态继续退款/发货安全。`PREPARED` 供货记录位于“日志已写、背包是否已扣”的不可判定边界，当前只允许人工核对，不自动恢复。

代码注释把文件字段映射到 `crpg_market_listings` / `crpg_market_bids`，但源码中没有找到 Market 自己的实际迁移类或数据库读写实现。因此当前不能把这两张表视为运行期权威，也不能通过直接改表修复交易行。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| Core 经济 | 通过 `EconomyService.balance/withdraw/deposit` 完成服务费、货款、押金、退款；Market 不直接改余额。 |
| Core 物品 | 通过 `ItemService` 校验物品、生成/解析 blob、判断绑定与模板；界面物品不直接触碰数据库。 |
| Core 待领取箱 | 背包放不下、玩家离线或余额溢出时，通过 `ClaimBoxService` 投递；重试使用稳定业务单号。 |
| Core 税服务 | 所有成交走 `TaxService` 的 `MARKET` 场景；实际税率看 `settle.yml`，Market 无第二份税率。 |
| Core 菜单/命令 | 浏览页和表单使用 Core 菜单 API；命令注册到 `/crpg` 与 `/crpg admin` 命令树。 |
| Core 运维入口 | 通过 `OpsFeed` 注册 `source=market`，供 `/crpg admin check` 汇总和重试。 |
| Vault | Market 不直接依赖 Vault；若 Economy 的 Vault 桥启用，第三方经济插件看到的金币仍来自 Core 账本。 |
| LuckPerms | 无软依赖、无直接 API 调用；通过 Bukkit `hasPermission`/权限提供者解析节点。 |

## 运维与排错

- 重载入口是 `/crpg admin reload`，不是 `market.yml` 注释中旧写的 `/crpg reload`。重载会更新设置并重新安排扫描周期；不会重建已存在的挂单，也不会自动清空托管。
- `/crpg market info` 输出：挂单总数与状态统计、在售收购单数、待收尾成交数、出价流水数、核心服务状态、资金策略、竞价开关、资金日志和税源。
- `/crpg admin market pending` 查看 `sold-<id>` 待办；`settle <id>` 是幂等重跑；`void` 仅在卖家尚未入账、物品尚未交付、资金日志没有 `SETTLED` 时允许。
- `/crpg admin market cancel` 只处理 `ACTIVE`；拍卖会先退当前最高出价，再退物品。命令允许控制台执行。
- `/crpg admin check market` 的条目：`sold-<id>` 可重试收尾；`escrow-<id>` 可重试退物；`refund-<listingId>-<bidSeq>` 表示补退已失败，禁止自动重试，必须人工核账。
- 常见日志关键字：`[market]`、`SOLD 对账`、`拍卖 #... 出价`、`卖家已入账`、`物品未能交付`、`市场存储写入失败`、`资金日志`、`待处理`、`交易税服务未就绪`。
- 玩家无法上架：检查 `customrpg.market`、`customrpg.market.sell`、物品是否绑定/失效/重复挂售、背包件数、在售上限和点券权限。
- 拍卖无人能出价：确认 `auction.bidding-enabled: true`、经济服务可用、余额足够、价格达到最低加价，且不是自己给自己出价。
- 收购单无法供货：核对样品材质/模板/阶、剩余数量、绑定状态、供货权限及税服务；单次数量不要超过一组最大堆叠量。
- 税额异常：只查 Core 的 `settle.yml` 与 `TaxService`，不要修改 `market.yml` 中已废弃的 tax 键。
- `market-data.yml` 写入失败或 schema 不符时，先停服备份整个 `plugins/CustomRPG-Market/`，不要边运行边手工拼 YAML；修复后再启动对账。
- `bid-funds.journal` 有坏行时，启动对账会放弃自动退款以防水钱，必须保留原文件并人工核账。
- `supply-journal` 中出现 `PREPARED` 时不要重复执行供货；先核对玩家背包与记录中的货物 blob，再做人工恢复。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[经济与流通|经济与流通]]
- [[模块总览|模块总览]]
