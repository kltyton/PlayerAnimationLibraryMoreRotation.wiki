# 姿态、挂点与盔甲 API（`1.3.0`）

语言：[[English|Pose-and-Socket-API]] | **中文**

`com.kltyton.playeranimationlibrarymorerotation.api.*` 下的全部接口均为**专用服务端安全**（零客户端类引用），且对外部特效、UI、战斗或盔甲库**零硬依赖**。

## 坐标约定

- 世界坐标遵循 Minecraft 右手米制（`+X` 东、`+Y` 上、`+Z` 南；实体 `yaw` 顺时针绕 `-Y`，`yaw = 0` 朝 `+Z`）。
- 朝向使用归一化单位四元数 `(x, y, z, w)`（JOML `Quaternionf`）。
- `QuaternionTransform` 在非均匀缩放与剪切下仍可准确提取归一化旋转，并提供跨 JOML 版本一致的解析 ZYX 欧拉角转换。

## 1. 读取玩家姿态快照（`PlayerPoseAccess`）

每帧渲染抽取阶段生成不可变、无锁的 `PlayerPoseSnapshot`，与渲染提交阶段完全解耦：

```java
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseAccess;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseSnapshot;

// 按 Entity、UUID 或 AvatarRenderState（26.x）查询
PlayerPoseAccess.getSnapshot(player).ifPresent(snapshot -> {
    snapshot.bonePose("right_arm");          // Optional<PlayerBonePose>
    snapshot.boneWorldMatrix("right_arm");   // Optional<Matrix4f>
    snapshot.boneWorldPosition("right_arm"); // Optional<Vector3f>
    snapshot.boneWorldVelocity("right_arm"); // Optional<Vector3f>（方块/秒）
    snapshot.bendSegmentPose("right_arm");   // Optional<BendSegmentPose>
    snapshot.socketWorldPose("example:tip"); // Optional<SocketWorldPose>
});
```

也可通过 `PlayerPoseAccess.addPoseListener(listener)` 订阅每帧快照更新。

## 2. 6DoF 骨骼与弯曲分段挂点（`PlayerBoneSocketRegistry`）

可在任意标准骨骼（`head`、`body`、`torso`、`right_arm`、`left_arm`、`right_leg`、`left_leg`）、弯曲分段（`torso_bend`、`right_arm_bend`、`left_arm_bend`、`right_leg_bend`、`left_leg_bend`）或手持骨骼（`right_item`、`left_item`）上注册 6DoF 挂点：

```java
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerBoneSocket;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerBoneSocketRegistry;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseAccess;

PlayerBoneSocketRegistry.register(
        PlayerBoneSocket.of("example:blade_tip", "right_arm_bend", 0.0F, -6.0F, 0.0F)
);

// 随时采样挂点世界位置与朝向
PlayerPoseAccess.sampleSocket(player, "example:blade_tip").ifPresent(pose -> {
    // pose.worldPosition(), pose.worldOrientation(), pose.worldMatrix()
});
```

## 3. 第三方盔甲姿态同步（`PalMoreArmorCompat`）

将自定义盔甲模型或独立 `ModelPart` 与玩家当前动画与弯曲姿态保持同步：

```java
import com.kltyton.playeranimationlibrarymorerotation.api.compat.PalMoreArmorCompat;

PalMoreArmorCompat.registerHook(hook);
```

## 4. 能力探测与运行诊断

```java
import com.kltyton.playeranimationlibrarymorerotation.api.capability.PalMoreCapabilities;
import com.kltyton.playeranimationlibrarymorerotation.api.capability.PalMoreCapability;
import com.kltyton.playeranimationlibrarymorerotation.api.diagnostics.PalMoreDiagnostics;

boolean hasFadeMirror = PalMoreCapabilities.supports(PalMoreCapability.PLAYBACK_FADE_AND_MIRROR);
boolean hasPoseApi    = PalMoreCapabilities.hasCapability("palmore:cross_library_pose_api");

// 按需开关轻量性能计数
PalMoreDiagnostics.setEnabled(true);
var metrics = PalMoreDiagnostics.snapshot();
```
