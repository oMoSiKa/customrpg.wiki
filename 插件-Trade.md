# 面对面交易（Trade）插件

> 插件名 `CustomRPG-Trade`，类型为玩家交互增补插件，一句话定位：用请求、报价、双重准备、延迟结算和托管退款，完成两名玩家之间的钱货交换。

## 职责

- 处理交易请求、接受、拒绝、取消、免打扰、精确金额设置与演练模式。
- 提供 3×3 物品报价区、金币/点券控制栏、双方报价摘要和税费回执。
- 在双方确认后延迟结算，避免最后一刻换物；改动报价会重置双方准备状态。
- 把钱款与物品放进可恢复的托管流程；失败、退出、死亡、传送、超时或关服时原路退回。
- 通过 Core 的税服务报价，不在本插件维护第二套税率。
- 将未确定退款、未完成结算写入文件与核心运维入口，支持重启对账和人工处理。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 命令、物品、经济、菜单、待领取箱、权限和税服务都由核心提供。 |
| 软依赖 | `LuckPerms` | `softdepend: [LuckPerms]` 只保证权限插件先加载。根命令、请求、接受、取消直接调用 Bukkit `Player#hasPermission(...)`；只有点券权限检查走 Core `PermissionService`。 |
| 加载顺序 | Core 之后，LuckPerms 若存在则优先加载 | 核心服务可能异步晚到，本插件每秒重试并支持惰性解析。 |
| 配置非法 | 整份退回内置默认值并记 SEVERE | 不崩服；重载成功后直接替换协调器配置，巡检、距离、结算延迟等立即使用新值。只有会话创建时捕获的每方物品上限和请求截止时间仍按旧值。 |
| 税服务缺失 | 含钱款交易拒绝，纯物品交易可继续 | 绝不按 0 税放行，也绝不使用 `trade.yml` 中的旧税率。所有结算交付仍依赖 Core `ClaimBoxService`。 |
| 物品服务缺失 | 无法打开可搬运界面 | 提示核心物品服务尚未就绪；文件会话与请求状态仍在。 |
| 退款投递不确定 | 进入待核对 | 写 `unresolved-items.log` 并保留账本，禁止重复投递造成复制物品；正常退款进入 Core 待领取箱。 |

## 命令

