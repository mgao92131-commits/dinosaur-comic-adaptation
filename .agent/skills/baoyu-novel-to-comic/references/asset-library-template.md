# 素材库模板 (Asset Library Template)

全局素材库用于确保跨章节的视觉一致性。每个素材只需定义一次，即可在所有章节中复用。

## 素材类型

| 目录 | 类型 | 示例 |
|------|------|------|
| `shared/characters/` | 角色 | 阿夫塞、萨理德、迪博 |
| `shared/world/architecture/` | 建筑 | 首都、神殿、望远镜塔 |
| `shared/world/landscape/` | 地貌 | 黑沙滩、火山锥、大河 |
| `shared/world/celestial/` | 天体 | 上帝之脸、众月、日落 |
| `shared/world/props/` | 道具 | 望远镜、星盘、祭刀 |
| `shared/world/vehicles/` | 载具 | 帆船、轿子 |

## library.md 标准格式

```markdown
# [类别名称]素材库 ([Category] Asset Library)

> **全局风格注入**: 本库中所有素材生成时自动应用 `shared/style/master-style.md`

---

## [素材名称] ([English Name])

- **ID**: `[kebab-case-id]`
- **首次出现**: 第[N]章
- **参考图**: `refs/[id].png`
- **状态**: ✓ 已生成参考图 / ⚠️ 待生成

### 原文描述

> "[从小说中摘录的相关描述]"

### 设计说明

[补充的设计细节，如原文未明确的部分]

### Prompt 关键词

```
[英文关键词，逗号分隔]
[这些关键词会自动注入使用此素材的所有页面 Prompt]
```

### 变体 (Variants)

| 变体 ID | 描述 | Prompt 追加 |
|---------|------|-------------|
| day | 白天版本 | `bright blue-white sunlight, cold indigo shadows` |
| night | 夜晚版本 | `torchlit warm orange glow, violet rim light from gas giant` |
| dawn | 黎明版本 | `purple and blood-red Turner sky, sulfur smoke` |
| storm | 风暴版本 | `dark clouds, rain, dramatic lightning` |

### 使用记录

| 章节 | 页面 | 变体 |
|------|------|------|
| Ch.1 | 01-page-capital-dawn | dawn |
| Ch.1 | 05-page-night-sky | night |
| ... | ... | ... |

---

## [下一个素材]
...
```

---

## 角色库特殊格式

`shared/characters/library.md` 包含额外字段:

```markdown
# 角色素材库 (Character Library)

> **生物学参考**: `shared/characters/biology.md`
> **全局风格**: `shared/style/master-style.md`

---

## [角色名] ([Romanized Name])

- **ID**: `[character-id]`
- **首次出现**: 第[N]章
- **参考图**: `sheets/[id].png`
- **角色类型**: [主角/配角/反派/导师/路人]

### 核心概念

**一句话概括**: [角色的视觉核心概念]

### 体态特征

- **身形**: [描述]
- **姿态**: [描述]
- **在画面中的占位**: [垂直的线条 / 圆润的块面 / etc.]

### 面部特征

- **眼睛**: [描述]
- **鼻吻部**: [描述]
- **垂肉**: [描述]
- **独特标记**: [疤痕、纹饰、老年斑等]

### 装束与道具

- **默认装束**: [描述]
- **标志性道具**: [描述]
- **色彩**: [主色调]

### 表情系统

| 情绪 | 眼睛 | 鼻吻部 | 垂肉 |
|------|------|--------|------|
| 平静 | 瞬膜微闭 | 自然绿 | 松弛 |
| 思考 | 瞬膜半闭 | 自然绿 | 轻微收缩 |
| 撒谎 | 回避 | 钴蓝色 | 紧张 |
| 愤怒 | 瞳孔收缩 | 充血红 | 膨胀 |
| 恐惧 | 瞳孔放大 | 苍白 | 颤抖 |

### 年龄变体 (如适用)

| 时期 | 年龄 | 外观变化 |
|------|------|----------|
| 少年 | 14 | 皮肤紧致光滑，无纹饰 |
| 成年 | 25 | 略有风化，获得学徒纹饰 |
| 中年 | 40 | 明显磨损，伤疤累积 |

### Prompt 关键词

```
[完整的英文 Prompt，用于图像生成]
```

### 光照建议

- **求真场景**: Cold blue starlight, highlighting his pursuit of truth
- **教条场景**: Warm candlelight, shadowy and oppressive
- **冲突场景**: Mixed lighting, harsh contrasts

---
```

---

## 世界素材分类指南

### architecture/ (建筑)

包含所有人造结构：
- 城市 (capital-city, port-town)
- 建筑物 (temple, palace, observatory)
- 室内 (throne-room, salid-chamber)
- 结构细节 (bone-arch, brass-door)

### landscape/ (地貌)

自然地形与生态：
- 地形 (volcanic-cone, black-sand-beach)
- 水体 (great-river, ocean)
- 植被 (fern-plains, dead-forest)
- 特殊地点 (hunting-grounds)

### celestial/ (天体)

天空与宇宙元素：
- 天体 (face-of-god, big-one-moon, slow-one-moon)
- 天象 (alien-sunset, night-sky, planetary-rings)
- 气象 (volcanic-smoke, storm-clouds)

### props/ (道具)

角色使用或场景中的物品：
- 工具 (brass-telescope, astrolabe)
- 武器 (bone-dagger, obsidian-blade)
- 日常 (scrolls, leather-harness)
- 仪式 (sacrificial-altar)

### vehicles/ (载具)

交通工具：
- 船只 (dastur-sailing-ship)
- 陆运 (palanquin, cart)

---

## 素材状态管理

| 状态 | 符号 | 说明 |
|------|------|------|
| 已完成 | ✓ | library.md 定义完整 + 参考图已生成 |
| 待补充 | ⚠️ | library.md 定义完整，参考图未生成 |
| 新发现 | 🆕 | 章节分析中发现，需添加定义 |
| 已弃用 | ✗ | 不再使用，保留记录 |

---

## 素材一致性保障

### 参考图生成原则

1. **首次生成后锁定**: 一旦生成参考图，后续使用该素材时必须传入参考图
2. **变体共享核心特征**: day/night 等变体改变光照，但核心结构不变
3. **Session 共享**: 同一类素材使用相同 sessionId 前缀

### Prompt 注入顺序

```
1. shared/style/master-style.md     # 全局画风
2. shared/style/color-script.md     # 当前幕色彩
3. 素材 library.md 中的关键词        # 素材核心特征
4. 素材变体的追加关键词              # 变体特定修改
5. 页面特定内容                      # 本页特殊需求
```

### 冲突解决

当页面需求与素材定义冲突时：
- 页面特定内容**覆盖**素材默认设置
- 但**不应改变**素材的核心识别特征
- 记录偏离情况，供后续检查
