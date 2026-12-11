# CustomRPG Wiki

> 把 RPG 的深度，藏进每一次自然操作。

**运行环境**：Paper 26.3 · Java 25  
**工程规模**：1 个权威 Core + 16 个可插拔玩法增补，共 17 个 CustomRPG 插件  
**正式服基线**：32 个插件、CustomRPG 17/17 已部署并加载、17:16 终检 TPS `20.1/20.1/20.1`

CustomRPG 不是一组各自记账的插件拼盘，而是一套有统一底座、可以按需装配的 RPG 系统。Core 负责属性、生命、伤害、物品、结算与审计；玩法模块只通过公开 API 调用 Core，不复制核心账本。

## 快速导航

| 我是… | 从这里开始 |
|---|---|
| 服主 / 运维 | [[安装与部署\|快速开始]] → [[配置参考]] → [[安全与运维]] |
| 玩家 | [[玩家命令]] → [[战斗与成长]] → [[装备与制作]] |
| 管理员 | [[管理员命令]] → [[权限参考]] → [[配置参考]] |
| 插件开发者 | [[模块总览]] → [[开发者指南]] → [[配置参考]] |
| 遇到问题 | [[常见问题]] |

> 想直接查某个插件的完整命令、权限和配置？打开 **[[插件文档|插件文档]]**，17 个插件各有一页。

> 想核对正式服到底装了哪些模块？打开 **[[正式服状态]]**，查看 17/17 部署清单、SHA256 核对、QA 清理与启动证据。

## 核心设计

- **单一权威 Core**：属性、等级、生命/状态、九阶段伤害、物品实例、结算中心、菜单框架、审计与跨模块 API 都在 `CustomRPG-Core`。
- **玩法解耦**：Actions、Sanity、HUD、Craft、Economy、Redeem、Storage、Trade、Market、Shop、Lottery、Dungeon、Quest、Talents、Prestige、Security 各自独立装配。
- **钱物只走结算**：交易、拍卖、商店、抽奖、兑换与奖励统一经 Core 结算，减少模块间的状态漂移。
- **配置驱动**：武器、技能、套装、商店、任务、副本与站台以 YAML 为主，内容迭代优先改数据。
- **软依赖降级**：CraftEngine、MythicMobs、WorldGuard、PlaceholderAPI、LuckPerms、Vault、PacketEvents、BetterModel 缺失时对应能力关闭并记录一次警告，不阻塞启动。
- **安全例外**：`CustomRPG-Security` 不依赖 Core，使用 `load: STARTUP` 独立审查第三方插件。

## 模块一览

| 模块 | 一句话职责 |
|---|---|
| [[Core 插件\|插件-Core]] | 权威底座：属性、等级、生命、战斗、物品、结算、菜单、审计 |
| [[Actions 插件\|插件-Actions]] | 武器动作、连招、前摇后摇、命中几何与多目标 |
| [[Sanity 插件\|插件-Sanity]] | 理智、1d20 检定、崩溃状态与美德预设 |
| [[HUD 插件\|插件-HUD]] | 完整/精简角色面板、资源阈值、状态与钱包显示 |
| [[Craft 插件\|插件-Craft]] | 制作、升阶、镶嵌、打孔、5 合 1、分解、火候站台与委托 |
| [[Talents 插件\|插件-Talents]] | 五类武器树状天赋、共享点数、路线互斥与全局洗点 |
| [[Prestige 插件\|插件-Prestige]] | 头衔、零散成就、十阶成就与角色阶级 |
| [[Economy 插件\|插件-Economy]] | 金币/点券、转账、流水、排行与 Vault 桥接 |
| [[Redeem 插件\|插件-Redeem]] | 兑换码、批次、核销与重复使用防护 |
| [[Storage 插件\|插件-Storage]] | 36 格主仓、9 个背包槽、垃圾箱与待领取箱 |
| [[Trade 插件\|插件-Trade]] | 面对面交易、快捷请求、免打扰、税费与收据 |
| [[Market 插件\|插件-Market]] | 交易行、一口价、拍卖、收购单与资金托管 |
| [[Shop 插件\|插件-Shop]] | 商店总览、分档购买、点券商城与 NPC 商店 |
| [[Lottery 插件\|插件-Lottery]] | 多奖池、权重、保底、每日限额与概率公开 |
| [[Dungeon 插件\|插件-Dungeon]] | 副本定义、组队、计时、战报与区域联动 |
| [[Quest 插件\|插件-Quest]] | 主线/支线/每日、NPC 对话、前置流程与 L 键成就页 |
| [[Security 插件\|插件-Security]] | 启动期第三方插件审查与运行期背包快照 |

## 当前状态

| 项 | 当前值 |
|---|---|
| 服务端 | Paper 26.3 |
| Java | Java 25 |
| 正式服 CustomRPG 插件 | 17 个：1 Core + 16 增补，17/17 已部署并加载 |
| 正式服插件总数 | 32 个：2 Paper + 30 Bukkit（17 CustomRPG + 13 第三方/运维） |
| 源码模块 | 17 个：1 Core + 16 增补（含 Talents、Prestige） |
| 测试基线 | 353 个套件 / 2781 个用例 / 0 失败 / 0 错误 / 6 跳过 |
| 验收基线 | 144 项 / 21 个分组；50 项可自测、94 项需玩家测试 |
| 启动 | 2026-12-11 17:15:59，`Done (22.159s)` |
| 负载 | 17:16 终检 TPS `20.1/20.1/20.1` |
| 稳定性 | 本轮未重复 10 分钟稳定窗；仅完成启动与即时运行态验证 |
| 审计 | `/crpg admin check`：7 个上报方、0 条 |
| 安全扫描 | `BLOCK 0 / WARN 3` |
| QA 测试插件 | `CRPG-Prestige-QA`、`CRPG-Talents-QA` 已移出正式服 |

> 正式服没有未部署的生产模块。`CustomRPG-Shop` 曾因黑市配置类型错误被停用，现已将 `npc_blackmarket.yml` 的 `type` 修正为 `NPC` 并恢复 3 个商店。

## 相关链接

- 仓库主页：<https://github.com/oMoSiKa/customrpg>
- 当前状态快照：[docs/CURRENT_STATE.md](https://github.com/oMoSiKa/customrpg/blob/main/docs/CURRENT_STATE.md)
- 模块与验收映射：[docs/PROJECT_MAP.md](https://github.com/oMoSiKa/customrpg/blob/main/docs/PROJECT_MAP.md)
- 命令与权限原文：[docs/COMMANDS_AND_PERMISSIONS.md](https://github.com/oMoSiKa/customrpg/blob/main/docs/COMMANDS_AND_PERMISSIONS.md)
- 交互验收台：[docs/acceptance.html](https://github.com/oMoSiKa/customrpg/blob/main/docs/acceptance.html)

