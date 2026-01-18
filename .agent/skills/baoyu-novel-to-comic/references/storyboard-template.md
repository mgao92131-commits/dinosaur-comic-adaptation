# 小说分镜脚本模板 (Novel Storyboard Template)

针对小说改编漫画的分镜格式，与知识漫画不同的是：
- **忠实原著叙事顺序**
- **对话驱动 + 动作穿插**
- **素材引用自动注入**

## storyboard.md 完整格式

```yaml
---
chapter: [章节编号]
title: "[章节标题]"
style: "[webtoon/manga/realistic]"
aspect_ratio: "[9:16/3:4/4:3]"
page_count: [页数]
character_refs:           # 本章使用的角色参考图
  - shared/characters/sheets/[character].png
  - ...
world_refs:               # 本章使用的世界素材参考图
  - shared/world/architecture/refs/[asset].png
  - shared/world/celestial/refs/[asset].png
  - ...
generated: "YYYY-MM-DD HH:mm"
---

# 第[N]章：[标题] - 分镜脚本

**Global Style Injection**: @style/master-style.md
**Color Script**: @style/color-script.md → Act [N]

---

## Cover (Optional)

**Filename**: 00-cover-[slug].png

**视觉设计**:
- 主体: [封面核心视觉]
- 标题排版: [位置、风格]
- 氛围: [色调、情绪]

**元素**:
- @character: [主要角色]
- @asset: [标志性场景/道具]

**Visual Prompt**:
[在 Phase 3 自动生成]

---

## Page 1 / [N]: [页面标题]

**Filename**: 01-page-[slug].png
**Scene Reference**: Scene [N] from analysis.md
**Narrative Beat**: [本页推进的叙事节点]

### Asset Injection (自动)

```
# 以下内容由系统自动从全局库注入，无需手动编写
@style: [from shared/style/master-style.md]
@color: [from shared/style/color-script.md]
@characters: [from shared/characters/library.md]
@world: [from shared/world/*/library.md]
```

### Panel Layout

**Panel Count**: [N]
**Layout Type**: [vertical-flow / grid / splash / mixed]

#### Panel 1 (Size: [比例], Position: [位置])

**Shot Type**: [establishing / wide / medium / close-up / extreme-close-up]
**Camera Angle**: [eye-level / low-angle / high-angle / bird's-eye / worm's-eye]

**Scene**:
- Time: [时间]
- Location: @[asset-id] (variant: [day/night/...])
- Weather/Atmosphere: [描述]

**Characters**:
- @[character-id]:
  - Position: [前景/中景/背景]
  - Pose: [姿势描述]
  - Expression: [表情]
  - Action: [动作]

**Environment Details**:
- Background: @[asset-id]
- Props: @[prop-id], @[prop-id]
- Lighting: [光照描述]

**Text Elements**:
- Dialogue bubble (@[character-id]): "[对话内容]"
- Narrator box: 「[旁白内容]」
- SFX: [音效文字]

---

#### Panel 2...

---

### Page Transition

**Hook**: [承上启下的元素]
**Next Page Preview**: [下一页的开场]

### Full Page Visual Prompt

```
[Style Prefix - from master-style.md]

[This Page Specific Content]

[Character Consistency - from characters/library.md]

[World Assets - from world/*/library.md]
```

---

## Page 2 / [N]: [页面标题]
...
```

## 条漫特化布局 (Webtoon Layout)

### 垂直流布局原则

```
┌─────────────────────────────────────┐
│  Panel 1: 环境建立 (Establishing)     │
│  - 宽格，展示场景                      │
│  - 可跨越多个 9:16 视口                │
│                                      │
├─────────────────────────────────────┤
│  留白区域 (Gutter)                    │
│  - 控制节奏                           │
│  - 紧张场景: 小留白                    │
│  - 沉重场景: 大留白                    │
├─────────────────────────────────────┤
│  Panel 2: 角色入场                    │
│  - 中景，展示角色                      │
│                                      │
├─────────────────────────────────────┤
│  Panel 3: 对话/动作                   │
│  - 中近景                             │
│  - 气泡垂直错落分布                    │
├─────────────────────────────────────┤
│  Panel 4: 反应/特写                   │
│  - 特写，情绪高光                      │
│                                      │
├─────────────────────────────────────┤
│  [Page Hook - 翻页钩子]               │
│  悬念、问题、动作中断                   │
└─────────────────────────────────────┘
```