所有子命令都挂在 `/crpg trade` 下；Core 根命令别名 `/rpg trade` 可用，但没有 Trade 子命令别名。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg trade <玩家名>` | 发起交易；若对方已向你发起请求，则直接接受 | 发起需要 `customrpg.trade.request`；接受分支需要 `customrpg.trade.accept` |
| `/crpg trade accept [玩家名]` | 接受待处理请求；不带名字时接受当前唯一请求 | `customrpg.trade.accept` |
| `/crpg trade deny [玩家名]` | 拒绝待处理请求；不带名字时拒绝当前唯一请求 | `customrpg.trade.accept` |
| `/crpg trade cancel` | 取消自己当前这一笔交易 | `customrpg.trade.cancel` |
| `/crpg trade toggle` | 开关交易免打扰；仅内存保存，退出登录清除 | `customrpg.trade` |
| `/crpg trade gold <金额>` | 设置自己报价中的金币，0 表示不放 | `customrpg.trade` |
| `/crpg trade points <金额>` | 设置自己报价中的点券，0 表示不放 | `customrpg.trade`；正金额时实时要求 `customrpg.trade.points`，设 0 不检查该节点 |
| `/crpg trade info` | 查看对手、阶段、双方报价、准备/确认状态和税源 | `customrpg.trade` |
| `/crpg trade test` | 与虚拟假人演练完整流程，无真实钱货转移 | `customrpg.trade` |

Shift + 右键附近玩家也可快捷发起或接受交易，入口由 `shift-right-click-request: true` 开启；此时仍先检查 `customrpg.trade`。

命令细节：

- 所有 `/crpg trade ...` 都拒绝控制台，只有玩家可以执行。
- 没有匹配到固定子命令的首参数会被当作玩家名，走发起/接受分支，不会打印用法。
- `/crpg trade accept`、`deny`、`gold`、`points` 的尾部多余参数会被忽略；`accept`/`deny` 只读取第二个参数作为玩家名。

## 权限节点

### 本插件声明

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---:|---|---|
| `customrpg.trade.request` | `true` | 发起面对面交易请求 | 普通玩家组；`/crpg trade <玩家名>` 的发起分支。 |
| `customrpg.trade.accept` | `true` | 接受或拒绝交易请求 | `accept` 与 `deny` 共用；点击请求消息里的接受/拒绝按钮同样检查它。 |
| `customrpg.trade.cancel` | `true` | 取消自己进行中的交易 | 只显式约束 `/crpg trade cancel`，并不覆盖 GUI 关闭/界面取消。 |

### Core 定义

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---:|---|---|
| `customrpg.trade` | `true` | 面对面交易入口权限（不是带 children 的父节点） | `/crpg trade` 命令层、Shift 右键入口与多数子命令的基础权限；不自动授予 request/accept/cancel。 |
| `customrpg.trade.points` | `false` | 点券流转权限 | 正金额点券设置和最终结算时，双方都必须持有；设置 0 时跳过该检查，OP 在交易权限判定中直接放行。 |

### 节点关系（不是带 children 的父子继承）

- `customrpg.trade` 是命令入口节点，不等于“发起请求”节点；没有它，命令和快捷入口都不能使用。
- `request`、`accept`、`cancel` 是插件自己声明的三个独立节点，各自约束具体动作，不是 `customrpg.trade` 的 Bukkit `children`，也不会自动继承。
- `customrpg.trade.points` 是点券流转的独立额外门禁，**不继承**给 `customrpg.trade` 持有者。
- 权限服务未就绪或查询异常时，点券检查按无权限处理（fail-closed）；没有权限不能通过“界面先开再切币种”绕过。
- 正金额点券设置和最终结算要求交易双方都持有 `customrpg.trade.points`；把点券金额设为 0 时不会检查该节点。

### GUI 取消与命令取消的差异

| 操作 | 是否检查 `customrpg.trade.cancel` | 行为 |
|---|---|---|
| 点击界面里的“取消”按钮 | 不显式检查 | 只要求当前玩家是该会话的 viewer；鼠标上不能有物品，然后整笔取消并退物。 |
| 直接关闭交易界面（ESC/窗口关闭） | 不显式检查 | 下一 tick 取消整笔交易并退物；结算已经启动或会话已提交/取消时不再重复处理。 |
| 执行 `/crpg trade cancel` | 显式检查 | 先验证子权限，再要求确实存在进行中交易，然后取消。 |
| 退出、死亡、传送、关服 | 不检查 cancel 子权限 | 由插件自动取消/关闭并进入退款流程，属于安全兜底，不应被权限阻断。 |

因此，玩家即使被收回 `customrpg.trade.cancel`，仍可能通过关闭界面终止交易；这是当前实现的明确差异。

## 配置

配置文件：`plugins/CustomRPG-Trade/trade.yml`。税率**不在**此文件。

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---:|---|---|
| `request-timeout-seconds` | `30` | 请求必须被接受的时限 | 5..300 的整数秒。 |
| `idle-timeout-seconds` | `120` | 无操作自动取消时限 | 10..3600 的整数秒。 |
| `max-distance` | `10` | 双方最远距离；跨世界视为超距 | 1..64 的数值。 |
| `max-items-per-side` | `9` | 每方报价物品上限配置值 | 解析允许 1..64，但界面固定 3×3，实际最多 9。 |
| `menu.rows` | `6` | 交易界面行数配置值 | 解析允许 3..6，但界面固定 6 行（54 格）。 |
| `request-cooldown-seconds` | `3` | 两次发起之间的冷却 | 0..60 的整数秒。 |
| `settle-delay-millis` | `1000` | 双方确认后真正结算前的延迟 | 0..5000 毫秒。 |
| `shift-right-click-request` | `true` | 是否允许 Shift + 右键玩家快捷发起/接受 | 布尔值。 |
| `refund.deliver-on-join` | `true` | 玩家上线时检查历史本地退回暂存 | 布尔值；当前实现只检测并写 SEVERE 告警，**不会自动补发**。正常退款从 Core `/crpg claimbox` 领取（权限 `customrpg.use`），历史暂存需人工核对。 |

示例：

```yaml
request-timeout-seconds: 30
idle-timeout-seconds: 120
max-distance: 10
max-items-per-side: 9
menu:
  rows: 6
