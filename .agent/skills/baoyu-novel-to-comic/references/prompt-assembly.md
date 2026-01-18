# Prompt 组装指南 (Prompt Assembly Guide)

本文档说明如何从多个来源自动组装完整的图像生成 Prompt。

## 组装流程

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 1: 全局画风前缀                                                     │
│  ─────────────────────────                                               │
│  来源: shared/style/master-style.md                                       │
│  内容: 画风定义、技法关键词、质量标签                                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 2: 色彩脚本                                                        │
│  ─────────────────────────                                               │
│  来源: shared/style/color-script.md → 当前幕/情绪                         │
│  内容: 主色调、光照风格、情绪色彩                                           │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 3: 场景素材                                                        │
│  ─────────────────────────                                               │
│  来源: shared/world/*/library.md → 匹配的素材 ID                          │
│  内容: 场景描述、Prompt 关键词、变体追加                                    │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 4: 角色描述                                                        │
│  ─────────────────────────                                               │
│  来源: shared/characters/library.md → 出场角色                            │
│  内容: 角色外观、表情、动作描述                                             │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 5: 页面特定内容                                                     │
│  ─────────────────────────                                               │
│  来源: storyboard.md → 当前页面                                           │
│  内容: 构图、镜头、具体动作、文字元素                                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  Step 6: 一致性提醒                                                       │
│  ─────────────────────────                                               │
│  内容: 角色识别特征重申、素材核心特征重申                                    │
└─────────────────────────────────────────────────────────────────────────┘
```

## 完整 Prompt 结构

```markdown
## [页面标识] Prompt

### Style Prefix (from master-style.md)

Painterly Webtoon Epic, Immersive Sci-Fi, European Graphic Novel Art,
Oil Painting Texture, Atmospheric Lighting, Vertical Composition.
Style of Blacksad, Style of Dinotopia, Rich color palette,
Textured brushstrokes, Chiaroscuro, Volumetric lighting.
Vertical webtoon format, 9:16 aspect ratio.

### Color Script (from color-script.md)

Act 1 - Faith and Oppression: Dusty yellow, bone white, olive green.
Tight, rectangular layouts.
Warm candlelight interiors vs cold alien daylight exteriors.

### Scene Assets (from world/*/library.md)

**Location: @capital-city (variant: dawn)**
Black basalt walls, pointed narrow arches, mega-fauna bone pillars,
brass door fixtures with verdigris patina, torch-lit orange glow,
organic crowded layout, termite-mound density, no wood.
Purple and blood-red Turner sky, sulfur smoke from volcanic cone.

### Characters (from characters/library.md)

**@afsan:**
Young, extremely slender and wiry build. Vertical posture emphasizes height.
Large, inquisitive solid black eyes. Developing "Student's Squint".
Smooth, unblemished green scales. Simple worn leather harness with brass telescope.
Cold Blue/White Starlight illumination.

### Page Specific Content (from storyboard.md)

**Panel Layout:** Single vertical splash, 3 viewport heights
**Camera:** Low angle, looking up at telescope tower
**Composition:**
- Foreground: Afsan's back, tail curving upward as visual guide
- Midground: Layered basalt buildings, narrow streets
- Background: Telescope tower silhouette against dawn sky
- Sky: Face of God (gas giant) occupying 1/3 of frame, orange storm bands

**Action:** Afsan gazing upward in anticipation
**Expression:** Eyes wide with curiosity, nictitating membrane fully open

**Text Elements:**
- Narrator box (bottom): 「首都。空气中弥漫着体臭和期待。」

### Consistency Reminder

MAINTAIN EXACT APPEARANCES:
- Afsan: Green scales, slender build, student squint, simple leather harness
- Capital City: Black basalt, bone pillars, narrow pointed arches, no wood
- Face of God: Orange/ochre storm bands, giant presence dominating sky
```

## 素材引用解析

### @asset-id 语法

```markdown
@capital-city              # 使用默认变体
@capital-city (day)        # 使用 day 变体
@capital-city (variant: night, mood: tense)  # 多参数
```

### 解析为

```javascript
{
  assetId: "capital-city",
  source: "shared/world/architecture/library.md",
  variant: "day",
  baseKeywords: "Black basalt walls, pointed narrow arches...",
  variantKeywords: "Blue-white daylight, cold indigo shadows",
  refImage: "shared/world/architecture/refs/capital-city.png"
}
```

## 角色表情系统

### @character:expression 语法

```markdown
@afsan:neutral           # 平静表情
@afsan:squint            # 眯眼思考
@afsan:lie               # 撒谎（鼻吻变蓝）
@afsan:rage              # 愤怒（垂肉充血）
```

### 自动注入表情描述

```
@afsan:lie →
"Nictitating membrane flickering nervously, snout tip flushing cobalt blue,
avoiding direct eye contact, dewlap slightly tense."
```

## 光照系统

### 自动光照匹配

根据场景类型自动选择光照描述：

| 场景类型 | 光照关键词 |
|----------|-----------|
| 室内-神殿 | Warm candlelight, up-lighting casting ominous shadows |
| 室内-普通 | Torch-lit, warm orange glow, flickering shadows |
| 室外-白天 | Blue-white sunlight, cold indigo shadows |
| 室外-黎明 | Purple and blood-red sky, sulfur smoke |
| 室外-夜晚 | Starlight, violet rim light from gas giant |

### 手动覆盖

```markdown
**Lighting Override:** Dramatic side-lighting, half face in shadow
```

## 文字元素处理

### 对话气泡

```markdown
**Dialogue (@salid):** "让我看看你的眼睛。"
→ Oval speech bubble, papyrus texture, handwritten style font
→ Position: Near character's head, not blocking eyes or snout
```

### 撒谎对话

```markdown
**Dialogue (@salid, lying):** "我相信你说的每一个字。"
→ Speech bubble with cobalt blue edge glow
→ Slight glitch effect on text
```

### 旁白框

```markdown
**Narrator:** 「首都。空气中弥漫着体臭和期待。」
→ Rectangular box, edge-mounted
→ Time/location establishment style
```

### 音效 (SFX)

```markdown
**SFX:** *ROAR* (infrasound)
→ Large, rough red text directly on image layer
→ No bubble frame, shattering panel edges
```

## 分辨率与尺寸

### 竖屏条漫 (9:16)

```
Base: 1080 x 1920 px (单屏)
Extended: 1080 x 3840 px (双屏高度)
Maximum: 1080 x 5760 px (三屏高度)
```

### 传统页漫 (3:4)

```
Base: 1536 x 2048 px
```

## 质量标签

根据内容重要性自动添加质量标签：

| 页面类型 | 质量标签 |
|----------|----------|
| 封面 | `masterpiece, best quality, highly detailed` |
| 关键场景 | `best quality, detailed background` |
| 过渡页 | `good quality` |
| 动作页 | `dynamic composition, motion blur` |

## Session ID 管理

```
novel-{slug}-ch{N}-{timestamp}

示例:
novel-quintaglio-ch1-20260118
novel-quintaglio-ch1-20260118-page05  # 单页重新生成时
```

同一章节的所有页面共享 session 前缀，确保视觉一致性。
