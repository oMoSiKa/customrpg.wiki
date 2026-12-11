# 安全审查（Security）插件

> 插件名 `CustomRPG-Security`，类型为独立运维/安全插件，一句话定位：在第三方插件启用前后审查“共享末影箱、直接改背包、实现 RPG 背包接口”等风险，并提供运行时快照、审计流和只读 Web 页面。

## 职责

- 在 `onLoad()` 阶段直接扫描 `plugins/*.jar`，不依赖 Bukkit 的插件加载顺序。
- 检查插件元数据、类名和 class 字节码中的类型引用，按 `BLOCK` / `WARN` 分级。
- 对 `BLOCK` 命中执行启动门禁：要求运维通过 JVM 参数、控制台确认或放行文件明确放行。
- 被拒绝的风险插件在 `PluginEnableEvent` 时延迟 1 tick 禁用，形成“启用后立即隔离”。
- 运行期按周期给在线玩家背包拍快照，发现带 RPG PDC 物品被增删时写 WARN 审计。
- 提供只读 Web 页面和 JSON 报告，展示扫描命中、隔离名单和最近审计。

## 依赖与加载

| 项目 | 内容 | 行为 |
|---|---|---|
| 硬依赖 | 无 | `plugin.yml` 没有 `depend`，也不依赖 Core 或 `com.customrpg.api`；核心缺失、损坏或被替换时仍可运行。 |
| 加载顺序 | `load: STARTUP` | 门禁必须早于普通插件启用；扫描和放行判定在 `onLoad()` 完成。 |
| Core 关系 | 刻意隔离 | 不 import Core 内部包，不把“审核心”与“被核心审”绑在一起。 |
| 自身故障 | 告警但不阻断服务器 | 扫描失败按无风险继续并提示人工检查；Web 失败只记日志；审查器不能成为新的单点故障。 |
| 配置缺失 | 尽量使用内置规则 | `rules.block-keywords` 为空回落内置 BLOCK 默认，WARN/白名单同理；配置读写异常使用代码默认。 |
| 无控制台 | 改读放行文件 | Windows 服务、systemd、面板无 pty 时不能阻塞读 stdin，必须用 `allow-unsafe.txt` 或启动参数。 |

## 命令

安全命令不挂在 `/crpg` 下，主命令为 `/crpgsecurity`，别名 `/crpgsec`。命令本身不挂统一 `permission`，而是按子命令分别鉴权，因此只有重扫/快照权限的人仍能进入命令并执行对应动作。

| 命令 | 作用 | 权限 |
|---|---|---|
| `/crpgsecurity` | 无参数等同 `status` | `customrpg.security.admin` |
| `/crpgsecurity status` | 查看扫描摘要、命中清单、放行来源、隔离名单、快照与审计状态 | `customrpg.security.admin` |
| `/crpgsecurity rescan` | 重新读取配置并扫描 `plugins/*.jar`；只更新报告，不隔离已启用插件 | `customrpg.security.rescan` |
| `/crpgsecurity snapshot on` | 开启运行时背包快照并开始建立基线 | `customrpg.security.snapshot` |
| `/crpgsecurity snapshot off` | 关闭快照并丢弃已捕获基线 | `customrpg.security.snapshot` |
| `/crpgsecurity snapshot` | 不带 on/off 时只显示当前开关和周期 | `customrpg.security.snapshot` |

`snapshot on` 后立即生效，但不会修改 `config.yml`；重启后仍以配置文件的 `snapshot.enabled` 为准。

## 权限节点

| 节点 | 默认值 | 说明 | 使用场景/备注 |
|---|---|---|---|
| `customrpg.security.admin` | `op` | 查看安全审查状态与运行时告警 | 最常用；对应 `/crpgsecurity status`。 |
| `customrpg.security.rescan` | `op` | 重新扫描插件目录 | 会产生磁盘 IO；不建议只给所有 OP。 |
| `customrpg.security.snapshot` | `op` | 开关运行时背包快照 | 与查看状态分开，便于只读审计员和操作员分权。 |

三个节点都没有 `children`；命令定义在 `plugin.yml` 中但不设置统一 `permission`，这是为了保留子命令粒度。

