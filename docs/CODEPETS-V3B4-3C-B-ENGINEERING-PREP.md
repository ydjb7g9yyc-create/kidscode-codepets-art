# V3-B4 · 3C-B 分层与工程准备说明

- 基线：3C-A（视觉已接受）
- 目标：让 3C-B 细节图具备进入 3C-C A-pose 三视图、再做分层母版的条件
- 状态：设计准备；未制作分层母版/未绑定

---

## 1. 工程目标

3C-B 不只是“更好看的图”，还要回答：

- 哪些部位未来必须独立分层？
- 哪些部位会成为动作部件？
- 哪些部位需要装备锚点？
- 哪些细节会在 64px/绑定中消失或穿模？

---

## 2. 必须独立分层的部位

```text
head_root
  helmet              陶瓷头盔
  visor_frame         面罩金属框
  face_glass          黑玻璃
  eye_L / eye_R       数字眼睛（独立）
  mouth_display       嘴部光符
  brow / cheek_dots   眉线/腮红点（可选）
  antenna_root/rod/bead
  ear_pod_L/R         侧舱
  neck

torso
  chest_shell
  core_ring
  core_glow
  repair_patch        维修补片
  abdomen
  pelvis

arm_L / arm_R
  shoulder_ball
  upper_arm
  elbow_joint
  forearm
  wrist
  hand
  finger_1..3
  tool_finger         工具指（右手）
  wrench              扳手（HAND 道具，独立）

leg_L / leg_R
  hip_ball
  thigh
  knee
  shin
  ankle
  foot

back
  back_mount
  back_module         工具包/可开合
  tool_slots
```

---

## 3. 动作部件规划

| 动作 | 主要部件 | 工程要求 |
|---|---|---|
| idle | 胸壳/腹、头、眼睛、天线 | 呼吸、眨眼、微动；脚不动 |
| touch | 头、眼、嘴、肩/手、天线 | 眼神/微笑、头靠近、手轻抬 |
| feed | 头、嘴、右臂/手、胸核 | 注视、抬手、进食、满足 |
| play | 躯干、双臂、双腿、天线、粒子 | 重心变化、四肢主动运动 |

工具指/扳手：

- 工具指是 hand 的子骨骼/附件；可替换工具头。
- 扳手是独立 HAND 装备，不作为身体层烘焙。
- 两者不能共用同一层，否则无法换装/做动作。

---

## 4. 装备锚点

```json
{
  "canvas": { "width": 2048, "height": 2048 },
  "pivot": { "x": 0.5, "y": 0.96 },
  "anchors": {
    "head": { "x": 0.5, "y": 0.13, "rotation": 0 },
    "chest": { "x": 0.5, "y": 0.46, "rotation": 0 },
    "back": { "x": 0.5, "y": 0.42, "rotation": 0 },
    "hand_left": { "x": 0.24, "y": 0.62, "rotation": 0 },
    "hand_right": { "x": 0.76, "y": 0.62, "rotation": 0 },
    "feet": { "x": 0.5, "y": 0.94, "rotation": 0 }
  }
}
```

| 槽位 | 锚点 | 注意 |
|---|---|---|
| HEAD | 头顶 | 避开长天线/侧舱；帽饰不穿模 |
| HAND | 右手握持点/左手扳手 | 工具指与扳手互不冲突 |
| BACK | 背部工具包 | 背饰不穿胸壳；模块可开合 |
| FEET | 脚踝/脚背 | 脚饰不遮鞋底 |
| BODY | 胸核护环 | 胸甲留核心窗口 |
| AURA/EFFECT | root | 不遮面部/眼睛 |

---

## 5. 关节与补面

| 关节 | 建议范围 | 补面 |
|---|---|---|
| neck | 点头 -12°..+12°，歪头 -10°..+10° | 10% |
| shoulder | -20°..+110° | 12% |
| elbow | 0°..+120° | 10% |
| wrist | -20°..+30° | 8% |
| hip | -20°..+45° | 12% |
| knee | 0°..+80° | 12% |
| ankle | -15°..+20° | 8% |
| antenna | -25°..+25° | 15% |
| tool_finger | 0°..+90° | 8% |

- 被遮挡侧补画；极限旋转不露洞。
- 3C-A 的白色外壳会遮住关节，3C-B 要适当露出关节球/缝隙，便于绑定。
- 但不要为了可动性把角色变成骨架外露的机械怪。

---

## 6. 透明与边距

3C-A 的问题：

- 57.5% 半透明；仅 96 个完全不透明像素。
- 顶部安全边距 0。

3C-B 要求：

- 2048×2048 或更高；角色四周 8%–12% 安全边距，顶部 ≥8%。
- 透明背景优先；若无法透明，提供纯浅灰/白底 + 明确说明。
- 角色主体 alpha 应接近 255；边缘半透明只用于抗锯齿，不应大面积半透明。
- 深色/彩色背景检查无透底/光晕。
- 64/128/256 缩略检查。

---

## 7. 3C-B → 3C-C 门禁

- [ ] 3C-B 细节图已产出
- [ ] 维修补片/工具指/背模块/胸核/眼睛/材质六项定稿
- [ ] 透明/边距/64px 通过
- [ ] 三视图规格确认
- [ ] 用户确认进入 3C-C A-pose

3C-C 必须：

- 正面/侧面/背面统一
- 中性 A-pose
- 头部/四肢/面罩/眼睛/嘴分层可读
- 装备锚点可校准
- 不改变 3C-B 造型

---

## 8. 当前状态

- 3C-B 图：**待 ChatGPT 产出**
- Agent 未生成、未调用付费服务
- 未做分层母版/绑定/动作/场景
- 3C-A 仍是 `VISUALLY_ACCEPTED_AS_BASELINE`，不是 APPROVED/PRODUCTION
