# 角色面板（HUD）插件

> 插件名 `CustomRPG-HUD`，类型为界面/读数增补插件。它在侧栏或动作栏显示生命、护盾、精力、理智、等级经验、状态与钱包，并提供伤害飘字回退、面板开关和模式偏好。

## 职责

- 定时刷新玩家 HUD：等级/经验、生命、护盾、精力、理智（安装 Sanity 时）、状态和关键读数。
- 提供 `full`（完整）与 `compact`（精简）两种模式，玩家开关和模式跨重登保存。
- 侧栏被其他插件占用时回退到 ActionBar 显示生命/精力，不让面板静默消失。
- 通过 `PlayerReadoutSource` 读取各模块提供的读数，不直接依赖对方的内部实现。
- 探测 CraftEngine 的伤害飘字/血条缩放开关；开关可用时交给 CraftEngine，避免 HUD 与 CraftEngine 重复显示。
- 向注册了 `customrpg:wallet` 通道的客户端发送钱包快照，供客户端模组绘制金币/点券。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不启用；属性、生命、状态、等级和菜单服务都来自 Core。 |
| 软依赖 | `CraftEngine` | 仅用于探测伤害指示器/血条缩放开关；缺失时使用 HUD 自绘飘字或省略对应表现。 |
| 软依赖 | `CustomRPG-Sanity` | 只有安装且注册了理智读数时才显示理智栏；未安装不影响其余 HUD。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 通过 Core 服务与读数组件接入。 |
| 无独立 YAML | 是 | 本插件不在 `plugins/CustomRPG-HUD/` 生成玩法配置；唯一外部配置键来自 Core `vitals.yml`。 |

## 命令

所有命令挂在 `/crpg` 下。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg hud` | 切换面板开/关；状态会跨重登保存。 | `customrpg.use` |
| `/crpg hud on` | 展开面板。 | `customrpg.use` |
| `/crpg hud off` | 收起面板。 | `customrpg.use` |
| `/crpg hud mode` | 在 `full` 与 `compact` 之间切换，并自动展开。 | `customrpg.use` |
| `/crpg hud mode <full\|compact>` | 明确设置模式并展开。 | `customrpg.use` |
| `/crpg hud full` | 切换到完整模式并展开。 | `customrpg.use` |
| `/crpg hud compact` | 切换到精简模式并展开。 | `customrpg.use` |
| `/crpg hud status` | 查看当前开关、模式和显示渠道（侧栏/动作栏回退）。 | `customrpg.use` |
| `/crpg hud inspect <在线玩家>` | 输出该玩家 HUD 诊断信息。 | `customrpg.admin` |
| `/crpg hud set <在线玩家> <on\|off>` | 管理员显式设置在线玩家的 HUD 开关。 | `customrpg.admin` |

`inspect` 和 `set` 只接受在线玩家；`set` 不会反转当前状态，重复执行同一条命令保持同一结果。

## 权限节点

HUD 的 `plugin.yml` **没有自己的 `permissions` 段**；实际使用 Core 节点：

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.use` | `true` | 使用个人 RPG 面板与 HUD。 | 所有玩家侧 `hud` 命令；由 Core 定义。 |
| `customrpg.admin` | `op` | 管理员总节点。 | `hud inspect` 与 `hud set` 的独立子路径；由 Core 定义。 |

管理员路径刻意不依赖普通玩家节点，因此可给后台/运维单独开放诊断，而不必让其重建 HUD 开关。

## 配置

### 无独立 YAML

HUD **没有** `plugins/CustomRPG-HUD/config.yml`、`hud.yml` 或其他独立配置文件。不要为它创建一套新的配置目录；可调项只有 Core `vitals.yml` 中的心数键，以及代码内固定的刷新/行数参数。

### Core `vitals.yml` 读取项

| 键 | 样例文件状态 | 代码默认值 | 作用/范围 |
|---|---|---:|---|
| `health.hearts-per-layer` | **当前样例没有这一项** | `10` | 侧栏生命分层显示时每层代表的“心数”；合法范围 `1–20`，每层生命值为 `心数 × 2`。 |

如需改变分层，可自行在 Core 的 `vitals.yml` 的 `health:` 段下添加该键；未添加时 HUD 使用代码默认 10。它不是 HUD 私有 YAML，修改后仍由 Core 配置重载流程处理。

### 代码内运行参数

下列值不是 YAML 配置，不能通过编辑文件修改；它们用于诊断“为什么显示间隔/行数是这样”。

| 参数 | 值 | 说明 |
|---|---:|---|
| 刷新间隔 | 10 tick（0.5 秒） | HUD ticker 的刷新节拍。 |
| 侧栏最大行数 | 15 行 | 超过时按优先级裁剪。 |
| 完整模式状态行上限 | 5 条 | 状态列表过长时截断。 |
| 精简模式状态行上限 | 3 条 | 保留最关键的少量状态。 |
| 自绘伤害数字上限 | 256 个 | CraftEngine 飘字回退时的 `TextDisplay` 上限。 |
| 自绘伤害数字寿命 | 约 15 tick | 仅用于回退路径。 |

