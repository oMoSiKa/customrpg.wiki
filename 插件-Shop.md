# 商店（Shop）插件

> 插件名 `CustomRPG-Shop`，类型为玩法增补插件，一句话定位：用同一套 YAML 引擎承载系统商店、点券商城和带钱包/收购/理智门槛的 NPC 商店。

## 职责

- 从 `plugins/CustomRPG-Shop/shops/*.yml` 读取一个文件一个商店的定义，按 `SYSTEM`、`MALL`、`NPC` 三种类型解析。
- 提供商店大厅、分档购买、批量购买、NPC 收购、钱包与收购额度查看；界面与命令走同一套交易服务。
- 管理商品库存、限购、补货、NPC 钱包余额、收购额度与浮动收购价。
- 对配置了理智门槛的商店执行每笔交易检查（通常用于 NPC 商店）；对 NPC 实体做绑定识别、无敌保护和界面距离检查。
- 把扣款、发货、库存/限购占用串成可回滚或可冻结的交易流程，异常时保留待人工对账证据。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不会启用本插件；核心命令、经济、物品、菜单和结算能力不可用。 |
| 软依赖 | `CustomRPG-Sanity` | 只有配置了 `sanity-requirement` 时才需要理智读数；未安装或读数源未注册时按 `deny-when-unknown` 决定放行或拒绝。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 商店命令注册、菜单、经济和物品服务都由核心提供。 |
| 配置失败 | 启动期整份禁用/拒绝加载 | `shops/*.yml` 任一处非法会让该次商店装载失败，插件不带着半份配置运行。 |
| 重载失败 | 保留上一份生效配置 | `/crpg admin shop reload` 遇到非法 YAML 时不应把运行中的商店清空。 |
| 无 Sanity | 视门槛配置降级 | 没有 `sanity-requirement` 时完全不受影响；配置了门槛但读不到理智时，`deny-when-unknown: false` 放行，`true` 拒绝。 |

> 本插件不声明 MythicMobs 硬/软依赖。NPC 绑定不调用 MythicMobs API，而是读取实体 PDC 或实体名，见下文 `bound-npc-id`。

## 命令

所有玩家命令都挂在核心主命令 `/crpg` 下；Shop 本身没有独立的 Bukkit 命令别名。命令参数中的 `<商店id>`、`<物品模板>`、`<收购标签>` 都与 YAML 中的 id/模板/标签严格对应。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg shop` | 玩家打开商店大厅；控制台执行时改为列出商店 | `customrpg.shop.use` |
| `/crpg shop menu` | 打开商店大厅；`menu` 与 `hub` 是同一入口的别名 | `customrpg.shop.use` |
| `/crpg shop hub` | 打开商店大厅，等价于 `menu` | `customrpg.shop.use` |
| `/crpg shop list` | 列出已配置商店、类型、显示名和是否开放 | `customrpg.shop.use` |
| `/crpg shop open <商店id>` | 以玩家身份打开指定商店界面 | `customrpg.shop.use` |
| `/crpg shop buy <商店id> <物品模板> [件数]` | 直接购买；不写件数为 1，非法件数按 1，单笔最多 576 件 | `customrpg.shop.use` |
| `/crpg shop sell <商店id> <收购标签> [件数]` | 向 NPC 商店出售符合标签的物品；标签和额度来自 `buyback-demands` | `customrpg.shop.use` |
| `/crpg shop wallet <商店id>` | 查看 NPC 钱包余额、上限，以及每个收购标签的当前报价和剩余额度；仅玩家查询 | `customrpg.shop.use` |
| `/crpg admin shop reload` | 重读整个 `shops/` 目录 | `customrpg.shop.admin` |
| `/crpg admin shop stock <商店id> <物品模板> <数量>` | 手工调整库存；正数增加、负数扣减，最终被限制在 0 到商品 `stock` 上限 | `customrpg.shop.admin` |

界面内数量约定：左键 1 件、Shift + 左键 8 件、右键 16 件、Shift + 右键 64 件；NPC 收购的 Shift + 右键是“尽量全部”，仍受背包、收购额度与单笔 576 上限约束。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.shop.use` | `true` | 打开商店界面、买卖商品 | 给普通玩家组即可；没有该节点时 `/crpg shop` 及所有子命令都不可用。 |
| `customrpg.shop.admin` | `op` | 重读商店配置、手工补货 | 只给商店运维；对应 `/crpg admin shop …`。 |