### Shot Type 参考

| Shot Type | 构图 | 用途 |
|-----------|------|------|
| Establishing | 大远景，角色如蚂蚁 | 场景建立，史诗感 |
| Wide | 全身 + 环境 | 动作场景，位置关系 |
| Medium | 膝盖以上 | 对话，互动 |
| Close-up | 脸部 + 肩膀 | 情绪，反应 |
| Extreme Close-up | 眼睛/嘴/手 | 关键细节，高张力 |

### 对话气泡布局

```
┌─────────────────────────────────────┐
│                                     │
│   ┌─────────┐                       │
│   │ 角色A   │ ← 左上，先读            │
│   │  台词1  │                        │
│   └────┬────┘                       │
│        │                            │
│        ↓                            │
│              ┌─────────┐            │
│              │ 角色B   │ ← 右中      │
│              │  台词2  │             │
│              └────┬────┘            │
│                   │                 │
│                   ↓                 │
│   ┌─────────┐                       │
│   │ 角色A   │ ← 左下，后读            │
│   │  台词3  │                        │
│   └─────────┘                       │
│                                     │
└─────────────────────────────────────┘

原则：
- 垂直错落，引导视线向下
- 不在同一水平线堆积
- 长对话拆分为连接气泡
- 不遮挡眼睛和鼻吻部
```

## 动作场景分镜

### 高动态序列

```
┌───────────────────┐
│ Panel 1: 蓄力     │  静止 → 紧张
│ (medium shot)     │
├───────────────────┤
│ 紧贴，无留白       │
├───────────────────┤
│ Panel 2: 起跳     │  动 → 速度线
│ (low angle)       │
├───────────────────┤
│ 紧贴               │
├───────────────────┤
│ Panel 3: 冲击     │  Splash 大格
│ (dynamic angle)   │  破格效果
│                   │
│                   │
└───────────────────┘
```

### 情绪递进序列

```
┌───────────────────┐
│ Panel 1: 平静     │
│ (normal framing)  │
├───────────────────┤
│ 中等留白           │
├───────────────────┤
│ Panel 2: 疑惑     │
│ (closer)          │
├───────────────────┤
│ 较大留白           │  ← 时间流逝感
├───────────────────┤
│ Panel 3: 震惊     │
│ (extreme close)   │
│ 眼睛特写           │
├───────────────────┤
│ 巨大留白           │  ← 沉重、震撼
├───────────────────┤
│ Panel 4: 全景     │
│ 渺小的角色         │  ← 情绪释放
└───────────────────┘
```

## 素材引用语法

### 角色引用

```markdown
**Characters**:
- @afsan:                          # 引用 shared/characters/library.md 中的 afsan
  - Position: 前景
  - Pose: 侧身站立，尾巴向左伸展
  - Expression: micro:squint       # 微表情: 眯眼
  - Action: 仰望天空
```

### 场景引用

```markdown
**Location**: @capital-city (variant: night)
# 自动注入 shared/world/architecture/library.md 中 capital-city 的描述
# 同时应用 night 变体的 Prompt 追加
```

### 道具引用

```markdown
**Props**:
- @brass-telescope: 阿夫塞手中
- @bone-dagger: 祭坛上
```

## 翻页策略

| 场景类型 | 翻页位置 |
|----------|----------|
| 对话场景 | 关键回应之前 |
| 动作场景 | 动作最高点/冲击前 |
| 悬疑场景 | 问题抛出后 |
| 情绪场景 | 情绪转折点 |

**翻页钩子示例**:
- 对话: "你知道上帝之脸的真正本质吗？" [翻页]
- 动作: 刀刃向下挥落—— [翻页]
- 悬疑: 门后传来低沉的咆哮... [翻页]
- 情绪: 阿夫塞的瞳孔骤然收缩 [翻页]