### CraftEngine 探测

HUD 只读取/探测下列 CraftEngine 开关；这些键属于 CraftEngine 配置，不是 HUD YAML：

| 探测项 | 行为 |
|---|---|
| `damage-indicator.enable` | 开启时交给 CraftEngine 显示伤害数字，HUD 不重复生成。 |
| `attribute.health-scaling.enable` | 血条/生命缩放的主路径。 |
| 旧路径 `health-scaling.enable` | 主路径读不到时回退。 |
| `attribute.enable` | 仅用于诊断，不作为 HUD 开关。 |

CraftEngine 不存在或开关读不到时，HUD 使用自绘 `TextDisplay`，最多 256 个、约 15 tick 生命周期；这是显式回退，不代表 CraftEngine 已安装就一定有飘字。

## 数据与持久化

| 数据 | 存储位置/方式 |
|---|---|
| 首次/无 PDC 的默认值 | 面板默认开启，模式默认 `full`。 |
| HUD 是否展开 | 玩家 PDC 键 `hud_enabled`，BYTE；实际命名空间由 Bukkit 按插件名生成。 |
| HUD 模式 | 玩家 PDC 键 `hud_mode`，STRING，值为 `full` 或 `compact`。 |
| 当前侧栏/动作栏状态 | `HudTicker` 内存状态；不写数据库。 |
| 玩家状态/属性读数 | 每次刷新从 Core 的 `StatService`、`VitalService`、`StatusService`、`LevelService` 和已注册 `PlayerReadoutSource` 读取。 |
| 钱包快照 | 从 Core 经济服务读取，按需通过插件消息发送；不在 HUD 内另建余额账本。 |
| 数据库表 | 无。HUD 不建表、不直接写经济表。 |

PDC 命名空间不要硬写为 `customrpg:hud_enabled`；Bukkit 会根据插件名生成实际命名空间，运维/开发应使用“键名”定位。

## 与其他插件/API 的交互

### 读数源

- `PlayerReadoutSource`：HUD 通过统一注册表读取 `sanity`、`will_cooldown` 等键；Sanity 未安装或未注册时对应行隐藏，不影响生命/精力/等级。
- Core `LevelService`：等级、当前经验、升级所需经验和经验百分比。
- Core `VitalService`：生命、护盾、精力、战斗标记。
- Core `StatusService`：显示状态列表与状态别名。
- Core `StatService`：需要展示的属性快照。
- Core `EconomyService`：钱包 HUD 的金币/点券余额。

### 钱包通道

客户端需注册插件消息通道 `customrpg:wallet`，HUD 才会发送。固定 18 字节、大端序：

```text
byte  version = 1
long  goldMinor
long  pointsMinor
byte  flags：bit0=goldKnown，bit1=pointsKnown，bit2=visible
```

只有客户端注册通道时才发送；没有客户端模组不会影响服务器 HUD。`goldMinor`/`pointsMinor` 是 0.01 单位的整数，不是带小数的“元”。

### CraftEngine 与 Sanity

- CraftEngine：只负责表现探测；HUD 在其开关开启时让出伤害数字/血条缩放，避免双数字。
- Sanity：只作为理智读数来源；`softdepend` 缺失时理智行降级，HUD 不自行计算理智。

## 运维与排错

- **先看 `/crpg hud status`**：它直接显示开关、模式和当前是否处于 ActionBar 回退。
- **面板不显示**：确认玩家持有 `customrpg.use`，然后用 `/crpg hud on`；如果仍不显示，检查侧栏是否被其他插件占用以及核心日志。
- **侧栏显示但内容陈旧**：执行 `/crpg hud on` 触发即时刷新，或让玩家重登；HUD 的正常刷新间隔是 10 tick。
- **HUD 与 CraftEngine 出现双伤害数字**：检查 CraftEngine `damage-indicator.enable` 是否被 HUD 正确探测；HUD 只在开关开启时让出显示。
- **理智行缺失**：确认 `CustomRPG-Sanity` 已安装且已注册 `sanity` 读数；这不是 `vitals.yml` 的心数键问题。
- **钱包不显示**：确认客户端注册了 `customrpg:wallet`；服务器只在客户端声明通道后发送，且余额值以 minor 整数编码。
- **管理员诊断**：`/crpg hud inspect <在线玩家>` 是首选；它报告开关、模式和显示渠道，不需要翻 NBT。
- **日志关键字**：`[角色面板]`、`CustomRPG-HUD`、`CraftEngine`、`damage-indicator`、`health-scaling`、`customrpg:wallet`。

## 相关页面

- [[模块总览|模块总览]]
- [[战斗与成长|战斗与成长]]
- [[玩家命令|玩家命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[常见问题|常见问题]]