`plugin.yml` 没有为两个节点声明 `children`，父节点关系不需要额外补齐。权限插件中的组继承由服主自行配置。

## 配置

Shop 的商店定义全部位于 `plugins/CustomRPG-Shop/shops/`。一个 `.yml` 文件一个商店；运行时生成的 `*.state.yml` 不是商店定义，重载时会被排除。随包样例为 `system_general.yml`、`mall_points.yml`、`npc_blackmarket.yml`。

### 顶层字段

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `id` | 无，必填 | 商店唯一 id，也是状态文件名和命令参数 | 必须匹配 `[a-z0-9_-]{1,48}`。 |
| `type` | 无，必填 | 商店类型 | 仅 `SYSTEM` / `MALL` / `NPC`，大小写不敏感。 |
| `display-name` | `id` | 界面与列表显示名 | 字符串，可含颜色代码。 |
| `open` | `true` | 商店是否开放 | 布尔值；关闭后列表会标注“暂未开放”。 |
| `bound-npc-id` | 空串 | NPC 商店绑定的实体标识 | NPC 类型必须配置；见“NPC 绑定识别”。 |
| `share-mode` | `GLOBAL` | NPC 钱包/收购额度的归属方式 | `GLOBAL` 为全服共享，`PER_PLAYER` 为每人独立。 |
| `close-distance` | `8` | NPC 界面自动关闭距离（格） | 整数；代码未额外 clamp，建议使用大于 0 的合理值。 |
| `sanity-requirement` | 不配置 | 理智交易门槛 | 可选配置段，见下表；代码对三种商店类型都会执行，实际部署通常只给 NPC 商店配置。 |
| `wallet` | 不配置 | NPC 自有钱包规则 | 仅 NPC 商店允许；NPC 类型必填。 |
| `discount` | 不配置 | 点券商城限时折扣 | 仅 `MALL` 支持；其他类型配置会整份失败。 |
| `buyback-demands` | 空列表 | NPC 收购标签、基础价、额度与恢复速度 | 仅 NPC 商店使用。 |
| `items` | 空列表 | 商品列表 | 每个元素一条，具体字段见下表。 |

商店类型约束：

| 类型 | 结算 | 钱包/收购 | 库存 | 折扣 | 典型用途 |
|---|---|---|---|---|---|
| `SYSTEM` | 只收金币 | 不允许钱包和收购；只卖不收 | 无钱包；库存按商品的 `stock` 处理，样例用 `-1` 表示无限，代码不按类型强制改写非 `-1` 值 | 不支持 | 杂货铺、基础补给 |
| `MALL` | 只收点券 | 无钱包、无收购 | 可配有限库存/补货/每日限购 | 支持 `discount` | 点券商城、限时活动 |
| `NPC` | 金币、点券或以物换物 | 必须有 `wallet`；可配收购与理智门槛 | 可配有限库存/补货/每日限购 | 不支持 | 黑市、商人、动态收购点 |

说明：上表的“无钱包/无收购”是实际运行路径。配置校验只强制 `SYSTEM` 不得配置钱包和收购、`NPC` 必须配置 `wallet`；`MALL` 即使写了 `wallet` 或 `buyback-demands`，购买/出售路径也不会使用它们，建议不要配置。

> **正式服踩坑记录**：`npc_blackmarket.yml` 曾把 `type` 写成 `SYSTEM`，同时又保留 `wallet` 与 `buyback-demands`，导致配置校验失败并触发 `disablePlugin(this)`。此时 `/version CustomRPG-Shop` 仍能显示元数据，但 Shop 命令与功能不可用。NPC 黑市必须使用 `type: NPC`；修正后 `/crpg admin shop reload` 应返回 3 个商店。

### `sanity-requirement`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `min` | 不设置 | 理智下限，低于该值拒绝交易 | 数字；与 `max` 同时存在时 `min <= max`。 |
| `max` | 不设置 | 理智上限，高于该值拒绝交易 | 数字；适合“低理智黑市”。 |
| `deny-when-unknown` | `true`（代码默认） | 读不到理智或读数非有限值时是否拒绝 | 布尔值；随包 NPC 样例显式写 `false`，即“读不到就放行”。 |

每笔交易都会重新检查门槛，不是打开界面时只检查一次；理智限制不能只靠界面按钮规避。

