# PlayerAnimationLibraryMoreRotation Wiki

Language: **English** | [[中文|Home-zh]]

**PlayerAnimationLibraryMoreRotation** is a multi-loader (Fabric / NeoForge / Forge) runtime library that extends **Player Animation Library** (`playerAnimator` + `bendy-lib` on `1.20.1`) and **Bendable Cuboids** with full 3-axis bend deformation, built-in fade/mirror playback sync, and a dedicated-server-safe pose & socket API.

Latest release: **`1.3.0`** ([GitHub Release](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/tag/v1.3.0) | [Modrinth](https://modrinth.com/mod/playeranimationlibrarymorerotation) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation))

## Key Capabilities

- **Full 3-Axis Bend & Mesh Fidelity**: `bend.rotation` (X/Y/Z), bend-local `bend.position`, `bend.scale`, and custom `bend.pivot` on real player bones (`torso`, `right_arm`, `left_arm`, `right_leg`, `left_leg`), with continuous seam deformation, recomputed vertex normals, negative-scale winding preservation, and dynamic Molang evaluation.
- **Built-in Fade & Mirror Playback Sync**: Smooth fade-in, fade-out, interruption quaternion SLERP blending, left/right hand mirroring, and synced first-person display options via `PalMorePlayOptions`.
- **Equipment & Layer Parity**: Fixes `left_item` / `right_item` held-item Y/Z rotation, synchronizes outer skin layers and armor poses, and passes torso bend to capes and elytra. Includes default EMF player/armor models on `1.21.1`.
- **Cross-Library Pose, Socket & Armor API**: Dedicated-server-safe, zero-hard-dependency APIs (`PlayerPoseAccess`, `PlayerPoseSnapshot`, `PlayerBoneSocketRegistry`, `PalMoreArmorCompat`, `PalMoreCapabilities`, `PalMoreDiagnostics`).

## Documentation Index

- [[Bend JSON Format|Bend-JSON-Format]] — Schema for scalar, 3-axis vector, `bend.rotation`, `bend.position`, `bend.scale`, `bend.pivot`, and Molang expressions.
- [[Playback & Sync API|Playback-API]] — Server/client playback, `PalMorePlayOptions` fade & mirror sync, named keyframe controllers, and the 9-field payload.
- [[Pose, Socket & Armor API|Pose-and-Socket-API]] — Reading immutable world-space bone snapshots, registering 6DoF sockets, syncing custom armor, and querying capabilities/diagnostics.
- [[Version Matrix|Version-Matrix]] — Supported Minecraft versions (`1.20.1`, `1.21.1`, `26.1.2`, `26.2`, `26.3`), dependencies, and direct download links.

## Authoring with Blockbench

Use the **[PAL Bend Player Tools](https://github.com/kltyton/Pal-bend-player-tools/blob/main/pal_bend_player_tools.js)** Blockbench plugin:

1. Create a `PAL Bend Player Animation` project (or import existing PAL / emote / DragonCore player animations).
2. Animate standard player bones and `*_bend` helper bones inside Blockbench.
3. Export with `PAL: Export Player Animation` — helper bones are converted directly into real `bend` channels.
4. Place the exported JSON under `assets/<namespace>/player_animations/<name>.json`.