request-cooldown-seconds: 3
settle-delay-millis: 1000
shift-right-click-request: true
refund:
  deliver-on-join: true
```

界面行数与物品格的实际行为：

- 配置的 `menu.rows` 3..5 仍按固定 6 行渲染；启动时会 WARN 一次。
- `max-items-per-side` 写 1..8 会实际减少每方可用物品格；写 9 为界面满额；写 10..64 会夹到 9，启动时会 WARN 一次。
- 不应通过把 `menu.rows` 调小来隐藏控制栏，固定布局依赖 6 行。

## 交易流程

1. 发起请求：检查双方在线、非自己、距离、是否忙碌、冷却、对方免打扰和请求权限。
2. 接受请求：检查接受权限；打开双方交易界面。
3. 放置报价：每方最多 9 件物品，并可设置金币/点券；点券金额为正时要求双方均有点券权限。
4. 准备：第一次点击准备锁定自己的报价；双方都准备后，再次点击准备即为确认。
5. 延迟结算：等待 `settle-delay-millis`；期间任何报价改动都会重置双方准备并取消尚未执行的结算。
6. 结算：读取双方钱包、生成计划、移动物品与钱款；成功后写收据并关闭会话。
7. 失败/取消：物品和钱款按托管记录退回；无法确定投递结果时进入待核对，不盲目重试。

运行规则：

- 请求 30 秒过期；无操作 120 秒取消；距离超过 10 格取消；插件每秒巡检。
- 钱在结算时才动；准备阶段和确认阶段物品都在会话托管中。
- 交易税由收到钱的一方承担：付款方扣除报价金额，收款方按 Core 税后净额入账；税额不进入任何玩家账户。
- 没有税服务、报价异常、税额不低于成交额或报价不守恒时，含钱款交易整笔拒绝并退物。
- 交易失败、取消、超时、离线、死亡或传送时，物品进入退款/待领取路径；不会无条件直接塞回原背包。
- 正常退款进入 Core `ClaimBoxService` 待领取箱；投递结果不确定时写 `unresolved-items.log` 并保留账本。当前没有正常写入 `refundbox.log` 的新退款路径，不能把它当作自动兜底。
- 如果 Core `ClaimBoxService` 缺失，纯物品交易的结算交付也会停在待核对，而不只是含钱交易受影响。
- `trade test` 假人不检查距离/在线，不产生真实钱货转移，结束时走取消/退款路径。

## 数据与持久化

运行期以文件为主：

| 文件 | 内容 | 说明 |
|---|---|---|
| `plugins/CustomRPG-Trade/trade-sessions.log` | 进行中/已提交会话快照 | 文件头 `# customrpg-trade sessions v1`；每条为 `S`、状态、JSON 三段，状态可为 `PENDING` / `COMMITTED` / `ROLLED_BACK`，文件字段以竖线分隔。 |
| `plugins/CustomRPG-Trade/refundbox.log` | 遗留本地退款暂存 | 当前没有正常写入路径；`deliverRefunds()` 只读取并告警，不能当作自动兜底领取箱。 |
| `plugins/CustomRPG-Trade/unresolved-items.log` | 投递结果不确定的物品 | 禁止重复投递；需人工核对后处理。 |
| `plugins/CustomRPG-Trade/settlements.log` | 在途结算账本 | 状态含 `STARTED`、`MONEY_PAID`、`DELIVERING`、`COMPENSATION_PENDING`、`REVIEW_REQUIRED`。 |

写入与会话恢复：

- `trade-sessions.log` 使用临时文件、`fsync` 和原子替换；损坏行跳过并告警。
- 重启后读取残留 `PENDING` 会话时，协调层会将会话置为 `REVIEW_REQUIRED` 并保留凭据，不会自动取消、退款、冲正或退回原物。
- 启动对账会把 `settlements.log` 中未完成的在途结算标记为 `REVIEW_REQUIRED`；`retrySettlement()` 当前恒返回 `false`，只能人工核对。
- 状态含义：`STARTED` 表示结算账本已开始；`MONEY_PAID` 表示钱款步骤已成功；`DELIVERING` 表示已开始发物；`COMPENSATION_PENDING` 表示冲正失败；`REVIEW_REQUIRED` 表示证据不足或待人工处理。
- 不要仅凭旧状态重放退补；先核对钱款流水、待领取箱与 `unresolved-items.log`，避免重复退款或复制物品。

