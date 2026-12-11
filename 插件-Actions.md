# 动作与连招（Actions）插件

> 插件名 `CustomRPG-Actions`，类型为战斗玩法增补插件。它把武器类型、攻击动作、连招编排、技能书解锁和命中几何放在一起，实际伤害仍交给 Core 的九阶段管线逐目标结算。

## 职责

- 从 `combo.yml` 读取五类近战武器的动作原型（archetype）和默认循环。
- 从 `actions/*.yml` 读取动作定义：前摇、后摇、精力消耗、命中形状、攻击距离、目标数、动作倍率、破甲、流血、击飞与减速。
- 提供 54 格连招编排界面和 `/crpg combo` 命令，让玩家在武器允许的动作池内编排 2–7 段连招。
- 维护“当前连招槽位”、超时归零、重复动作惩罚和末击倍率；动作执行期间阻止编辑/重置。
- 通过动作技能书永久解锁带 `unlock-required: true` 的动作，并把解锁记录按 UUID 保存到插件目录。
- 把动作命中交给 Core 的伤害管线，每个目标独立结算；本插件不维护经济账本，也不另算一套伤害公式。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | `CustomRPG-Core` | 缺失时 Bukkit 不会启用本插件；动作伤害、物品模板、菜单和命令注册都依赖 Core。 |
| 软依赖 | `BetterModel` | 仅影响模型动画；缺失时动作仍可执行，表现层回退/省略，不会因为动画 API 不存在而阻断战斗。 |
| 加载顺序 | 在 `CustomRPG-Core` 之后 | 插件通过 Core 的命令注册表、物品服务和伤害 API 接入。 |
| 动作文件失败 | 整份拒绝并保留上一份 | 任一 `actions/*.yml` 出现缺失必填、类型错或越界时，本次装载失败，不带着半份动作运行。 |
| `combo.yml` 失败 | 整份拒绝并保留上一份 | 原型、默认连招或允许池不合法时拒绝本次配置。 |
| 无 BetterModel | 动作仍可用 | 只失去动画模型；日志会提示软依赖/动画不可用。 |

## 命令

所有命令都挂在 Core 主命令 `/crpg` 下，Bukkit 层没有额外的独立命令别名。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpg combo` | 打开主手武器的可视化连招编排界面；等价于 `edit`。 | `customrpg.combo.edit` |
| `/crpg combo edit` | 打开编排界面。 | `customrpg.combo.edit` |
| `/crpg combo gui` | 打开编排界面，`edit` 的同义入口。 | `customrpg.combo.edit` |
| `/crpg combo menu` | 打开编排界面，`edit` 的同义入口。 | `customrpg.combo.edit` |
| `/crpg combo info` | 查看主手武器类型、当前循环、默认循环、已解锁/待解锁动作和规则。 | `customrpg.combo.edit` |
| `/crpg combo view` | `info` 的同义入口。 | `customrpg.combo.edit` |
| `/crpg combo set <动作1> <动作2> [...]` | 直接设置主手武器循环；段数必须在 2–该武器 `combo-slots` 之间。 | `customrpg.combo.edit` |
| `/crpg combo reset` | 恢复主手武器默认循环。 | `customrpg.combo.edit` |
| `/crpg combo default` | `reset` 的同义入口。 | `customrpg.combo.edit` |
| `/crpg combo list [武器类型]` | 按武器大类列出动作模组；控制台也可执行。 | `customrpg.combo.edit` |
| `/crpg combo unlock <在线玩家> <动作ID>` | 给玩家永久解锁一个动作；内部再次检查管理员节点。 | `customrpg.combo.edit` + `customrpg.admin` |
| `/crpg combo lock <在线玩家> <动作ID>` | 收回玩家的动作解锁；内部再次检查管理员节点。 | `customrpg.combo.edit` + `customrpg.admin` |

`set`、`reset`、编排界面和 `info` 都要求主手持有**单把 RPG 武器**；玩家死亡或当前动作尚未收势时不能编辑循环。`unlock/lock` 只接受在线玩家，动作 ID 必须存在于动作目录。

五个合法武器类型参数是 `one_hand_sword`、`greatsword`、`warhammer`、`scythe`、`dagger`；动作 ID 不能用另一个武器类型的招式混装。

## 权限节点

本插件 `plugin.yml` **没有自己的 `permissions` 段**，因此不存在由 Actions 注册的父节点/children。命令实际使用 Core 已注册的节点：

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.combo.edit` | `true` | 编辑自己武器的连招编排。 | 所有玩家侧 `combo` 命令的根权限；由 Core `plugin.yml` 定义。 |
| `customrpg.admin` | `op` | 管理员总节点。 | `unlock/lock` 在通过根命令后还要检查它；由 Core `plugin.yml` 定义。 |

