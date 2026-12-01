# Bend JSON 格式

语言：[[English|Bend-JSON-Format]] | **中文**

动画 JSON 放置路径：

```text
assets/<namespace>/player_animations/<文件名>.json
```

运行时动画 ID 为 `<namespace>:<animations 对象里的键名>`。

所有 `bend` 通道都必须直接写在真实玩家骨骼（`torso`、`right_arm`、`left_arm`、`right_leg`、`left_leg`）上，不要将编辑用的虚拟 `*_bend` 辅助骨骼保留在运行时动画 JSON 中。

## 1. 旧版标量写法

完整兼容 Player Animation Library / `playerAnimator` 原有动画，等价于 `[x, 0, 0]`：

```json
{
  "bones": {
    "right_arm": {
      "bend": 35
    }
  }
}
```

## 2. 三轴数组或旧时间轴对象

若 `bend` 对象中不包含 `rotation`、`position`、`scale`、`pivot` 字段，默认按 `bend.rotation` 时间轴解析：

```json
{
  "bones": {
    "torso": {
      "bend": [35, 10, -15]
    },
    "right_arm": {
      "bend": {
        "0.0": { "post": [0, 0, 0] },
        "0.5": { "post": [35, 20, -15] },
        "1.0": { "post": [0, 0, 0] }
      }
    }
  }
}
```

## 3. 完整通道对象（`rotation`、`position`、`scale`、`pivot`）

```json
{
  "bones": {
    "left_arm": {
      "bend": {
        "pivot": [0, -4, 0],
        "rotation": {
          "0.0": { "post": [0, 0, 0] },
          "0.5": { "post": [95, 60, -50] },
          "1.0": { "post": [0, 0, 0] }
        },
        "position": {
          "0.0": { "post": [0, 0, 0] },
          "0.5": { "post": [2, 1, 0] },
          "1.0": { "post": [0, 0, 0] }
        },
        "scale": {
          "0.0": { "post": [1, 1, 1] },
          "0.5": { "post": [1.25, 0.8, 1] },
          "1.0": { "post": [1, 1, 1] }
        }
      }
    }
  }
}
```

### 通道语义与单位

| 通道 | 单位 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `bend.rotation` | 角度 `[x, y, z]` | `[0, 0, 0]` | X 轴沿用原生弯曲路径，Y/Z 轴叠加连续网格变形与法线重算。 |
| `bend.position` | 模型像素（16 px = 1 方块） | `[0, 0, 0]` | 仅偏移弯曲下半段网格，不移动整条四肢或躯干父关节。 |
| `bend.scale` | 倍率 `[sx, sy, sz]` | `[1, 1, 1]` | `1` 为原始尺寸；负缩放自动保持正确面绕序。 |
| `bend.pivot` | 模型像素 `[px, py, pz]` | 骨骼默认支点 | 自定义弯曲变形支点偏移（`1.3.0` 新增）。 |

## 4. 关键帧形式与 Molang 表达式

- 支持 `[x, y, z]`、`{"post": ...}`、`{"pre": ..., "post": ...}`、`{"vector": ...}` 与 `{"value": ...}`。
- 加载时自动按时间戳排序关键帧。
- 支持 Molang 字符串表达式（例如 `"math.sin(query.anim_time * 360) * 25"`），在 `1.21.1`/`26.x` 上通过 PAL Molang 6.2 动态求值，在 `1.20.1` 上由内置 `PalMoreMolang` 求值。