数据库迁移：

| 表 | 版本 | 字段/状态 |
|---|---:|---|
| `crpg_trade_sessions` | `1400`（代码中定义，未登记） | `tx_id`、`player_a`、`player_b`、`payload_json`、`status`、`created_at`、`updated_at`，主键 `tx_id`。 |

`TradeMigrations` 只定义了建表结构，Trade 启动流程没有调用 `CoreApi.migrations().register(...)`，因此当前源码不会因插件启动而创建该表。运行期权威存储是 `trade-sessions.log`，不要把这张未登记的表当成可用数据源。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| `CustomRPG-Core` 物品 | 序列化报价物品、校验物品归属、托管/退款、投递待领取箱。 |
| `CustomRPG-Core` 经济 | 读取双方余额，执行金币/点券结算与冲正；本插件不直接改余额。 |
| `CustomRPG-Core` 税服务 | 使用 `TaxService` 获取场景报价；税率来自 `settle.yml`，`trade.yml` 没有 tax 段。 |
| `CustomRPG-Core` 待领取箱 | 正常退款通过 `ClaimBoxService` 投递；缺失时退款或结算交付进入待核对。 |
| `CustomRPG-Core` 权限 | 只有 `customrpg.trade.points` 通过 `PermissionService` 判断，服务异常时 fail-closed；其他 Trade 节点走 Bukkit `Player#hasPermission`。 |
| `CustomRPG-Dungeon` | 同副本小队交易免税由 Dungeon 注入核心税费判定，Trade 不自行识别副本。 |
| 核心运维入口 | `source=trade` 上报未完成结算和未确定投递，支持人工核对，不自动重复退补。 |

## 运维与排错

- 重载：执行 `/crpg admin reload`。配置重载不会清空进行中的交易；协调器直接替换配置，巡检、距离、无操作超时和结算延迟等立即读取新值。只有会话创建时捕获的每方物品上限和请求截止时间仍按旧值。
- 配置非法：整份退回内置默认并记 SEVERE；修好后再次重载，不要在生产中保留半份 YAML。
- 日志关键字：`[trade] 结算`、`交易完成`、`结算结果不确定`、`退款未确认`、`退款投递未确认`、`冲正失败`、`已按 6 行渲染`、`交易税`、`点券交易需要双方都有`。
- 玩家说“关闭界面后物品不见了”：先查 `trade-sessions.log`、`unresolved-items.log` 与 Core 待领取箱；`refundbox.log` 只用于核对历史遗留，不要直接按旧快照再退一次。
- 对方不收请求：检查距离、双方是否忙碌、请求冷却、对方 `toggle` 免打扰，以及 `request` 权限。
- 接受/拒绝按钮无效：确认玩家有 `customrpg.trade.accept`，请求未超过 30 秒，且双方在线。
- 点券无法设置或结算：检查双方 `customrpg.trade.points`；服务未就绪时按无权限处理，不要用 OP 之外的临时放宽绕过。
- 含钱交易总是失败：先确认 Core `TaxService` 就绪、`settle.yml` 合法、税后净额大于 0；纯物品交易可用来区分是否税费问题。
- 重启后出现待核对：处理 `settlements.log` 中的 `REVIEW_REQUIRED`（可能来自原来的 `STARTED`、`MONEY_PAID` 或 `DELIVERING`），先核对钱款流水和待领取箱，再人工决定补发，禁止自动重放或重复退钱。
- 玩家收不到退款：确认 Core `ClaimBoxService` 正常，并让玩家执行 `/crpg claimbox`（权限 `customrpg.use`）；服务缺失时即使纯物品交易也会停在待核对。
- `trade test` 只用于演练；假人不检查距离和在线，不代表真实交易会跳过这些检查。
- 玩家权限被收回后仍能关闭界面取消：这是设计差异，不是绕过命令权限；真正需要阻断交易时应移除 `customrpg.trade` 入口。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[经济与流通|经济与流通]]
