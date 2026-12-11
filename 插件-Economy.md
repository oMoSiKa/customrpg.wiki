# 经济（Economy）插件

> 插件名 `CustomRPG-Economy`，类型为经济交互增补插件，一句话定位：为 Core 的权威金币/点券账本提供玩家转账、流水、排行、管理员改账和 Vault 经济桥。

## 职责

- 提供金币与点券的余额、分页流水和排行榜命令。
- 提供玩家对玩家转账，并在转账前执行金额、自转、目标存在性和点券权限检查。
- 提供管理员 `give` / `take` / `set` 改余额入口，以及只读余额查询；所有可用的改账动作必须写审计。
- 将 Vault 的同步经济接口桥接到 Core 的异步结算中心；只暴露金币，不另造银行账本。
- 不直接读写余额表和流水表；所有金额动作调用 Core 的 `EconomyService`、`EconomyAdminService`、`LedgerSource`、`BalanceRankingSource`。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | `plugin.yml` 声明 `depend: [CustomRPG-Core]`；取不到 `CoreApi` 时插件记录 ERROR 后停用。 |
| 软依赖 | `Vault` | 未安装、未启用或 VaultAPI 类不可用时跳过桥接，金币/点券命令照常工作。 |
| 加载顺序 | Core 之后 | 命令注册表、经济服务、流水/排行端口均由 Core 提供。 |
| Core 服务晚到 | 自动重解析 | 核心配置发布或重载时重新解析服务；命令调用时也会做惰性重解析。 |
| 经济服务缺失 | 命令友好降级 | 余额、转账、排行等返回“暂不可用”并记 WARN，不抛到命令层。 |
| 配置非法 | 逐项回落默认值 | 单键类型错误或页码越界时使用内置默认并 WARN；文件缺失也按默认运行。 |

## 命令