### `wallet`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `currency` | `GOLD` | NPC 钱包币种 | 仅 `GOLD` / `POINTS`；只有与钱包同币种的商品付款才进入钱包。 |
| `initial` | `0` | 首次读取该归属时的初始余额 | 非负、最多两位小数；不能高于 `max`。 |
| `max` | `0` | 钱包余额上限 | 必须大于 0；达到上限后多收的金额直接回收，不退还玩家。 |
| `recover-per-hour` | `0` | 每小时懒加载恢复金额 | 非负、最多两位小数；按上次结算时间差恢复。 |

钱包归属由 `share-mode` 决定：`GLOBAL` 使用固定的 `global` 归属，`PER_PLAYER` 使用玩家 UUID。收购时从同一个钱包扣款，钱包余额不足就无法收购。

### `discount`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `percent` | `0` | 折扣百分比，20 表示打 8 折 | 整数 0–99；100 不允许，写 0 等价于不配折扣。 |
| `from` | `0` | 折扣开始时间；0 表示立即生效 | epoch 毫秒、带偏移 ISO 时间，或不带偏移的本地时间（按北京时间解释）。 |
| `to` | `0` | 折扣结束时间；0 表示永不过期 | 同上；开始和结束都非 0 时必须 `to > from`。 |

### `buyback-demands[]`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `tag` | 无，必填 | 收购标签，和物品模板 tags 匹配 | 非空字符串；命令 `sell` 使用这个标签。 |
| `buyback-price` | 无，必填 | 额度未消耗时的收购单价 | 大于 0、最多两位小数。 |
| `max-quota` | 无，必填 | 收购额度上限 | 必须大于 0 的整数。 |
| `recover-per-hour` | `0` | 每小时恢复的收购额度 | 非负整数；按懒加载结算。 |
| `price-decay-min-mult` | `0.5` | 额度收满时的最低价格倍率 | `(0,1]`；1 表示不衰减，收购价随已用额度线性下降。 |

### `items[]`

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `slot` | `0` | 界面槽位 | 整数；有效界面槽位为 0–53。 |
| `item-id` | 无，必填 | 核心物品模板 id | 必须能在核心物品模板中解析。 |
| `currency` | `GOLD` | 货币结算币种 | 非以物换物时为 `GOLD` / `POINTS`；SYSTEM 必须金币，MALL 必须点券。 |
| `buy-price` | 无（非以物换物必填） | 单件买价 | 大于 0、最多两位小数；配置为 `barter` 时忽略。 |
| `stock` | `-1` | 初始/补满库存 | `-1` 为无限，`>=0` 为有限；SYSTEM 样例通常写 `-1`，但代码不会按类型强制覆盖其他值。 |
| `restock-minutes` | `0` | 每多少分钟补满一次库存 | 非负整数；0 不自动补货。按整周期懒加载。 |
| `daily-limit` | `0` | 每人每日限购件数 | 非负整数；0 不限；按北京时间日切。 |
| `barter` | 空列表 | 以物换物成本 | 每项 `{item-id, amount}` 或简写 `"模板:数量"`；数量必须为正整数；只允许 NPC。 |

最小可用例子：

```yaml
id: npc_blackmarket
type: NPC
display-name: "&5黑市掮客"
bound-npc-id: mm_npc_shadow_broker
share-mode: GLOBAL
close-distance: 8
sanity-requirement:
  max: 29
  deny-when-unknown: false
wallet:
  currency: GOLD
  initial: 50000
  max: 100000
  recover-per-hour: 10000
buyback-demands:
  - tag: abyss_material
    buyback-price: 300
    max-quota: 100
    recover-per-hour: 20
    price-decay-min-mult: 0.5
items:
  - slot: 10
    item-id: sanity_anchor_potion
    currency: GOLD
    buy-price: 800
    stock: 20
    restock-minutes: 60
  - slot: 14
    item-id: abyss_greaves
    stock: 1
    barter:
      - { item-id: abyss_core, amount: 5 }
```

### NPC 绑定识别

`bound-npc-id` 不是“MythicMobs API 查询”，而是底层实体识别：

1. 优先读取实体 PDC 的 `customrpg:npc_id`；值与某个 NPC 商店的 `bound-npc-id` 相等即绑定。
2. 若实体没有该 PDC，则读取实体自定义名；名字包含 `bound-npc-id`（不区分大小写）也可以绑定。
3. 识别不到的实体不被当作 NPC，也不会因此误伤普通生物或玩家。
4. 被识别的 NPC 受到的所有伤害会被取消；若打开界面后离开 NPC 超过 `close-distance`，每个 20 tick 的检查会关闭界面。