## 配置

### `config.yml`

| 键 | 默认值 | 作用 | 取值范围/校验 |
|---|---|---|---|
| `gate.timeout-seconds` | `120` | 交互式门禁等待输入 `yes` 的秒数 | 整数秒；超时按拒绝处理。 |
| `web.enabled` | `true` | 是否启动只读审计页面 | 布尔值。 |
| `web.host` | `127.0.0.1` | Web 绑定地址 | 字符串；为空时才读取旧键 `web.bind`。 |
| `web.bind` | `127.0.0.1` | 旧版绑定地址兼容键 | 仅 `web.host` 为空时使用；非本机地址会额外告警。 |
| `web.port` | `25568` | Web 端口 | 整数；不要与 MC、面板或其他服务冲突。 |
| `web.page-token` | 空串 | 页面访问令牌 | 空表示只允许本机；非空后本机也必须带 `?token=` 或 `X-Crpg-Token`。 |
| `snapshot.enabled` | `true` | 是否在启用时启动运行时快照 | 布尔值；Web/命令开关是运行时状态。 |
| `snapshot.period-seconds` | `60` | 背包快照周期 | 代码最低 5 秒；周期越长越容易错过瞬时变化。 |
| `snapshot.max-players` | `50` | 每周期最多采样多少名在线玩家 | 代码最低 1；按在线列表顺序取前 N 名。 |
| `snapshot.throttle-seconds` | `60` | 同一玩家两次 WARN 的最小间隔 | 整数秒；防止一个插件刷满审计。 |
| `snapshot.native-window-ticks` | `40` | 原版途径抑制窗口 | tick；<=0 或非法回落 40，建议不要超过 200。 |
| `audit.max-bytes` | `8388608` | 单个 `audit.jsonl` 字节上限 | 默认 8 MB；超过后滚动。 |
| `audit.keep-backups` | `3` | 保留多少份轮转备份 | 默认 `audit.jsonl.1` 至 `.3`，最老自动删除。 |
| `rules.block-keywords` | 八项默认关键词 | 命中即进入 BLOCK/启动门禁 | 字符串列表；在插件名、描述、命令、权限元数据中匹配。 |
| `rules.warn-keywords` | 六项默认关键词 | 命中只告警，不拦启动 | 字符串列表；正常插件也常用这些词。 |
| `rules.whitelist` | 随包白名单 | 插件名精确匹配，跳过静态审查 | 字符串列表；不是按 jar 文件名或前缀匹配。 |

默认规则原文：

```yaml
rules:
  block-keywords:
    - sharedenderchest
    - enderchestshare
    - sharedender
    - sharedchest
    - chestshare
    - itemmail
    - itemtransfer
    - crossserverchest
  warn-keywords:
    - enderchest
    - trade
    - auction
    - exchange
    - mail
    - market
  whitelist:
    - CustomRPG-Core
    - CustomRPG-Security
    - CustomRPG-Sanity
    - CustomRPG-Combat
    - CustomRPG-Craft
    - CustomRPG-Economy
    - CustomRPG-Storage
    - CustomRPG-Trade
    - CustomRPG-Market
    - CustomRPG-Shop
    - CustomRPG-Lottery
    - CustomRPG-Dungeon
    - CustomRPG-Quest
    - CustomRPG-HUD
    - CustomRPG-Actions
    - CustomRPG-Redeem
    - LuckPerms
    - Vault
    - PlaceholderAPI
    - WorldGuard
    - MythicMobs
    - CraftEngine
    - packetevents
    - spark
    - bStats
```

如果 `rules.block-keywords`、`rules.warn-keywords` 或 `rules.whitelist` 为空，插件会分别退回内置默认，而不是变成“什么都不拦”。内置白名单比随包白名单更短，因此运维应保留完整配置。

### 启动扫描与证据口径

扫描直接遍历 `plugins/*.jar`，读取 `plugin.yml` 或 `paper-plugin.yml` 的 `name`、`description`、`commands`、`permissions`，以及 `.class` 名称和 class 文件头部常量池。为控制启动成本，单个 jar 最多处理 8000 个 class，每个 class 只读前 96 KB。

命中规则：