如果给玩家只授予了 `customrpg.admin`，但没有 `customrpg.combo.edit`，他仍无法从 `/crpg combo` 进入；反之只给 `customrpg.combo.edit` 也无法执行 `unlock/lock`。

## 配置

配置目录是 `plugins/CustomRPG-Actions/`：

| 文件 | 作用 |
|---|---|
| `combo.yml` | 五类武器的动作原型、默认连招、连招段数、窗口、重复惩罚、终结倍率。 |
| `actions/greatsword.yml` | 旧样例动作：`gs_slash`、`gs_smash`、`gs_thrust`。 |
| `actions/greatsword_pack.yml` | 双手剑专属动作：`gs_wide_sweep`、`gs_heavy_cleave`、`gs_sunder_thrust`、`gs_tempest_whirl`（技能书）。 |
| `actions/warhammer.yml` | 双手锤动作：`wh_crushing_swing`、`wh_earth_slam`、`wh_meteor_smash`、`wh_seismic_breaker`（技能书）。 |
| `actions/scythe.yml` | 大镰动作：`scythe_reap`、`scythe_crescent`、`scythe_vortex`、`scythe_soul_harvest`（技能书）。 |
| `actions/dagger.yml` | 匕首动作：`dagger_quick_stab`、`dagger_cross_cut`、`dagger_shadow_rend`、`dagger_phantom_dance`（技能书）。 |
| `actions/one_hand_sword.yml` | 单手剑动作：`basic_thrust`、`basic_cleave`、`basic_spin`、`sword_iai_flash`（技能书）。 |

### `combo.yml`

顶层有两个段：`defaults` 和 `archetypes`。

| 键 | 默认值 | 作用 | 取值/校验 |
|---|---|---|---|
| `defaults.player-model` | `crpg_combat` | 未匹配到原型时的模型 ID。 | 字符串。 |
| `defaults.combo-slots` | `4` | 默认最大连招段数。 | 代码范围 `2–7`。 |
| `defaults.combo-timeout-ticks` | `45` | 默认连招窗口。 | 必须大于 0。 |
| `defaults.repeat-penalty` | `0.15` | 默认重复动作后摇延长比例。 | 非负有限数。 |
| `defaults.finisher-multiplier` | `1.05` | 默认末击倍率。 | 必须 ≥ 1.0。 |
| `archetypes.<id>.weapon-category` | 必填 | 动作池对应的武器类型。 | 必须是五类武器之一。 |
| `archetypes.<id>.match-id-contains` | 见下表 | 模板 ID 包含哪些片段时匹配本原型。 | 字符串列表，优先级由加载/匹配逻辑决定。 |
| `archetypes.<id>.match-tags` | 见下表 | 物品标签匹配。 | 字符串列表。 |
| `archetypes.<id>.player-model` | `crpg_combat` | 该武器使用的模型。 | 字符串。 |
| `archetypes.<id>.combo-slots` | 见下表 | 该武器最大连招段数。 | `2–7`。 |
| `archetypes.<id>.combo-timeout-ticks` | 见下表 | 该武器连招窗口。 | 大于 0。 |
| `archetypes.<id>.repeat-penalty` | 见下表 | 重复动作的额外后摇比例。 | 非负。 |
| `archetypes.<id>.finisher-multiplier` | `1.05` | 该武器末击倍率。 | ≥ 1.0。 |
| `archetypes.<id>.default-combo` | 见下表 | 默认三段/五段循环。 | 长度 2 到 `combo-slots`，且每项必须在允许池。 |
| `archetypes.<id>.allowed-actions` | 见下表 | 本武器可装配的动作 ID。 | 必须包含默认循环；动作必须属于本类。 |