所有命令挂在核心 `/crpg` 下；核心根命令别名 `/rpg` 同样可用，以下 `/crpg ...` 也可写成 `/rpg ...`。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg money balance` | 查询自己的金币余额 | `customrpg.use` |
| `/crpg money ledger [页码]` | 查询自己的金币流水 | `customrpg.use` |
| `/crpg money pay <玩家> <金额>` | 向指定玩家转金币 | `customrpg.pay.gold` |
| `/crpg money top [页码]` | 查看金币排行榜 | `customrpg.use` |
| `/crpg token balance` | 查询自己的点券余额 | `customrpg.use` |
| `/crpg token ledger [页码]` | 查询自己的点券流水 | `customrpg.use` |
| `/crpg token pay <玩家> <金额>` | 向指定玩家转点券 | 命令层 `customrpg.use`；转账双方实际都需要 `customrpg.trade.points` |
| `/crpg token top [页码]` | 查看点券排行榜 | `customrpg.use` |
| `/crpg admin eco give <玩家> <gold\|points> <数额>` | 管理员增加余额 | `customrpg.admin.eco` |
| `/crpg admin eco take <玩家> <gold\|points> <数额>` | 管理员扣除余额；不允许扣成负数 | `customrpg.admin.eco` |
| `/crpg admin eco set <玩家> <gold\|points> <数额>` | 原子设置为指定余额 | `customrpg.admin.eco` |
| `/crpg admin eco show\|check\|query\|info\|查 <玩家> <gold\|points>` | 只读查询目标余额；审计服务可用时写一条 `admin.eco` 查询记录 | `customrpg.admin.eco` |

隐藏兼容命令仍然可执行，但不出现在 help/Tab 一级补全中：

| 命令 | 作用 | 权限与备注 |
|---|---|---|
| `/crpg pay <玩家> <gold\|points> <金额>` | 旧版转账入口 | 命令权限为 `customrpg.pay.gold`；选点券时仍额外要求双方 `customrpg.trade.points`。 |
| `/crpg ledger [页码]` | 旧版流水入口，混合展示全部币种 | `customrpg.use` |
| `/crpg top [gold\|points] [页码]` | 旧版排行入口；不写任何参数时默认金币，一旦给第一个参数就必须是币种，不能只给页码 | `customrpg.use` |

金额与参数规则：

- `balance`、`ledger`、`pay` 等个人命令只允许玩家执行；`money top`、`token top` 和旧版 `top` 没有发送者类型检查，控制台也可以执行。管理员 `admin eco` 可以由控制台执行，操作者记为 `CONSOLE`。
- 金额必须大于 0、最多两位小数、最大 `2147483647`；内部以 `0.01` 为最小单位的整数记账。
- 不允许自己转给自己。
- `pay.enabled: false` 只关闭玩家转账；管理员 `admin eco` 不受影响。
- 管理员 `give/take/set` 也必须输入大于 0 的数额；`set` 的“设为 0”会被统一金额校验拒绝，需要先停服评估或通过受控数据库操作处理。
- 货币参数除 `gold` / `points` 外，还接受 `金币`、`点券`、`point`；管理员 `admin eco` 还接受 `add`（等同 `give`）和 `remove`（等同 `take`）。
- `/crpg top 2` 会把 `2` 当作币种并报错；旧版排行应写 `/crpg top gold 2` 或 `/crpg top points 2`。

## 权限节点

本插件的 `plugin.yml` **没有自己的 `permissions:` 段**。以下节点全部来自 `CustomRPG-Core`，Economy 只检查和使用。

| 节点 | 默认值 | 来源/关系 | 说明 | 使用场景/备注 |
|---|---:|---|---|---|
| `customrpg.use` | `true` | Core | 使用个人经济查询与流水/排行 | 普通玩家组；也是点券转账的命令层入口权限。 |
| `customrpg.pay.gold` | `true` | Core | 金币转账 | 玩家 `/crpg money pay`；隐藏旧命令 `/crpg pay` 也检查它。 |
| `customrpg.trade.points` | `false` | Core | 点券流转 | 在线双方通过权限服务检查；离线收款方只按 `isOp()` 或权限默认值判断，真实 LuckPerms 自定义授权不会被读取。节点名可由 `pay.points-permission` 改写。 |
| `customrpg.admin.eco` | `op` | Core | 经济调整与余额查询 | 管理员改账入口；也是所有 `admin eco` 查询的权限。 |
| `customrpg.admin` | `op` | Core 父节点 | 管理员总节点 | 默认 `children` 中 `customrpg.admin.eco: true`，给总节点也会继承经济管理权限。 |

## 配置

配置文件：`plugins/CustomRPG-Economy/economy.yml`。

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---:|---|---|
| `pay.enabled` | `true` | 是否允许玩家使用转账命令 | 布尔值；非布尔值回落 `true` 并 WARN。 |
| `pay.points-permission` | `customrpg.trade.points` | 点券流转权限节点 | 非空文本；空白时回落默认节点。 |
| `ledger.page-size` | `10` | 流水每页条数 | 数值 1..50；解析器用 `Number.intValue()`，`10.5` 会截成 `10` 后通过，没有小数校验。越界或非数字回落 `10`。 |
| `rank.page-size` | `10` | 排行每页条数 | 数值 1..50；同样会截断小数（例如 `20.9` → `20`），越界或非数字回落 `10`。 |
| `vault.enabled` | `true` | 是否注册为 Vault 经济提供者 | 布尔值；只在 Vault 已安装且启用时生效。 |
| `vault.currency-name-singular` | `金币` | 报给 Vault 的单数货币名 | 非空文本。 |
| `vault.currency-name-plural` | `金币` | 报给 Vault 的复数货币名 | 非空文本。 |

示例：

```yaml
pay:
  enabled: true
  points-permission: customrpg.trade.points

ledger:
  page-size: 10

rank:
  page-size: 10

vault:
  enabled: true
  currency-name-singular: 金币
  currency-name-plural: 金币
