# PlayerAnimationLibraryMoreRotation 中文文档

语言：[[English|Home]] | **中文**

**PlayerAnimationLibraryMoreRotation** 是一个面向 Fabric / NeoForge / Forge 多加载器的玩家动画运行时扩展库。它在 **Player Animation Library**（`1.20.1` 为 `playerAnimator` + `bendy-lib`）与 **Bendable Cuboids** 之上，提供完整的三轴弯曲变形、内置淡入淡出与镜像同步播放，以及专服安全的跨库姿态与骨骼挂点 API。

当前版本：**`1.3.0`**（[GitHub Release](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/tag/v1.3.0) | [Modrinth](https://modrinth.com/mod/playeranimationlibrarymorerotation) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation)）

## 核心能力

- **三轴 Bend 与连续网格变形**：在真实玩家骨骼（`torso`、`right_arm`、`left_arm`、`right_leg`、`left_leg`）上支持 `bend.rotation`（X/Y/Z）、`bend.position`、`bend.scale` 与自定义支点 `bend.pivot`，同步重算变形面法线、在负缩放/镜像下保持正确绕序，并支持动态 Molang 表达式求值。
- **内置淡入淡出与镜像同步**：通过 `PalMorePlayOptions` 在服务端一键触发平滑淡入、淡出、打断四元数 SLERP 过渡、左右手镜像以及第一人称显示掩码同步。
- **装备与附加层同步**：补齐 `left_item` / `right_item` 手持物品 Y/Z 轴旋转，同步皮肤外层与盔甲姿态，并让披风与鞘翅继承躯干弯曲；`1.21.1` 内置默认 EMF 玩家与盔甲模型。
- **跨库姿态、挂点与盔甲 API**：全套 `api.*` 专服安全、零硬依赖，包括 `PlayerPoseAccess`、`PlayerPoseSnapshot`、`PlayerBoneSocketRegistry`、`PalMoreArmorCompat`、`PalMoreCapabilities` 与 `PalMoreDiagnostics`。

## 文档目录

- [[Bend JSON 格式|Bend-JSON-Format-zh]] — 标量、三轴数组、`bend.rotation` / `bend.position` / `bend.scale` / `bend.pivot` 与 Molang 写法说明。
- [[播放同步与淡入镜像 API|Playback-API-zh]] — 服务端/客户端播放、`PalMorePlayOptions` 淡入淡出与镜像、命名关键帧控制器以及 9 字段网络包说明。
- [[姿态、挂点与盔甲 API|Pose-and-Socket-API-zh]] — 读取不可变世界空间姿态快照、注册 6DoF 骨骼/弯曲分段挂点、第三方盔甲同步与能力/诊断接口。
- [[版本与依赖矩阵|Version-Matrix]] — 全 5 个活跃 Minecraft 版本（`1.20.1`、`1.21.1`、`26.1.2`、`26.2`、`26.3`）的依赖、加载器与直链下载表。

## 使用 Blockbench 制作动画

推荐使用 **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools/blob/main/pal_bend_player_tools.js)** 插件：

1. 新建 `PAL Bend Player Animation` 工程（或直接导入已有 PAL / emote / 龙核玩家模型动画）。
2. 在 Blockbench 中为玩家骨骼与 `*_bend` 辅助骨骼制作关键帧。
3. 执行 `PAL：导出玩家动画`，插件会自动将辅助骨骼折算回真实玩家骨骼的 `bend` 通道。
4. 将导出的 JSON 放入资源包或模组的 `assets/<namespace>/player_animations/<name>.json`。
