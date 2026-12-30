# 更新日志

## 1.0.2
- 击杀计时的伤害统计现在累计该敌人每一次受击的伤害，不再只记录第一次命中；仍按受击前血量和敌人最大血量截断尾刀过量，合计不超过该敌人最大生命值。
- 主机装有支持贡献归因的新版 HawCore 时，优先读取核心已确认的每位玩家伤害合计（按同一生命令牌校验，令牌变化时回退本地）；核心只覆盖部分玩家时，其余玩家保留各自的本地累计、不会被清空，核心值与本地值不重复相加。
- 仍兼容旧版 HawCore：缺少该接口时按本地逐击累计。筛选、模板、`/magicrin` 命令与其它播报保持不变。

## 1.0.1
- 修正惊怪计数：同一只敌人在这次遭遇中只计一次，即使侦测与侦察兵尖叫回调重复；三秒内的独立敌人仍归为一组。
- 惊怪批处理改在已有的游戏线程更新中运行，唤醒路径不再创建休眠工作线程，也不再从工作线程访问 Unity 封装。原有筛选、模板与聊天显示时长保持不变。
- 依赖更新为 `BepInEx-BepInExPack_GTFO-3.2.4` 与 `HawChow-HawCore-1.1.9`。

## 1.0.0
- 基于 Hikaria / 花城あんず 的 MagicRinObserver v1.5.3 做兼容重建，使用独立的 BepInEx 与 Harmony 标识 `MagicRinObserverCompat`，避免与原版同装冲突。
- 按当时 GTFO 程序集以 .NET 6.0 重建，依赖 `BepInEx-BepInExPack_GTFO-3.2.3`，并接入 HawCore 统一设置页与共享怪物名称。
- 保留原有命名空间、配置目录 `BepInEx/config/MagicRinObserver/`、`EnemyNameIDs.json`、`KillTimerEnemyNameIDs.json`、`/magicrin` 命令、主机限制与中英文文本。旧 `MagicRinObserver.cfg` 作为缺省种子读取，原文件不改写。
- 将失效的更新检查替换为 GTFO 社区包列表查询，网络失败只记录日志，不影响模组运行；同时识别 UnityWebRequest 网络错误。
- 反馈入口改为青橘社区。

## 依赖说明

- 用 Thunderstore 商城的包管理器安装时，管理器会自动安装 HawCore 1.3.25，不用单独再装。手动安装请先备好 HawCore 1.3.25。
- 依赖声明写的是 Thunderstore 上可用的 `HawChow-HawCore-1.3.25`；程序本身的最低依赖仍是 HawCore 1.1.9（`BepInDependency >=1.1.9`）。1.0.2 新增的“核心确认的每人伤害合计”需要含 `HawCore.CombatContributions` 的新版核心（1.3.17 及以上），核心缺少该接口时按本地逐击累计，其余功能不受影响。
- 此说明只调整分发副本的依赖声明，包内程序、图标、配置与更早版本的更新记录均未改动。
