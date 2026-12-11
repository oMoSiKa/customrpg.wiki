# 个人仓库（Storage）插件

> 插件名 `CustomRPG-Storage`，类型为物品管理增补插件，一句话定位：提供 36 格主仓、九个可解锁背包槽、36 格临时垃圾箱与可恢复的待领取队列。

## 职责

- 打开个人主仓，按 45 格一页翻页，支持点击背包物品存入、Shift 快捷存入、主手存入和全部存入。
- 管理 1..9 号背包槽：1..5 金币解锁、6..7 VIP 权限解锁、8..9 点券解锁。
- 背包槽是否可用由 Core `BagProfileService.profile(item).bag()` 与模板 `bag-capacity` 判定；配置里的 `bag-tag` 只用于提示/日志，并不是实际准入的标签过滤器。
- 提供 36 格临时垃圾箱；关闭时把未清空物品退回背包，放不下则进待领取箱。
- 维护仓库侧 `claimbox.log`，让取出失败、垃圾箱返还失败、容量调小后的溢出物品仍可领取。
- 用托管日志与原子文件写入保证存入/取出不会因崩服留下半件物品。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | `plugin.yml` 声明 `depend: [CustomRPG-Core]`；命令、物品模板、背包识别、经济与菜单均由核心提供。 |
| 软依赖 | 无 | 本插件没有 `softdepend`。 |
| 启动时序 | 先本地装配，再晚绑定 Core | 文件、IO 线程、菜单与登录监听先建立；CoreApi、命令和核心服务每秒重试，最多约 60 秒。 |
| Core 服务晚到 | 转惰性解析 | 60 秒仍未就绪会停止轮询并告警；玩家打开仓库或存取物品时再尝试解析。 |
| 配置非法 | 启动直接禁用；重载整份拒绝 | 启动期任一项不合法即停用插件；运行期重载失败会保留旧配置。 |
| 物品/菜单服务缺失 | 友好提示 | 打开界面或存取时提示“核心服务尚未就绪”，不抛异常。 |
| 背包识别缺失 | 禁止放入背包 | 提示背包识别服务尚未就绪，不影响主仓已有物品的浏览。 |