随包五类原型：

| 原型 | `combo-slots` | `timeout-ticks` | `repeat-penalty` | 默认循环 |
|---|---:|---:|---:|---|
| `greatsword` | 4 | 55 | 0.20 | `gs_wide_sweep → gs_heavy_cleave → gs_sunder_thrust` |
| `warhammer` | 4 | 60 | 0.22 | `wh_crushing_swing → wh_earth_slam → wh_meteor_smash` |
| `scythe` | 4 | 50 | 0.16 | `scythe_reap → scythe_crescent → scythe_vortex` |
| `dagger` | 5 | 36 | 0.12 | `dagger_quick_stab → dagger_cross_cut → dagger_shadow_rend` |
| `one_hand_sword` | 4 | 45 | 0.15 | `basic_thrust → basic_cleave → basic_spin` |

代码允许的最小连招段数是 2，因此 `set` 的合法范围是 `2–combo-slots`。随包默认循环长度为 3；运维新增动作时仍应保证至少有 2 个可用动作，并尽量保留预览/说明里的三段循环。

匹配片段示例：双手剑 `greatsword/claymore/heavy_sword/broadsword`，双手锤 `warhammer/hammer/mace/maul/earthshaker`，大镰 `scythe/reaper/sickle`，匕首 `dagger/dirk/knife/stiletto/kunai`，单手剑 `sword/blade/katana/saber/rapier/axe`。物品模板的 `weapon-category` 仍是最终归属，`match-id-contains`/`match-tags` 只用于同类原型之间选择。

### `actions/*.yml`

每个动作文件顶层是 `actions:` 映射；键是动作 ID，值是该动作定义。当前随包共 6 个动作文件、23 个动作。

| 字段 | 作用 | 取值/校验 |
|---|---|---|
| `display-name` | 动作显示名。 | 字符串；建议含颜色代码。 |
| `animation-id` | 动画/模型动作 ID。 | 字符串；无 BetterModel 时仅影响表现。 |
| `kind` | 动作类别。 | 样例使用 `SLASH`、`SMASH`、`THRUST`。 |
| `windup-ticks` | 前摇长度。 | `0–72000` tick。 |
| `recovery-ticks` | 后摇长度。 | `0–72000` tick。 |
| `true-damage` | 附加真实伤害。 | 非负；只是额外真伤，普通伤害仍走管线。 |
| `energy-cost` | 精力消耗。 | 非负。 |
| `hit-shape` | 命中几何。 | `CONE`、`LINE`、`CIRCLE` 等动作解析器支持形状。 |
| `reach` | 命中距离。 | 大于 0。 |
| `arc-degrees` | 扇形角度。 | `0–360`；`CONE` 时必须大于 0。 |
| `line-width` | 直线命中宽度。 | 大于等于 0；`LINE` 时必须大于 0。 |
| `max-targets` | 最多命中目标数。 | ≥ 1。 |
| `motion-multiplier` | 位移/动作倍率。 | 非负。 |
| `strength-bonus` | 动作伤害强度倍率。 | 非负。 |
| `flat-penetration` | 固定穿透加成。 | 非负。 |
| `blunt-ratio` | 钝击比例。 | `0–1`；未写时 `SMASH` 默认 0.5，其他类别默认 0。 |
| `bleed-stacks` | 附加流血层数。 | ≥ 0。 |
| `cc-launch-y` | 垂直击飞力度。 | 数字。 |
| `cc-slow-ticks` | 减速持续 tick。 | `0–72000`。 |
| `immune-tags` | 对该动作免疫的标签。 | 字符串列表。 |
| `weapon-category` | 动作所属武器类型。 | 必须与 `combo.yml` 原型一致。 |
| `unlock-required` | 是否必须用技能书解锁。 | 布尔值；默认未写为 `false`。 |

动作 ID 必须为 1–64 个字符，只允许小写字母、数字、下划线和连字符。`damage-type` 与旧字段 `stamina-cost` 已被明确拒绝，不要照旧版设计文档继续写；精力统一使用 `energy-cost`。