| 规则 | 级别 | 说明 |
|---|---|---|
| 元数据关键词 | BLOCK / WARN | 在插件名、描述、命令名、权限名中匹配 `rules.block-keywords` / `rules.warn-keywords`。 |
| 类名组合 | BLOCK | 任意 class 名含 `enderchest`，且任意 class 名含 `share`。 |
| 实现 RPG 背包接口 | BLOCK | class 字节码引用 `com/customrpg/api/RpgInventoryHolder`。 |
| 直接写背包 | WARN | 同一 class 同时引用 `org/bukkit/inventory/Inventory` 与 `addItem`。 |
| 白名单 | 跳过 | 插件名精确命中 `rules.whitelist` 后直接跳过该 jar 的静态审查。 |

扫描结果是启发式证据，不是“恶意证明”。类名/关键词可能误伤，必须结合插件来源、功能和源码复核。

### 启动门禁

只有存在 BLOCK 命中时才进入门禁。放行顺序：

1. JVM 参数 `-Dcustomrpg.security.allow=插件名1,插件名2`；必须覆盖全部 BLOCK 插件。
2. 如果能获得交互式控制台，打印风险清单并等待输入 `yes`；其他输入、读取失败或 `gate.timeout-seconds` 超时都拒绝。
3. 没有可交互控制台时，读取 `plugins/CustomRPG-Security/allow-unsafe.txt`；每行一个插件名，空行和 `#` 开头注释忽略，必须覆盖全部 BLOCK 插件。

补充：

- Paper 的 console 会先接管 stdin，实际部署中控制台读不到输入很常见；生产环境优先用 JVM 参数或放行文件。
- `-Dcustomrpg.security.forceInteractive=true` 可强制走交互式分支，但不解决 stdin 被接管的问题。
- 放行文件不存在、读取失败、只覆盖部分风险插件，都会拒绝并隔离。
- 拒绝不会关闭服务器；Bukkit 没有“阻止某个插件启用”的可靠 API，本插件采用“启用后立即禁用”的最强可行处置。

### 隔离边界

- 监听 `PluginEnableEvent`，对风险插件延迟 1 tick 调用 `disablePlugin`。
- 风险插件的 `onEnable()` 已经运行过一次，可能已经注册监听器、创建文件或改过数据；禁用不能回滚这些副作用。
- `/crpgsecurity rescan` 只更新报告，不会隔离已启用插件。运行中突然禁用别人的监听器更危险；要处置请重启，让门禁重新生效。
- 隔离只针对静态 BLOCK 名单，不针对 WARN；WARN 插件继续运行并留下审计。

### 运行时背包快照

快照不是交易监听器，而是周期对比背包内容：

| 变化 | 判定 |
|---|---|
| 带 `customrpg-core` 或 `customrpg` PDC 的 RPG 物品被增删 | `WARN` + 审计。 |
| 普通物品变化且落在原版途径窗口内 | 不记录。 |
| 普通物品变化但没有窗口标记 | 只写 FINE，不进入审计。 |

原版窗口覆盖拾取、丢弃、吃/喝、钓鱼、合成、熔炉、村民交易、原版容器点击/拖动、关闭界面、耐久变化、工具破碎、死亡等常见路径；窗口默认 40 tick，写错或 <=0 回落 40。

限制：

- 同一玩家在 `throttle-seconds` 内最多写一条 WARN；写 WARN 后会重设该玩家的基线。
- 只采样前 `max-players` 名在线玩家，不保证覆盖所有人。
- 不做自动回滚，只发现和留证；也没有足够信息把变化精确归因到某个插件。
- 白名单只跳过静态扫描，不豁免运行时背包快照。

### 只读 Web 页面

Web 使用 JDK 自带 `HttpServer`，只提供：

- `GET /`：HTML 审计页。
- `GET /api/report.json`：扫描与隔离报告 JSON。

方法不是 GET 时返回 405；没有写操作接口。鉴权矩阵：

| `web.page-token` | 来源 | 凭证 | 结果 |
|---|---|---|---|
| 已配置 | 本机或远程 | `?token=` 或 `X-Crpg-Token` 匹配 | 放行 |
| 已配置 | 本机或远程 | 缺失或不匹配 | 401 |
| 未配置 | 本机 loopback | 不需要 | 放行 |
| 未配置 | 远程 | 不需要 | 403 |