```

本文件没有税率、转账手续费、余额上限或扣款顺序配置。税率唯一来源是 Core 的 `settle.yml`。

## 数据与持久化

Economy 没有自己的数据库表、PDC 或玩家数据文件。余额、流水和玩家名缓存由 Core 的结算模块维护：

| 表 | 作用 | 关键字段/说明 |
|---|---|---|
| `crpg_balances` | 每个玩家、服务器、币种的权威余额 | 主键 `(uuid, server_id, currency)`；`amount` 为最小单位整数。 |
| `crpg_ledger` | 每次余额变化的流水 | 基础字段含 `tx_id`、`uuid`、`currency`、`delta`、`balance_after`、`reason`、`meta_json`、`created_at`；后续迁移增加 `actor` 与 `idem_key`。 |
| `crpg_players` | UUID 到最近玩家名的缓存 | 排行显示名使用；玩家名以最近记录为准。 |

运行期行为：

- 玩家转账走 Core 的原子转账事务，付款与收款各留流水并共享同一 `tx_id`。
- `admin eco give/take` 走存款/扣款服务；`set` 走 `EconomyAdminService.setBalance`，由 Core 在同一事务里读、算差额、写入。
- `AdminEcoCommand` 在审计服务不可用时拒绝改账，避免出现“钱变了但无审计”。
- 查询余额同样会在审计服务可用时写一条 `admin.eco` 查询记录。
- Economy 的流水页只能通过 Core 的 `LedgerSource` 读取；端口缺失时提示“核心未提供流水查询接口”，绝不直接 SQL 查询。
- 排行只能通过 `BalanceRankingSource` 读取；端口缺失时提示不可用并记 WARN。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| `CustomRPG-Core` 经济服务 | `balance`、`deposit`、`withdraw`、`transfer`；Economy 不记账、不碰表。 |
| `CustomRPG-Core` 流水/排行端口 | `LedgerSource` 提供分页流水；`BalanceRankingSource` 提供排行和总数。 |
| `CustomRPG-Core` 审计 | 管理员改账与余额查询写 `admin.eco`；审计不可用时改账拒绝执行。 |
| `CustomRPG-Core` 税服务 | 本插件不计算交易税；面对面、交易行、商店税由 `settle.yml` 和 `TaxService` 决定。 |
| `Vault` | 注册优先级 `Highest` 的 `Economy` 提供者，只支持金币、两位小数；银行方法全部 `NOT_IMPLEMENTED`。 |

### Vault 桥接细则

- 只有 `vault.enabled: true`、Vault 插件存在且已启用时才注册；否则跳过并记录 INFO/WARN。
- 余额读取走短时快照缓存，最多每 1 秒刷新一次，避免第三方插件循环查询压垮数据库。
- 首次查询某个玩家且快照未知时可能先返回 `0`，同时异步刷新；下一次读取会拿到真实余额。
- 存款和扣款以 Vault 的同步返回值给出乐观结果，真实结算异步执行；完成后纠正快照，失败会 WARN 并使快照失效。
- 第三方传入超过两位小数时按服务器不亏的方向换算：入账向下取到 `0.01`，扣款向上取到 `0.01`。
- 不支持银行账户、银行余额、银行存取或成员管理。
- 关闭 Vault 桥接或修改桥接开关后，建议重启服务器以注销已注册的 Vault 提供者；仅重载配置不保证撤销当前注册。

### 税务边界

`economy.yml` 没有税率。玩家 `/crpg money pay` / `/crpg token pay` 是直接转账，不是交易行、商店或面对面交易，不进入交易税流程。交易税由 Core `settle.yml` 控制：

| 场景 | Core 默认税率 | 说明 |
|---|---:|---|
| 面对面交易 | `0.05` | 5%；场景开关 `tax.scenes.face-to-face: true`。 |
| 交易行/拍卖 | `0.10` | 10%；场景开关 `tax.scenes.market: true`。 |
| 系统商店 | `0.00` | 默认不收；场景开关 `tax.scenes.system-shop: false`。 |

取整默认 `CEILING`，同副本小队免税由 `exempt-in-dungeon-party: true` 控制。修改税率应改 `settle.yml`，不要在本插件寻找不存在的 tax 键。

## 运维与排错

- 重载：使用 `/crpg admin reload` 让核心重新发布配置并重解析经济服务；单独改 `economy.yml` 后不要期待插件自行重启。
- 日志关键字：`未取到 CoreApi`、`economy.yml 已异步读取`、`核心未提供流水查询接口`、`核心未提供余额排行查询接口`、`审计服务不可用`、`Vault 结算失败`、`Vault 结算未成功`。
- 转账被拒：核对金额是否大于 0、最多两位小数、未超过 `2147483647`、目标是否存在、是否自转；点券转账还要核对双方权限。
- 点券权限改名：修改 `pay.points-permission` 后，LuckPerms 等权限插件必须同步给双方新节点；否则会出现命令可见但转账被拒。
- 排行榜无数据：`crpg_balances` 无对应币种记录时显示空榜是正常的；`crpg_players` 仅影响显示名，不影响金额。
- 流水不可用：通常是 Core 没有注册 `LedgerSource`，不是 Economy 的数据库连接问题。
- 管理员 `set` 失败：先确认 Core 是否注册了 `EconomyAdminService`；缺失时改用 `give`/`take`，不要手工拼接“先查再加减”。
- Vault 读数为 0：优先判断是否为首次查询尚未完成异步刷新；持续为 0 时查 Core 余额、Vault 是否启用及桥接注册日志。
- 玩家说“付了钱没到账”：先查 `crpg_ledger` 的同一 `tx_id` 两条流水和 `/crpg admin check` 相关模块待办；不要在未核账前手工补钱。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[经济与流通|经济与流通]]