## 命令

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg storage` | 打开个人仓库主仓 | `customrpg.storage` |
| `/crpg storage bags` | 打开背包槽总览，解锁槽位或放入/取下背包 | `customrpg.storage` |
| `/crpg storage claim` | 打开仓库侧待领取箱 | `customrpg.storage` |
| `/crpg storage trash` | 打开 36 格临时垃圾箱 | `customrpg.storage` |
| `/crpg storage info` | 显示主仓/总容量、已解锁槽位、已装背包和待领取数量 | `customrpg.storage` |
| `/crpg claim` | 打开同一个仓库侧待领取箱 | `customrpg.use` |
| `/crpg claim all` | 一键领取待领取箱中能放入背包的物品 | `customrpg.use` |

说明：

- `/crpg claim` 只有在 `claim-command: true` 时注册；关闭后 `/crpg storage claim` 仍然存在。
- `/crpg claim` 与 `/crpg storage claim` 指向同一待领取队列，但命令层权限不同。
- `/crpg storage ...` 与 `/crpg claim` 都只允许玩家执行，控制台会被拒绝；Core 根命令别名 `/rpg` 可用，但 Storage 没有子命令别名。
- 未知的 `/crpg storage <子命令>` 会打印用法；`/crpg claim foo` 会直接打开待领取箱；`/crpg claim all` 后的额外参数会被忽略。
- 没有独立的管理员仓库命令；配置重载使用 `/crpg admin reload`。
- `/crpg claim` 的注册发生在启动/晚绑定阶段；用 `/crpg admin reload` 把 `claim-command` 从 `true` 改成 `false`（或反向）不会注销或注册该命令，通常需要重启。

## 权限节点

本插件 `plugin.yml` **没有自己的 `permissions:` 段**。以下节点定义在 Core，且是彼此独立的扁平节点，没有 `children` 或继承关系：

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---:|---|---|
| `customrpg.storage` | `true` | 使用仓库、背包槽、垃圾箱和仓库待领取箱 | 普通玩家组；`/crpg storage …` 的主权限，不是 VIP 节点的父节点。 |
| `customrpg.use` | `true` | `/crpg claim`、`/crpg claim all` 的权限 | 核心通用节点；与 `customrpg.storage` 分开。 |
| `customrpg.storage.vip1` | `false` | 解锁并保持第 6 号 VIP 背包槽 | 独立权限节点；默认不给，权限过期后该槽只取不存。 |
| `customrpg.storage.vip2` | `false` | 解锁并保持第 7 号 VIP 背包槽 | 独立权限节点；默认不给，权限过期后该槽只取不存。 |

VIP 权限不是“已解锁就永久有效”：每次渲染、存入、取出和取背包时都会重新检查。权限过期后：

- 仍可打开并取出已有物品；
- 不允许继续存入；
- 必须先把槽内物品取空，才能取下空背包。

## 配置

配置文件：`plugins/CustomRPG-Storage/storage.yml`。

### 顶层键

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---:|---|---|
| `main-capacity` | `36`（随包默认；缺键即报错） | 主仓格数 | 9..54，且必须是 9 的倍数。解析器要求键存在，不会在缺键时回落到 36。 |
| `bag-tag` | `"customrpg:bag"` | 提示/日志中展示的背包标签文本 | 只校验“非空且至少含一个 `:`”，不严格校验命名空间/路径两侧；实际准入由 Core 背包画像的 `bag()` 决定，改它不会改变可放入物品。 |
| `max-bag-capacity` | `54` | 单槽允许的最大格数 | 9..54，必须是 9 的倍数，54 为硬顶。 |
| `claim-command` | `true` | 启动时是否由本插件注册 `/crpg claim` | 布尔值；只在启动/晚绑定注册一次，重载不会动态增删命令。核心以后提供同名命令时可改 `false` 让位并重启。 |
| `slots` | 9 个随包定义（缺失则空映射） | 1..9 号背包槽解锁定义 | 映射；键只能是 1..9，类型必须与槽位号匹配。缺少 `slots` 时解析结果为空，不会自动生成 9 个可解锁槽；文件层仍可能生成 1..9 的锁定占位。 |

### 默认槽位

| 槽位 | 类型 | 解锁条件/费用 | 默认含义 |
|---:|---|---|---|
| 1 | `NORMAL` | `cost-gold: 2000` | 金币背包槽，永久解锁。 |
| 2 | `NORMAL` | `cost-gold: 8000` | 金币背包槽，永久解锁。 |
| 3 | `NORMAL` | `cost-gold: 20000` | 金币背包槽，永久解锁。 |
| 4 | `NORMAL` | `cost-gold: 50000` | 金币背包槽，永久解锁。 |
| 5 | `NORMAL` | `cost-gold: 100000` | 金币背包槽，永久解锁。 |
| 6 | `PERMISSION` | `permission: "customrpg.storage.vip1"`、`cost-gold: 0` | VIP 权限槽。 |
| 7 | `PERMISSION` | `permission: "customrpg.storage.vip2"`、`cost-gold: 0` | VIP 权限槽。 |
| 8 | `POINTS` | `cost-points: 300` | 点券背包槽，永久解锁。 |
| 9 | `POINTS` | `cost-points: 600` | 点券背包槽，永久解锁。 |

### 槽位字段

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `type` | 无，必填 | 槽位类型 | 仅 `NORMAL` / `PERMISSION` / `POINTS`，大小写不敏感。 |
| `cost-gold` | `0` | 金币解锁费用 | 非负、最多两位小数、不超过 `2147483647`。 |
| `cost-points` | `0` | 点券解锁费用 | 非负、最多两位小数、不超过 `2147483647`。 |
| `cost-items` | 空列表 | 额外物品费用 | 每项 `模板id:数量`；数量必须为大于等于 1 的整数。 |
| `permission` | 空 | 权限槽所需节点 | `PERMISSION` 槽必填；非权限槽填写会导致整份配置失败。 |

槽号与类型绑定，不能自由漂移：

- 1..5 必须是 `NORMAL`；
- 6..7 必须是 `PERMISSION`；
- 8..9 必须是 `POINTS`。

`cost-gold`、`cost-points`、`cost-items` 可以组合；不配置的槽位视为不可解锁。

示例：

```yaml
main-capacity: 36
bag-tag: "customrpg:bag"
max-bag-capacity: 54
claim-command: true