任一动作缺必填值、字段类型不匹配、越界、`CONE` 缺角度、`LINE` 缺宽度或引用不存在的动作池，都会让本次动作装载失败并保留上一份生效配置。未知的旧字段不要期待静默忽略。

### 技能书扩展

动作技能书本身是 Core 的物品模板，通常为 `CONSUMABLE`，在模板顶层写：

```yaml
unlock-action: gs_tempest_whirl
```

右键使用后消耗 1 本并永久解锁对应动作；仍受物品的 `use-tier` 使用门槛限制。动作必须存在且 `unlock-required: true`，否则不是可解锁技能书。

## 数据与持久化

| 数据 | 存储位置/方式 |
|---|---|
| 玩家已解锁动作 | `plugins/CustomRPG-Actions/unlocks/<uuid>.yml`，内容形如 `unlocked: [动作ID]`；文件采用原子替换。 |
| 单把武器的自定义连招 | 物品 PDC，命名空间 `customrpg_actions`，键 `custom_combo`。循环跟随该物品实例，不会自动同步到另一把武器。 |
| 连招 Lore 标记 | 显示行带 `customrpg:combo` 标记；Core 重渲染 Lore 时需要保留/重建该标记。 |
| 运行中招式状态 | `CastMachine`、`ComboTracker`、解锁缓存等内存状态；退出/重登后以物品 PDC 与解锁文件恢复。 |
| 数据库 | 本插件没有独立数据库表；不直接写 Core 的经济或结算表。 |

多个玩家共享同一个动作定义，但每个 UUID 一份解锁文件；同一个 UUID 的多把武器可各自保存不同循环。

## 与其他插件/API 的交互

| 对象 | 交互 |
|---|---|
| Core `ItemService` | 读取主手物品模板、`weapon-category`、`combo-slots`、`combo-timeout-ticks`、`repeat-penalty`、`finisher-multiplier` 和 Lore；把循环写回物品 PDC。 |
| Core `CombatService` / 伤害管线 | 动作只负责选择目标、几何、倍率和附加效果；每个命中目标独立进入九阶段伤害管线。 |
| Core `VitalService` | 动作消耗精力、造成流血/减速/击飞等状态时使用 Core 的生命与状态服务。 |
| Core `MenuApi` | 编排界面和技能书/动作详情菜单走统一菜单框架。 |
| `BetterModel` | 读取动画模型；软依赖缺失时动作逻辑继续，仅动画表现降级。 |
| 物品模板 | 技能书通过扩展键 `unlock-action` 与动作目录关联；武器通过 `weapon-category` 归属原型。 |

## 运维与排错

- **重载**：执行 `/crpg admin reload`；重载后检查 `combo.yml` 和全部 `actions/*.yml` 是否成功装载。失败时保留上一份配置，不要反复点击重载覆盖错误信息。
- **常见错误：动作不属于武器**：检查物品模板的 `weapon-category`、`combo.yml` 的 `archetypes.*.allowed-actions` 与 `actions/*.yml` 的 `weapon-category` 三者是否一致。
- **常见错误：连招段数不合法**：`set` 命令段数必须在 2 到该武器 `combo-slots`；随包默认循环需要至少 3 段。
- **常见错误：技能书无法解锁**：确认模板是可使用的消耗品、写了 `unlock-action`、动作存在且 `unlock-required: true`，并检查玩家的 `use-tier`/物品使用门槛。
- **动作能打但没有动画**：这是 `BetterModel` 缺失或模型 ID 不存在的表现问题；先看日志和软依赖状态，不要把动作配置改坏。
- **玩家自定义循环消失**：检查物品是否被复制/替换、PDC 键 `customrpg_actions:custom_combo` 是否随物品保留，以及 Lore 标记 `customrpg:combo` 是否被其他重渲染流程清掉。
- **日志关键字**：`CustomRPG-Actions`、`combo.yml`、`actions/`、`ActionCatalogue`、`ComboConfig`、`BetterModel`、`custom_combo`。

## 相关页面

- [[模块总览|模块总览]]
- [[战斗与成长|战斗与成长]]
- [[装备与制作|装备与制作]]
- [[玩家命令|玩家命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
