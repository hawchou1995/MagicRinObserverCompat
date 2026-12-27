# MagicRinObserverCompat

基于 Hikaria / 花城あんず 的 MagicRinObserver v1.5.3 重制的 GTFO 兼容版，接入 HawCore 统一设置页与共享怪物名称，版本 1.0.1。

## 功能

- 敌人惊醒与侦察兵尖叫播报。
- 友伤子弹、爆炸伤害与玩家跌落伤害播报。
- 医疗包、弹药包、工具包和消毒使用播报。
- Pouncer 吞噬播报。
- 安全门状态与玩家交互播报。
- 配置范围内敌人的击杀计时与每人伤害合计。
- 保留原版 `/magicrin` 命令（`commands`、`help`、`check`、`wakeup`、`ff`、`gr`、`slip`、`pc`、`kt`、`door`）、英文与简体中文语言选择，以及两份 JSON 配置文件。

原版仅限主机执行的检查继续保持主机限制。

## 安装与兼容

- 依赖 `BepInEx-BepInExPack_GTFO-3.2.4` 与 `HawChow-HawCore-1.1.9`，由模组包管理器自动安装。
- 可用 r2modman 安装，也可把包内文件按目录合并到 GTFO 的 BepInEx 目录。
- 不要与原版 `Hikaria-MagicRinObserver` 同时安装：两者修改同一批游戏事件，并监听相同的 `/magicrin` 聊天前缀。
- 本包从已发布的 v1.5.3 DLL 兼容重建（原包没有源码，上游仓库已不可用）。原作者署名与原有配置格式随包保留：Hikaria / 花城あんず。

## 设置与配置键

设置接入 HawCore 的「模组设置」面板，配置目录仍为 `BepInEx/config/MagicRinObserver/`；旧 `MagicRinObserver.cfg` 只作为缺省种子读取，不会被改写。

- 通用设置：`Language`、`聊天播报显示秒数`（0 为游戏原生行为，大于 0 时只移除本机对应的播报），以及 `[模组管理]` 的 `启用模组`。
- 敌人惊醒设置：`EnemyWakeup`、`EnemyWakeupText`、`只报触手类`、`启用最大血量阈值`、`最大血量阈值`。两个筛选开关都关闭时保持原版惊怪行为；同时开启时按“或”判定，最大血量严格高于阈值才播报。
- 队友伤害设置：`FriendlyFire`、`FriendlyFireBulletText`、`FriendlyFireExplosionText`。
- 玩家摔倒设置：`PlayerSlip`、`PlayerSlipText`。
- 资源使用设置：`GiveResource`、`GiveResourceHealthText`、`GiveResourceAmmoText`、`GiveResourceDisinfectionText`。
- 玩家受到攻击设置：`PouncerConsume`、`PouncerConsumeText`。
- 安全门设置：`DoorState` 及开门、关门、激活与玩家交互的播报文本键。
- 敌人受到伤害设置：`EnemyUnderAttackKillTimer`、`EnemyUnderAttackKillTimerText`。
- 敌人名称与击杀计时名单：`EnemyNameIDs.json`、`KillTimerEnemyNameIDs.json`。

反馈见[青橘社区反馈](https://qingju.me)和[小黑盒开黑频道](https://chat.xiaoheihe.cn/in1wpsjd)。