slots:
  1:
    type: NORMAL
    cost-gold: 2000
    cost-points: 100
    cost-items: ["bag_slot_token:1"]
  6:
    type: PERMISSION
    permission: "customrpg.storage.vip1"
    cost-gold: 0
  8:
    type: POINTS
    cost-points: 300
```

### 背包容量

- 背包槽本身不带格子；里面放入的背包模板必须有 `bag-capacity`。
- `bag-capacity` 必须是 9..54 且为 9 的倍数，不能写死成 9/18/27/36。
- 一个槽位已解锁但没有背包时，可用格数为 0。
- 读取玩家 `.dat` 时，背包画像非法、缺少 `bag-capacity`、超过 `max-bag-capacity` 或不再被识别为背包，整套背包槽会按 `LOCKED` 读入；该槽原有格子被标为 orphan，随后 `heal()` 转入本地 `claimbox.log` 并从 `.dat` 清除。原槽状态与背包本体都不会保留，不能继续从原槽取出。

## 交互与状态规则

- 主仓 `slot 0` 天然解锁，默认 36 格；超过 45 格才分页。
- 每页显示 45 个格子（5 行 × 9 列），主仓 36 格与 54 格背包最后一页的剩余格数按实际容量显示。
- 存入优先当前浏览槽，其次主仓，再其他可用背包槽。
- 45 格以上的背包翻到第二页时，只读写当前页对应的格子。
- 主仓/背包槽支持：直接点击背包物品、Shift 点击、主手存入、全部存入。
- RPG 菜单时钟 `customrpg:rpg_menu_clock` 是受保护物品，不能存入仓库。
- 垃圾箱固定 36 格；关闭垃圾箱时物品退回背包，放不下进 `claimbox.log`。
- 点击“清空垃圾箱”会永久销毁当前垃圾箱内的物品，和关闭界面自动退回不同。
- 关闭服务器或停用插件时，若仍有打开的垃圾箱，会把物品转入待领取箱，避免留在临时界面。

### 解锁与补偿

1. 检查槽位类型、费用和权限。
2. 依次扣除金币、点券和物品；后续步骤失败会回滚已扣部分。
3. 完成槽位解锁并落盘。
4. 若落盘失败，先回滚槽位，再退款/退道具。补偿进度由内存中的 `UnlockCompensation` 去重，不在磁盘持久化；重启后这份进度会丢失。退款是异步提交，提交后的失败只写 SEVERE 日志，因此不能承诺绝不重复退款，失败项应人工核对流水后再处理。

## 数据与持久化

### 玩家文件

| 路径 | 内容 |
|---|---|
| `plugins/CustomRPG-Storage/playerdata/<uuid>.dat` | 主仓/背包槽物品与背包本体；每个玩家一个文件。 |

文件格式：

```text
# customrpg-storage v1
S|slot|unlocked|capacity|bagUid|bagBlobBase64
I|slot|cellIndex|itemUid|itemBlobBase64
```

- `S` 行描述背包槽：是否解锁、容量、背包 UUID 和序列化背包本体。
- `I` 行描述某一格物品；`slot=0` 是主仓，1..9 是背包槽。
- 写入使用临时文件、`fsync` 和原子替换；玩家文件损坏会备份为 `<uuid>.dat.corrupt`（重名时追加时间戳），按空仓启动并记 SEVERE。
- 缺少表头时按 v1 兼容读取；单行损坏会跳过并 WARN。

### 仓库辅助队列

| 文件 | 内容 | 保留/处理 |
|---|---|---|
| `plugins/CustomRPG-Storage/journal.log` | 存取托管三步记录 `PENDING` / `DONE` / `CANCELLED` | 启动和玩家登录时对账；PENDING 不盲目重复投递。 |
| `plugins/CustomRPG-Storage/claimbox.log` | 仓库侧待领取物品 | `/crpg storage claim` 或 `/crpg claim` 领取。 |
| `plugins/CustomRPG-Storage/claimbox.done.log` | 已领取留痕 | 约 7 天后清理；只删留痕，不动未领取物品。 |

### 已登记迁移表（运行期仍以文件为主）

| 表 | 迁移版本 | 状态 |
|---|---:|---|
| `crpg_storage_slots` | `500` | 建表迁移已登记；当前插件运行时实际落盘仍是 `playerdata/<uuid>.dat`。 |
| `crpg_storage_items` | `501` | 建表迁移已登记；当前插件运行时实际落盘仍是 `playerdata/<uuid>.dat`。 |

核心没有向增补插件开放数据库连接，因此不要把这两张表当成当前权威数据源；数据库不可用导致迁移未完成属于预期日志。

### 容量变更保护

- `main-capacity` 调小或背包 `bag-capacity` 改小后，超出新容量的格子不会被删除。
- 超出容量的物品会先写入 `claimbox.log`，再从仓库文件清除；中途失败会保留原仓库并记 SEVERE。
- 权限过期不会立即清空槽内物品；只禁止继续存入，并要求取空后才能取下背包。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| `CustomRPG-Core` 物品/背包 | 解析物品模板、背包装备识别、`bag-capacity` 校验和待领取箱序列化。 |
| `CustomRPG-Core` 经济 | 解锁槽位时调用 `EconomyService` 扣金币/点券；失败按补偿顺序回滚。 |
| `CustomRPG-Core` 菜单 | 提供统一界面容器与分页、点击路由。 |
| 权限检查 | VIP 槽直接调用 Bukkit/玩家 `Player#hasPermission("customrpg.storage.vip1/vip2")` 实时判断；LuckPerms 可作为 Bukkit 权限后端，但不是 Core `PermissionService` 调用。 |
| 运维入口 | 仓库侧“待领取/未完成托管”由本插件日志维护，不等同于 Core 的公共待领取箱。 |