默认只绑 `127.0.0.1`。改成 `0.0.0.0` 时如果没有 token，远程仍会被 403，但端口本身会对外开放；推荐同时设置长随机 token，并放在反向代理/防火墙之后。旧配置 `web.bind` 只有在 `web.host` 为空时才使用，非本机地址会额外告警。

## 数据与持久化

本插件不写数据库表，也没有玩家进度；数据都在 `plugins/CustomRPG-Security/`：

| 路径 | 内容 | 说明 |
|---|---|---|
| `config.yml` | 扫描规则、门禁、快照、Web、审计参数 | 首次启动落盘；修改后部分项需重启。 |
| `allow-unsafe.txt` | 无控制台环境的放行白名单 | 可选文件；每行一个精确插件名，必须覆盖全部 BLOCK。 |
| `audit.jsonl` | 逐行 JSON 审计 | 事件类型包括 `SCAN`、`ALLOW`、`DENY`、`ISOLATE`、`WARN`、`SNAPSHOT`、`WEB`。 |
| `audit.jsonl.1` 至 `.N` | 轮转备份 | 超过 `audit.max-bytes` 后滚动，保留 `audit.keep-backups` 份。 |

审计器在扫描前初始化，扫描完成后立即写入 `SCAN` 记录。Web 状态页从内存读取最近记录；内存保留最近 500 条，HTML 表格展示最近 30 条，完整历史查 `audit.jsonl`。

## 与其他插件/API 的交互

- 与 `CustomRPG-Core`、`com.customrpg.api` **没有代码依赖**；扫描器只把 `RpgInventoryHolder` 当作字节码证据。
- 直接读取其他插件的 jar、`plugin.yml`/`paper-plugin.yml` 和 class 常量池，不调用它们的业务 API。
- 通过 Bukkit `PluginEnableEvent` 和 `PluginManager.disablePlugin` 做隔离。
- Web 页面使用 JDK 标准库，不引入第三方 Web 框架，减少“审查器自身被依赖污染”的攻击面。
- 本插件不会替 Core 或经济系统做回滚；它只提供证据、告警和隔离。

## 运维与排错

- 首次启用：查看控制台 BLOCK/WARN 清单，再执行 `/crpgsecurity status` 确认放行来源与隔离名单。
- 常规巡检：`/crpgsecurity status` 看扫描数、命中、隔离、Web、快照和审计大小；需要时 `/crpgsecurity rescan`。
- 门禁拒绝后想放行：优先在启动参数加 `-Dcustomrpg.security.allow=插件名`；服务模式可写 `allow-unsafe.txt`，不要尝试在面板中“补敲 yes”。
- 修改门禁/Web/快照周期：需要重启；`rescan` 只重读扫描规则并更新报告，不会重建 Web 或重新执行启动门禁。
- 快照误报：检查 `native-window-ticks`、`max-players` 和 `throttle-seconds`；不要把普通背包变化当成确定归因。
- 常见日志：`CustomRPG 安全审查：发现能绕过物品归属的插件`、`[BLOCK]`、`[WARN ]`、`启动参数已放行`、`未检测到可交互控制台`、`隔离`、`安全审计页面已启动`、`安全审计页面启动失败`。
- 误伤合法插件：把插件名加入 `rules.whitelist`（精确匹配）再重启或 `rescan`；白名单不会跳过运行时快照。
- 端口冲突：Web 启动失败只告警，服务器继续运行；改 `web.port` 后重启。
- 远程打不开页面：确认 `web.host`、防火墙和 token；没有 token 时远程 403 是预期保护，不是故障。
- 审计文件排查：按 `type` 过滤 `DENY`、`ISOLATE`、`WARN`；不要直接删 `audit.jsonl`，先备份或让它自然轮转。

## 相关页面

- [[管理员命令|管理员命令]]
- [[权限参考|权限参考]]
- [[配置参考|配置参考]]
- [[模块总览|模块总览]]
- [[安全与运维|安全与运维]]
- [[开发者指南|开发者指南]]