## 数据与持久化

本模块没有自建数据库表；交易资金与物品由 Core 的权威账本/物品服务处理，商店自身的可变状态落文件：

| 路径 | 内容 | 写入方式 |
|---|---|---|
| `plugins/CustomRPG-Shop/shops/<商店id>.state.yml` | 钱包、收购额度、库存、每日限购计数 | 先写 `.tmp` 再原子替换；崩服最多丢最后一次未落盘写入。 |

状态文件的实际结构：

```yaml
wallet:
  global: { amount: 5000000, at: 1765000000000, init: true }
  <uuid>: { amount: 5000000, at: 1765000000000, init: true }
quota:
  global:
    abyss_material: { used: 12, at: 1765000000000 }
stock:
  sanity_anchor_potion: { value: 18, at: 1765000000000 }
daily:
  '<uuid>|sanity_anchor_potion|<北京时间当日 0 点毫秒>': 3
```

- `wallet`：`share-mode: GLOBAL` 只使用 `global`；`PER_PLAYER` 按玩家 UUID 分开。`init` 用于区分“尚未按 `wallet.initial` 初始化”与“余额真的为 0”。
- `quota`：每个归属下按收购标签记录已用额度和结算时刻；价格随已用额度衰减，额度按小时懒加载恢复。
- `stock`：按 `item-id` 记录当前库存和上次补货结算时刻；启动后第一次读取时按配置初始化。
- `daily`：键格式为 `玩家UUID|物品模板|北京时间日切毫秒`；跨日后清理旧键。

交易顺序为“先占库存/限购 → 扣款或取交换物 → 发货”。只有扣款/取物明确失败才回滚；如果付款或发货结果未知（线程异常、未来异常、外部结算 `ERROR`），整笔冻结并进入内存待对账索引，不擅自退款或回滚库存。

## 与其他插件/API 的交互

- `CustomRPG-Core`：`EconomyService` 处理金币/点券扣款与付款，`ItemService` 解析模板与发货，`MenuApi` 提供界面，`ClaimBoxService` 承接背包满时的待领取。
- `CustomRPG-Sanity`：通过软依赖读数源提供理智值；没有读数源时由 `deny-when-unknown` 决定严格或宽容。
- 结算/税务：系统商店与 NPC 商店交易走 Core 的结算与账本；不要绕过服务直接改余额。
- 物品标签：收购匹配最终依赖物品模板的 tags，`buyback-demands[].tag` 必须与模板标签一致。
- 运维面板：`/crpg admin check shop` 读取 Shop 服务的内存待对账索引，用于定位“钱货卡在半空”的条目。

## 运维与排错

- 重载：使用 `/crpg admin shop reload`。重载非法时保留旧配置，修好文件后再次执行；不要只重载单个 `items` 段。
- 补货：`/crpg admin shop stock <id> <模板> <数量>`，正数增加、负数扣减。`stock: -1` 时库存视为无限，补货不会产生可观察变化；其他库存值按普通库存处理。
- 日志关键字：`[shop]`、`PENDING_RECONCILE`、`扣款 future 异常`、`发货结果未知`、`保存商店状态失败`、`未检测到理智读数源`。
- 玩家说“买到了但没扣钱”或“扣了钱没到货”：先查 `/crpg admin check shop` 和 `[shop]` 日志，再核对 Core 账本与待领取箱；未知状态不要手工回滚库存。
- NPC 无法交互：先确认 `type: NPC`、`bound-npc-id` 非空，再检查实体 PDC/自定义名；MythicMobs 名称本身不会自动被识别。
- 界面自动关闭：确认玩家与 NPC 的距离在 `close-distance` 内；这是防远程打开界面的保护，不是权限问题。
- 钱包收购不动：检查钱包余额、`currency` 是否与收购/付款币种一致、是否已达 `max`，以及收购额度是否已耗尽。
- 每日限购不重置：确认服务器时间与北京时间日切逻辑；不要直接改 `daily` 键，跨日清理会在启动和跨日时执行。
- 配置文件非法：启动阶段可能禁用插件，重载阶段保留上一份。用 YAML 解析器检查缩进、重复键和金额小数位。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
- [[内容与体验|内容与体验]]
- [[安全与运维|安全与运维]]
