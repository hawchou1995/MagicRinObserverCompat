# 更新日志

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
