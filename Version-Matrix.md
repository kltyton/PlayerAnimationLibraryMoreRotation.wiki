# Version & Dependency Matrix

Language: [[Home]] | [[中文主页|Home-zh]]

As of **`1.3.0`**, active maintenance covers **5 Minecraft versions (10 loader targets)**.

## Active Releases (`1.3.0`)

| Minecraft | Loader | Java | Required External Mods | Bundled | Modrinth | CurseForge | GitHub Release |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `1.20.1` | Fabric | 17 | `playerAnimator`, `bendy-lib`, Fabric API | — | [jLMqP2iW](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/jLMqP2iW) | [9948036](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948036) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-fabric-1.20.1-1.3.0.jar) |
| `1.20.1` | Forge | 17 | `playerAnimator`, `bendy-lib` | — | [qogxPVVH](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/qogxPVVH) | [9948037](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948037) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-forge-1.20.1-1.3.0.jar) |
| `1.21.1` | Fabric | 21 | PAL `1.1.6+mc.1.21.1`, Fabric API | Bendable Cuboids `2.0.0+alpha.1`, default EMF models | [oLNbeSdd](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/oLNbeSdd) | [9948038](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948038) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-fabric-1.21.1-1.3.0.jar) |
| `1.21.1` | NeoForge | 21 | PAL `1.1.6+mc.1.21.1` | Bendable Cuboids `2.0.0+alpha.1`, default EMF models | [dsGRtI9L](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/dsGRtI9L) | [9948041](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948041) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-neoforge-1.21.1-1.3.0.jar) |
| `26.1.2` | Fabric | 25 | PAL `1.2.9+mc.26.1`, Fabric API | Bendable Cuboids `2.0.2` | [JJnwlGq9](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/JJnwlGq9) | [9948042](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948042) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-fabric-26.1.2-1.3.0.jar) |
| `26.1.2` | NeoForge | 25 | PAL `1.2.9+mc.26.1` | Bendable Cuboids `2.0.2` | [JjQQDZ88](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/JjQQDZ88) | [9948045](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948045) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-neoforge-26.1.2-1.3.0.jar) |
| `26.2` | Fabric | 25 | PAL `1.2.9+mc.26.2`, Fabric API | Bendable Cuboids `2.0.4` | [8DmDxvCt](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/8DmDxvCt) | [9948046](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948046) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-fabric-26.2-1.3.0.jar) |
| `26.2` | NeoForge | 25 | PAL `1.2.9+mc.26.2` | Bendable Cuboids `2.0.4` | [XPKMqgiA](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/XPKMqgiA) | [9948047](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948047) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-neoforge-26.2-1.3.0.jar) |
| `26.3` | Fabric | 25 | PAL `1.2.9+mc.26.3`, Fabric API | Bendable Cuboids `2.1.0` | [neikHtaW](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/neikHtaW) | [9948049](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948049) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-fabric-26.3-1.3.0.jar) |
| `26.3` | NeoForge | 25 | PAL `1.2.9+mc.26.3` | Bendable Cuboids `2.1.0` | [uuECR0oq](https://modrinth.com/mod/playeranimationlibrarymorerotation/version/uuECR0oq) | [9948050](https://www.curseforge.com/minecraft/mc-mods/player-animation-library-more-rotation/files/9948050) | [JAR](https://github.com/kltyton/PlayerAnimationLibraryMoreRotation/releases/download/v1.3.0/playeranimationlibrarymorerotation-neoforge-26.3-1.3.0.jar) |

## Repository Structure

- Root Gradle project: Minecraft `26.2` (Fabric + NeoForge)
- Independent version projects: `versions/1.20.1/`, `versions/1.21.1/`, `versions/26.1.2/`, `versions/26.3/`
- Archived `1.2.1` projects (`1.21.7`–`1.21.11`, `26.1`, `26.1.1`) remain preserved under `versions/`.