## 运维与排错

- 重载：修改 `storage.yml` 后执行 `/crpg admin reload`。非法配置整份拒绝，继续使用旧配置；启动期非法则插件直接停用。`claim-command` 不在重载时生效，切换后应重启服务器。
- 查看状态：`/crpg storage info` 显示主仓/总容量、已解锁槽数、已装背包与待领取数量。
- 启动对账：插件启动异步对账所有未完成托管；玩家登录时按 UUID 对账并做容量自检。
- 日志关键字：`[storage]`、`IO 线程任务失败`、`仓库文件不可用且备份失败`、`待领取箱序列化失败`、`超出容量的物品`、`补偿未完成（需人工处理）`、`核心服务 60 秒内未就绪`。
- 玩家看不到仓库：先确认 `customrpg.storage`，再查 Core 物品/菜单服务是否就绪。
- 背包放入失败：确认 Core `BagProfileService` 已就绪、物品被背包画像识别为背包、模板有合法 `bag-capacity`，且槽位已先解锁；`bag-tag` 只影响提示文本。
- 物品从仓库消失：先查 `claimbox.log`、`journal.log` 和 `.dat.corrupt`；容量调小后的溢出物品通常已进入待领取箱。
- 不要手工删除 `journal.log` 中的 PENDING 行；先确认仓库文件与玩家背包是否已有同一 `itemUid`，再按对账逻辑处理。
- 关闭 VIP 权限后玩家仍能看到物品是预期设计；此时只能取出，不能继续存入。
- 插件关闭时出现“在途锁数量”日志只表示统计到未释放操作；应结合是否为关服瞬间正常中断判断。

## 相关页面

- [[玩家命令|玩家命令]]
- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[经济与流通|经济与流通]]
