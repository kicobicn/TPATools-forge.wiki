# TPATools 中文 Wiki

> 此Wiki是面向 **服主 / 玩家 / 二次开发者** 的完整说明。

---

## 目录

1. [简介与特性](#1-简介与特性)
2. [安装](#2-安装)
3. [命令手册](#3-命令手册)
4. [聊天面板与按钮](#4-聊天面板与按钮)
5. [配置类](#5-配置类)
6. [数据与持久化类](#6-数据与持久化)
7. [传送延迟机制](#7-传送延迟机制)
8. [传送执行类](#8-传送执行类)
9. [聊天类](#9-聊天类)
10. [常见问题FAQ](#10-常见问题-faq)
11. [运维建议](#11-运维建议)
12. [许可](#12-许可)
13. [作者的留言](#13作者的留言)
14. [其他（包括任务即将适配的任务列表）](#14其他)

---

## 1. 简介与特性

TPATools 是一个**纯服务端**的 Minecraft 模组，把生存服常用的传送类指令整合成一套：TPA 请求、家（含分享/公开/邀请）、地标（warp）、返回（back）、死亡点（grave）、随机传送（rtp），并提供**全中文/多语言的聊天面板式配置界面**。

| 特性 | 说明 |
|---|---|
| 无客户端 mod | 所有交互基于原版命令与可点击聊天文本，客户端只需原版 |
| 聊天面板 | `/tpatools`、`/home`、`/warp` 都会弹出带按钮的面板，支持分页 |
| 传送延迟判定 | 可开启「原地站 N 秒才传送」，带 action bar 倒计时与进度条、移动/受伤取消 |
| 多语言 | 内置 6 种语言（`zh_cn`、`zh_cn_cute`、`en_us`、`fr_fr`、`es_es`、`pt_br`），可运行时切换 |
| 双存储后端 | 默认 JSON 文件；可切 MySQL（10 张表，自动建表、断线重连、失败自动降级） |
| 细粒度权限 | 7 条命令可单独设置为「需要 OP」 |
| 聊天增强 | `@玩家`或提及玩家 提醒（标题+音效）、`&1`~`&9` 展示快捷栏物品 |
| 骑乘链传送 | 可配置「连同坐骑/船一起传送」 |

> **MySQL在测试阶段，本人也不敢保证它可以正常的运行**

---

## 2. 安装

### 2.1 服务端安装

1. 安装对应加载器（Fabric / NeoForge / Forge）与服务端核心。
2. 把构建出的 `tpatools-*.jar` 放进服务端 `mods/` 目录。
3. Fabric 用户**还要**放 `fabric-api-*.jar`（版本与 MC 对应）。
4. 启动服务端，看到日志 `TPATools mod initialized successfully` 即成功。

> 该 mod **不需要**装在客户端。客户端加入服务器即可看到面板、按钮、倒计时提示。将该mod加入客户端可以对单人模式生效，仅此而已。

### 2.2 首次启动会生成什么

- 配置与数据目录：`<服务端根目录>/config/tpatools/`（Forge 1.20.1 分支的**设置项**是 `config/tpatools/tpatool.toml`，数据文件仍在同目录）。
- 首次启动会写出 `config.json`，其余数据文件（家、地标、死亡点…）在有数据后才创建。

### 2.3 建议的初始配置
| 场景 | 建议 |
|---|---|
| 小型生存服 | 保持默认：`maxHomes=2`、`maxWarpCount=3`、`rtpScope=100000`（可按需缩小） |
| 公益/大型服 | 打开 needop：`/tpatools configs needop warp true` 等；把 `rtpScope` 调小到 `10000`~`50000` 降低搜索压力 |
| 需要防挂机传送 | `/tpatools configs teleportneedtime true`、`/tpatools configs teleportdelaytime 3` |
| 有 MySQL | 把 `databaseType` 改成 `mysql` 并填好连接信息后**重启**服务端 |

---

## 3. 命令手册

图中「权限」一列：
- **所有人** = 默认无需 OP（但可通过 needop 改成需要 OP）；
- **OP2** = 固定要求权限等级 ≥ 2（管理员）。

### 3.1 TPA 系列（请求传送）

| 命令 | 参数 | 权限 | 说明 |
|---|---|---|---|
| `/tpa <玩家>` | 在线玩家 | 所有人 | 请求传送到对方 |
| `/tpahere <玩家>` | 在线玩家 | 所有人 | 请求对方传送到你这里 |
| `/tpaccept [玩家]` | 可选 | 所有人 | 接受请求；不带参数=接受最近一条 |
| `/tpadeny [玩家]` | 可选 | 所有人 | 拒绝请求 |
| `/tpacancel [玩家]` | 可选 | 所有人 | 取消自己发出的请求 |
| `/tpatoggle` | — | 所有人 | 开关「接收 TPA 请求」（关闭后别人无法请求你） |
| `/tpalock <玩家>` | 在线玩家 | 所有人 | 只屏蔽某个玩家的 TPA 请求 |
| `/tpaunlock <玩家>` | 在线玩家 | 所有人 | 解除对该玩家的屏蔽 |

规则要点：
- 请求有**发送冷却**（默认 3 秒，`tpacdtime` 可调）与**超时时间**（默认 30 秒，`tpawaittime` 可调）。
- 对方关闭接收（toggle）、把你 lock、或者任意一方死亡/下线，请求都会失效。
- 接受后走 [传送延迟](#7-传送延迟机制) 与 [传送执行类](#8-传送执行类) 逻辑。

### 3.2 家（Home）

| 命令 | 参数 | 权限 | 说明 |
|---|---|---|---|
| `/home` | — | 所有人 | 打开家面板 |
| `/home set <名字>` | 字符串 | 所有人 | 设置家（数量受 `maxHomes` 限制） |
| `/home tp <名字>` | 字符串 | 所有人 | 传送回家；也支持 `玩家名:家名` 访问公开/分享给你的家 |
| `/home list [page <页码>]` | — | 所有人 | 列出自己的家 |
| `/home remove <名字>` | 字符串 | 所有人 | 删除家 |
| `/home rename <旧名> <新名>` | 字符串 | 所有人 | 重命名 |
| `/home share <家名> <玩家>` | — | 所有人 | 分享给指定玩家（只有对方能访问） |
| `/home unshare <家名> [玩家名]` | — | 所有人 | 取消分享；不带玩家名=取消所有人 |
| `/home public <家名>` | — | 所有人 | 设为公开家 |
| `/home private <家名>` | — | 所有人 | 取消公开 |
| `/home otherhome <玩家名:家名>` | — | 所有人 | 访问别人的公开家/分享给你的家 |
| `/home otherlist [page <页码>]` | — | 所有人 | 列出「公开的家 + 别人分享给我的家」 |
| `/home sharelist <in\|out> [page <页码>]` | — | 所有人 | 查看「分享给我的」/「我分享出去的」 |
| `/home invite invite <家名> <玩家>` | — | 所有人 | 邀请玩家到你家（注意是双 `invite`） |
| `/home invite cancel [玩家]` | — | 所有人 | 取消自己发出的邀请 |
| `/home invite accept [玩家]` | — | 所有人 | 接受邀请（传送到对方家） |
| `/home invite deny [玩家]` | — | 所有人 | 拒绝邀请 |

规则要点：
- 家数量**按玩家**计算（`maxHomes`，默认 2）。
- 邀请有冷却（`homeInvitecdtime`）与超时（`homeinviteovertime`），超时会提示双方。
- 分享是「按家 + 按玩家」，公开是「按家」；两者互相独立。
- 访问别人的家必须是公开或已分享给你，否则视为「不可访问」。

### 3.3 地标（Warp）

| 命令 | 参数 | 权限 | 说明 |
|---|---|---|---|
| `/warp` | — | 所有人 | 打开地标面板（分页） |
| `/warp tp <名字>` | 字符串 | 所有人 | 传送 |
| `/warp list [page <页码>]` | — | 所有人 | 列出全部地标 |
| `/warp set <名字>` | 字符串 | **OP2** | 设置地标 |
| `/warp remove <名字>` | 字符串 | **OP2** | 删除地标 |

> 注意：`maxWarpCount`（默认 3）是**全服地标总数上限**，不是每人 3 个。需要更多地标请用 `/tpatools configs setmaxwarpcount <数量>` 调整。

### 3.4 其它传送命令

| 命令 | 权限 | 说明 |
|---|---|---|
| `/back` | 所有人 | 回到上一次传送前的位置（可反复在两点间切换；重启后仍保留） |
| `/grave` | 所有人 | 回到最后一次死亡点 |
| `/rtp` | 所有人 | 以 (0,0) 为中心随机传送，带安全落点检查与冷却（默认 30 秒） |

### 3.5 管理命令

| 命令 | 参数（范围） | 权限 | 作用 |
|---|---|---|---|
| `/tpatools` | — | 所有人 | 打开设置总面板（部分按钮仅 OP 可见可用） |
| `/tpatools about` | — | 所有人 | 关于页（含链接） |
| `/tpatools debug <true\|false>` | 布尔 | OP2 | 开关调试日志 |
| `/tpatools configs` | — | OP2 | 打开配置面板 |
| `/tpatools configs setlanguage <语言>` | `zh_cn`/`zh_cn_cute`/`en_us`/`fr_fr`/`es_es`/`pt_br` | OP2 | 切换全服语言（**立即生效**） |
| `/tpatools configs setmaxhome <数量>` | ≥1 | OP2 | 每人最大家数 |
| `/tpatools configs setmaxwarpcount <数量>` | ≥0 | OP2 | 全服地标总数上限 |
| `/tpatools configs tpacdtime <秒>` | ≥0 | OP2 | TPA 请求冷却 |
| `/tpatools configs tpawaittime <秒>` | ≥0 | OP2 | TPA 请求超时 |
| `/tpatools configs homeinvitecdtime <秒>` | ≥0 | OP2 | 家邀请冷却 |
| `/tpatools configs homeinviteovertime <秒>` | ≥1 | OP2 | 家邀请超时 |
| `/tpatools configs allowteleportrideentity <true\|false>` | 布尔 | OP2 | 是否连坐骑一起传送 |
| `/tpatools configs safeteleport <true\|false>` | 布尔 | OP2 | 是否自动找安全落点 |
| `/tpatools configs teleportneedtime <true\|false>` | 布尔 | OP2 | 是否启用传送延迟判定 |
| `/tpatools configs teleportdelaytime <秒>` | ≥1 | OP2 | 传送延迟秒数 |
| `/tpatools configs rtpcdtime <秒>` | ≥0 | OP2 | RTP 冷却 |
| `/tpatools configs rtpscope <格>` | ≥0 | OP2 | RTP 随机半径 |
| `/tpatools configs needop <命令> <true\|false>` | 命令 = `tpa`/`home`/`grave`/`back`/`warp`/`rtp` | OP2 | 命令级 OP 开关，见 [8](#8-权限体系) |

> 上述 `configs` 子命令**不带参数**时会弹出该项对应的设置菜单（可直接点按钮改）。

---

## 4. 聊天面板与按钮

- `/tpatools`、`/tpatools configs`、`/home`、`/home list`、`/home otherlist`、`/home sharelist`、`/warp`、`/warp list` 以及各设置项，都会在聊天框输出**可点击面板**。
- 两种按钮：
  - **点击即执行**（灰色/浅绿 等）：直接运行对应命令；
  - **点击补全**（青色）：把命令填进输入框，方便你继续补参数。
- 分页：每页 5 条，底部有「上一页 / 下一页」按钮。
- 悬停（hover）会显示该按钮的说明。
- 按钮文字全部来自语言文件，可在 `assets/tpatools/lang/<语言>.json` 里改。

---

## 5. 配置类

### 5.1 配置文件位置

| 加载器 | 设置文件 | 数据文件 |
|---|---|---|
| Fabric / NeoForge | `config/tpatools/config.json` | `config/tpatools/*.json` |
| Forge 1.20.1 | `config/tpatools/tpatool.toml`（ForgeConfigSpec） | `config/tpatools/*.json` |

> 游戏内用 `/tpatools configs ...` 修改会自动写盘并**立即生效**；直接手改文件则需要重启（语言项例外：用 `setlanguage` 命令会立即重新加载）。

### 5.2 字段表（Fabric / NeoForge 的 `config.json`）

| 字段 | 默认值 | 单位 | 作用 | 游戏内可改 |
|---|---|---|---|---|
| `defaultLanguage` | `zh_cn` | — | 全服语言 | ✅ `setlanguage` |
| `maxHomes` | `2` | 个/人 | 每人最大家数 | ✅ `setmaxhome` |
| `cooldownTime` | `3000` | 毫秒 | TPA 请求冷却 | ✅ `tpacdtime` |
| `waitSeconds` | `30` | 秒 | TPA 请求超时 | ✅ `tpawaittime` |
| `homeInviteCooldown` | `0` | 秒 | 家邀请冷却 | ✅ `homeinvitecdtime` |
| `homeInviteTimeout` | `30` | 秒 | 家邀请超时 | ✅ `homeinviteovertime` |
| `maxWarpCount` | `3` | 个/全服 | 地标总数上限 | ✅ `setmaxwarpcount` |
| `safeTeleport` | `true` | — | 落点被挡住时自动找安全点 | ✅ `safeteleport` |
| `allowTeleportRideEntity` | `false` | — | 是否连坐骑一起传送 | ✅ `allowteleportrideentity` |
| `teleportNeedTime` | `false` | — | 是否启用传送延迟判定 | ✅ `teleportneedtime` |
| `teleportDelayTime` | `3` | 秒 | 传送延迟秒数 | ✅ `teleportdelaytime` |
| `rtpScope` | `100000` | 格 | RTP 随机半径（以 0,0 为中心） | ✅ `rtpscope` |
| `rtpCooldownTime` | `30` | 秒 | RTP 冷却 | ✅ `rtpcdtime` |
| `rtpMaxAttempts` | `50` | 次 | RTP 最多尝试次数 | ❌ 手改文件 |
| `rtpMinY` / `rtpMaxY` | `-64` / `320` | Y | RTP 搜索高度范围 | ❌ 手改文件 |
| `databaseType` | `json` | — | `json` 或 `mysql` | ❌ 需重启 |
| `mysqlHost` | `localhost` | — | MySQL 主机 | ❌ 需重启 |
| `mysqlPort` | `3306` | — | MySQL 端口 | ❌ 需重启 |
| `mysqlDatabase` | `tpatools` | — | 数据库名 | ❌ 需重启 |
| `mysqlUsername` | `root` | — | 用户名 | ❌ 需重启 |
| `mysqlPassword` | 空 | — | 密码 | ❌ 需重启 |
| `debugMode` | `false` | — | 调试日志 | ✅ `debug` |

### 5.3 语言

- 内置 6 种：`zh_cn`（简体）、`zh_cn_cute`（简体·可爱风）、`en_us`、`fr_fr`、`es_es`、`pt_br`；每种 **321 个键**，键名与代码一一对应。
- 全服只使用一种语言（没有按玩家区分）。
- 想改文案：直接编辑 `assets/tpatools/lang/<语言>.json`（改完重启；或做成资源包覆盖）。
- 想加语言：复制 `en_us.json` 改名（例如 `de_de.json`），翻译后用 `/tpatools configs setlanguage de_de` 切换（代码会按文件名加载）。
- 文案里可以带 `%s`（字符串）或 `%d`（整数）占位符；占位符与代码传参不匹配时不会崩，会退化为原文并打一条 WARN。

---

## 6. 数据与持久化类

### 6.1 JSON 文件清单（`config/tpatools/`）

| 文件 | 内容 | 何时写入 |
|---|---|---|
| `config.json` | 全部设置项 | 启动 & 每次修改 |
| `tpatool.json` | 命令 needop 开关 | 启动 & 修改 needop |
| `tpatool_toggles.json` | 每人的 TPA 接收开关 | 修改、关服 |
| `tpatool_locks.json` | 每人的 TPA 屏蔽名单 | 修改、关服 |
| `tpatool_homes.json` | 所有家 + 公开家 | 任何家操作后 |
| `tpatool_warps.json` | 所有地标 | 任何 warp 操作后 |
| `tpatool_graves.json` | 每人的最后死亡点 | 死亡时、关服 |
| `tpatool_back.json` | 每人的 `/back` 返回点 | 每次传送前 |
| `tpatool_rtp_cooldowns.json` | RTP 冷却时间戳 | 使用 RTP 后 |

> 这些文件**不要手改**（格式为 Gson 序列化，改错会导致该文件被忽略并记 ERROR）。要清空数据就删文件或删对应行。

### 6.2 MySQL 表（`databaseType=mysql` 时自动创建）

> **注意：MySQL片段未测试，发现任何bug请前往[issue](https://github.com/kicobicn/TPATools-forge/issues)提交反馈**

| 表 | 主要字段 | 用途 |
|---|---|---|
| `command_permissions` | `command`(PK), `need_op` | needop 开关 |
| `toggle_states` | `player_uuid`(PK), `enabled` | TPA 开关 |
| `locked_players` | `player_uuid`, `locked_uuid` | 屏蔽名单 |
| `player_homes` | `player_uuid`, `home_name`, `dimension`, `x/y/z`, `x_rot/y_rot` | 家 |
| `home_shares` | `player_uuid`, `home_name`, `shared_with` | 家的分享 |
| `public_homes` | `player_uuid`, `player_name`, `home_name` | 公开家 |
| `player_graves` | `player_uuid`(PK), `dimension`, `x/y/z`, 旋转 | 死亡点 |
| `warp_points` | `name`(PK), `dimension`, `x/y/z`, 旋转 | 地标 |
| `player_back` | `player_uuid`(PK), `dimension`, `x/y/z`, 旋转 | `/back` |
| `rtp_cooldowns` | `player_uuid`(PK), `last_used` | RTP 冷却 |

维度统一存成 `命名空间:路径` 字符串（如 `minecraft:overworld`）。

### 6.3 数据库切换与故障降级

- 改 `databaseType` 为 `mysql` 并填好连接信息后**重启**服务端；表会自动创建。
- 连接失败（网络/账号/驱动缺失）时：打一条 **ERROR** 日志并**自动降级为 JSON 后端**（本次运行期间全部读写走 JSON），服务端不会崩。
- 运行中 MySQL 掉线：下次访问会自动重连并重建表；若重连失败同样降级 JSON。
- **注意**：降级是单向的（本次运行不会自动切回 MySQL），修好数据库后重启即可。

### 6.4 备份 / 迁移 / 重置

```bash
# 备份（停机后）
cp -r config/tpatools ~/backup/tpatools-$(date +%F)
# MySQL 备份
mysqldump -u root -p tpatools > tpatools-$(date +%F).sql

# 重置全部玩家数据（危险）
rm -rf config/tpatools/tpatool_*.json
```

- **Fabric ↔ NeoForge 迁移**：JSON 文件名、字段与 MySQL 表结构完全一致，直接拷 `config/tpatools/` 或导库即可。
- **Forge 1.20.1**：数据文件同 Fabric/NeoForge，可互拷；但**设置项**是 `tpatool.toml`，需要按 [7.2](#72-字段表fabric--neoforge-的-configjson) 对照迁移。

### 6.5 历史脏数据修复（可选）

旧版本（1.2.0 及以前）MySQL 里可能存有过 `minecraft:minecraft:overworld` 这类非法维度。现在的代码会捕获异常并记 ERROR，但那条记录仍不可用。需要时执行一次：

```sql
UPDATE player_homes  SET dimension = SUBSTRING(dimension, LENGTH('minecraft:') + 1) WHERE dimension LIKE 'minecraft:minecraft:%';
UPDATE player_graves SET dimension = SUBSTRING(dimension, LENGTH('minecraft:') + 1) WHERE dimension LIKE 'minecraft:minecraft:%';
UPDATE warp_points   SET dimension = SUBSTRING(dimension, LENGTH('minecraft:') + 1) WHERE dimension LIKE 'minecraft:minecraft:%';
UPDATE player_back   SET dimension = SUBSTRING(dimension, LENGTH('minecraft:') + 1) WHERE dimension LIKE 'minecraft:minecraft:%';
```

---

## 7. 传送延迟机制

开启方式：`/tpatools configs teleportneedtime true`（`teleportDelayTime` 默认 3 秒）。

| 项目 | 行为 |
|---|---|
| 适用命令 | `/back`、`/grave`、`/home tp`、`/home otherhome`、`/home invite accept`、`/warp tp`、`/rtp`、`/tpaccept` |
| 倒计时显示 | action bar（物品栏上方）：`[剩余秒数] ██░░░░░░░░ 提示文字` |
| 取消条件 | 移动超过 0.1 格、掉血、死亡、退出服务器 |
| 音效 | 每秒节拍提示；完成时播放成功音 |
| 创造模式 | **跳过**延迟，立即传送 |
| 同时多个请求 | 已有一个待处理传送时，新的会被拒绝并提示 |

设计建议：`teleportDelayTime` 设 3~5 秒比较合适；PVP 服可配合禁用 `/tpa`（needop）来避免战斗中逃逸。

---

## 8. 传送执行类

### 8.1 安全落点（`safeTeleport`，默认开）

- 目标点若被挡住（脚/头位置是完整方块、脚下不是可站立方块、踩到岩浆/火/仙人掌/甜浆果等），会在 **11×11×5** 的范围内搜索最近的可站立点。
- 判定标准：脚下是完整碰撞方块、脚与头两格空气、无液体、不在危险方块上。

### 8.2 骑乘链（`allowTeleportRideEntity`，默认关）

- 开启后：传送时会把整条骑乘链（马/船 + 乘客）一起传送，并保持相对位置与朝向；先传送最底层载具，再依次复位乘客。
- 关闭后：只传送玩家本人（坐骑留在原地）。
- 跨维度时同样适用（各端实现细节不同，但对外表现一致）。

### 8.3 传送后记录

- 所有传送命令在执行前都会记录当前位置，供 `/back` 使用（持久化，重启不丢）。

---

## 9. 聊天类

### 9.1 `@玩家名`以及`包含玩家名` 提醒

- 在聊天里出现**完整单词**形式的在线玩家名（不区分大小写，可带 `@` 前缀）时：
  - 该名字在消息里高亮（青色）；
  - 被提及的玩家会看到屏幕中央标题提示 + 提示音；
  - 同一条消息里同一个人只提醒一次；自己提自己不会触发。
- 「完整单词」判定：名字两侧必须是空格/标点等分隔符，所以 `Ann` 不会命中 `Anna`，但 `Steve's`、`@Steve` 都能命中。
- 实现方式按平台不同：Fabric 是「取消原消息 + 重新广播」，NeoForge/Forge 用聊天事件直接改写消息组件（控制台日志不受影响）。

### 9.2 `&1` ~ `&9` 展示物品

- 在聊天里输入 `&1`~`&9`，会被替换为快捷栏第 1~9 格的物品名（金色方括号包裹，保留原物品颜色）。
- 该槽位为空时保留原文本 `&n`，不替换。
- 示例：`看这个 &1` → `看这个 [钻石剑]`

---

## 10. 常见问题 FAQ

**Q1：命令提示「You do not have permission」/ 点不动按钮？**  
A：`/warp set`、`/tpatools configs` 需要 OP 等级 ≥ 2；若开了 needop，对应命令也要求 OP。

**Q2：`/home set` 提示达到上限？**
A：`maxHomes` 默认 2，用 `/tpatools configs setmaxhome 5` 调整。

**Q3：`/warp set` 提示地标上限？**
A：`maxWarpCount` 是**全服总数**上限（默认 3），用 `/tpatools configs setmaxwarpcount 50` 调整。

**Q4：语言改了没生效？**
A：用 `/tpatools configs setlanguage <语言>` 是即时的；手改 `config.json` 里的 `defaultLanguage` 需要重启。若仍显示英文，说明该键在语言文件里缺失（会回退到代码内置英文），检查 `assets/tpatools/lang/<语言>.json`。

**Q5：`/back` 说没有记录？**
A：`/back` 只在**传送过**之后才有记录（第一次传送前没有）。记录会持久化，重启不丢；若删了 `tpatool_back.json` 则会清空。

**Q6：`/grave` 说没有死亡点？**
A：只有死过才有记录；换存档/删 `tpatool_graves.json` 会清空。

**Q7：传送延迟一直不出现？**
A：确认 `teleportneedtime=true`，且玩家不是创造模式；只有上面列出的 8 条命令会走延迟逻辑。

**Q8：`/rtp` 卡一下 / 服务器顿一下？**
A：RTP 需要在新区块里找安全点，`rtpScope` 越大越慢。建议把 `rtpscope` 调到 `10000`~`50000`，并把 `rtpMaxAttempts` 手改小（默认 50）。

**Q9：MySQL 报 `connection closed` 或数据没写进去？**
A：1.2.1 已修掉「连一次就关连接」的 bug。若仍出现，检查数据库账号权限、超时设置；代码会在失败时自动降级 JSON 并打 ERROR 日志。

**Q10：服务器没有 MySQL 驱动会怎样？**
A：启动时打一条 ERROR（`MySQL driver not found ... fallback to json`），本次运行使用 JSON，不会崩。

**Q11：能不能只装在客户端？**
A：不能。这是服务端 mod，客户端装了也不会生效（也不需要装）。

**Q12：怎么彻底卸载？**
A：删 `mods/` 里的 jar，再按需删除 `config/tpatools/`（数据）与 MySQL 里的 `tpatools` 库。

**Q13：多人同时改家/地标会冲突吗？**
A：所有数据操作都在服务端主线程执行，天然串行；但 MySQL 模式下每次保存都会整表重写，玩家多时建议用 JSON 或升级为按行更新。

---

## 11. 运维建议

| 项目 | 建议 |
|---|---|
| 调试 | 出问题时 `/tpatools debug true`，日志会带 `[DEBUG INFO]` 前缀（包含命令执行、DB 读写、聊天处理等） |
| 日志级别 | 真正影响玩家的失败（DB 连接、翻译缺失、传送异常）会走 ERROR/WARN，不受 debug 开关影响 |
| 性能 | RTP 的 `rtpScope`/`rtpMaxAttempts` 别开太大；`ModUtils.tick()` 每 tick 只做「超时扫描 + 延迟判定」，开销很小 |
| 数据量 | 家/地标/死亡点都是全量重写（JSON 或 MySQL 全表 DELETE+INSERT），玩家上千时建议改用 MySQL 并关注 `home` 表增长速度 |
---

## 12. 许可

- 代码许可：**CC-BY-NC-4.0**（见各工程 `fabric.mod.json` / `neoforge.mods.toml`）。
- 内置图标与语言文件随代码一同发布。
- 欢迎提交 issue / PR；二次分发请保留作者信息（`kicobicn`）。

--- 

## 13.作者的留言 

(更新于2026/11/3 12:00)  
实际上我第一次写长篇大论一般的wiki，所以如果你看到了这段话且有意向优化此wiki格式或内容，可自行编辑或更改  
所有issue我都会采纳，你宝贵的建议就是我动力的来源

---

## 14.其他

<details>
<summary>任务列表 (更新于2026/11/3 12:00) </summary>

- [ ] 将1.2.2版本适配到fabric 1.21.x剩下的版本
- [ ] 将1.2.2版本适配 neoforged 1.21.x
- [ ] 将1.2.2版本适配 neoforged 26.1.x
- [ ] 将1.2.2版本适配 neoforged 26.2,26.3
- [ ] 添加`/homes`,`/delhome`,`/tpay`,`/tpan`等快捷代指指令（意在减少输入成本）
- [ ] 为tpatools尝试适配检测 carpet 模组的假人并使其可以自动接取传送
- [ ] 参考 [Simp-Warp-Tpa-Home-back](https://modrinth.com/mod/ziy-swthb) 模组并尝试加入以下功能
  - [ ] 如果客户端安装了这个模组：文本显示会根据客户端的游戏语言设置，反之则默认简体中文
  - [ ] 尝试可直接引用中文名并传送（例如`/home tp 家` 时可以使用而不是无法识别该unic字符）
- [ ] 为相关指令提供开关(op可用设置依旧保存)
- [ ] 为`tpatools configs`指令的菜单优化
- [ ] 为tpatools尝试加入 箱子类菜单

</details>