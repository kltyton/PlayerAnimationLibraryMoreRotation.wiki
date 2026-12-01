# Pose, Socket & Armor API (`1.3.0`)

Language: **English** | [[中文|Pose-and-Socket-API-zh]]

All types under `com.kltyton.playeranimationlibrarymorerotation.api.*` are **dedicated-server safe** (zero client-only class references) and introduce **zero hard dependencies** on downstream VFX, UI, combat, or armor libraries.

## Coordinate Convention

- World coordinates follow Minecraft's right-handed metric convention (`+X` east, `+Y` up, `+Z` south; entity yaw rotates clockwise around `-Y` with `yaw = 0` facing `+Z`).
- Orientations are unit quaternions `(x, y, z, w)` via JOML `Quaternionf`.
- `QuaternionTransform` extracts normalized rotations safely under non-uniform scale and shear, with analytical ZYX Euler conversion consistent across JOML versions.

## 1. Reading Player Pose Snapshots (`PlayerPoseAccess`)

Pose snapshots are extracted once per frame into an immutable, lock-free `PlayerPoseSnapshot` decoupled from render submission:

```java
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseAccess;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseSnapshot;

// Query by Entity, UUID, or AvatarRenderState (26.x)
PlayerPoseAccess.getSnapshot(player).ifPresent(snapshot -> {
    snapshot.bonePose("right_arm");          // Optional<PlayerBonePose>
    snapshot.boneWorldMatrix("right_arm");   // Optional<Matrix4f>
    snapshot.boneWorldPosition("right_arm"); // Optional<Vector3f>
    snapshot.boneWorldVelocity("right_arm"); // Optional<Vector3f> (blocks/sec)
    snapshot.bendSegmentPose("right_arm");   // Optional<BendSegmentPose>
    snapshot.socketWorldPose("example:tip"); // Optional<SocketWorldPose>
});
```

You can also listen to frame snapshot updates via `PlayerPoseAccess.addPoseListener(listener)`.

## 2. 6DoF Bone & Bend-Segment Sockets (`PlayerBoneSocketRegistry`)

Register named 6DoF sockets anchored to any standard bone (`head`, `body`, `torso`, `right_arm`, `left_arm`, `right_leg`, `left_leg`), bend segment (`torso_bend`, `right_arm_bend`, `left_arm_bend`, `right_leg_bend`, `left_leg_bend`), or held-item bone (`right_item`, `left_item`):

```java
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerBoneSocket;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerBoneSocketRegistry;
import com.kltyton.playeranimationlibrarymorerotation.api.pose.PlayerPoseAccess;

PlayerBoneSocketRegistry.register(
        PlayerBoneSocket.of("example:blade_tip", "right_arm_bend", 0.0F, -6.0F, 0.0F)
);

// Sample socket world position & orientation at any time
PlayerPoseAccess.sampleSocket(player, "example:blade_tip").ifPresent(pose -> {
    // pose.worldPosition(), pose.worldOrientation(), pose.worldMatrix()
});
```

## 3. Third-Party Armor Sync (`PalMoreArmorCompat`)

Synchronize custom armor models or individual `ModelPart`s with the player's current animation and bend pose:

```java
import com.kltyton.playeranimationlibrarymorerotation.api.compat.PalMoreArmorCompat;

PalMoreArmorCompat.registerHook(hook);
```

## 4. Capability Discovery & Diagnostics

```java
import com.kltyton.playeranimationlibrarymorerotation.api.capability.PalMoreCapabilities;
import com.kltyton.playeranimationlibrarymorerotation.api.capability.PalMoreCapability;
import com.kltyton.playeranimationlibrarymorerotation.api.diagnostics.PalMoreDiagnostics;

boolean hasFadeMirror = PalMoreCapabilities.supports(PalMoreCapability.PLAYBACK_FADE_AND_MIRROR);
boolean hasPoseApi    = PalMoreCapabilities.hasCapability("palmore:cross_library_pose_api");

// Toggle lightweight performance counters
PalMoreDiagnostics.setEnabled(true);
var metrics = PalMoreDiagnostics.snapshot();
```
