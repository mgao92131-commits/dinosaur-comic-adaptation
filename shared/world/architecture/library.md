# 建筑素材库 (Architecture Asset Library)

> **全局风格注入**: 本库中所有素材生成时自动应用 `shared/style/master-style.md`

---

## 首都 (Capital City)

- **ID**: `capital-city`
- **首次出现**: 第1章
- **参考图**: `refs/capital-city.png`
- **状态**: ⚠️ 待生成参考图

### 原文描述

> "他肯定自己永远都不会适应这儿让人头晕目眩的、可怕的学徒生活，不能适应那些阴沉着脸的皇家卫兵，还有成百上千的人——十多个人挤在一个地方！"
> "拥挤，充满体臭"

### 设计说明

本世界处于类似伽利略时代的前工业社会，且**严重缺乏木材**。

**材质美学**:
- **基材**: 黑色玄武岩 (Black Basalt) 与灰白石灰岩
  - 视觉质感: 沉重、粗粝，带有火山岩的多孔质感
- **结构件**: 巨型生物骨骼 (Mega-fauna Bones)
  - 应用: 利用雷兽（蜥脚类）的巨大肋骨作为拱门，股骨作为立柱
  - 质感: 骨头表面呈陈旧的抛光感（象牙黄/褐黄色），与黑色石材形成强烈的明暗对比
- **装饰与构件**: 黄铜/青铜 (Brass/Bronze)
  - 应用: 大门、窗格、工具、精密仪器
  - 质感: 铜件上应有绿色的氧化痕迹（Verdigris），体现"腐蚀美学"与历史感

**形态与空间**:
- **去人类化设计**: 尖窄拱门，拒绝人类的直角矩形。门窗设计为又高又窄的尖拱形，以适应恐龙水平体态下的颈部活动及尾巴空间
- **有机拥挤感**: 街道狭窄、蜿蜒，建筑如白蚁穴般层叠错落，体现高密度的社会压力与有机生长的混乱感
- **照明**: 主要依靠火炬 (Torches)，产生跳跃的暖橙色光影

### Prompt 关键词

```
Black basalt walls, grey-white limestone, pointed narrow arches, 
mega-fauna bone pillars (sauropod ribs as arches, femurs as columns), 
ivory-yellow polished bone texture, brass door fixtures with verdigris patina, 
torch-lit orange glow, organic crowded layout, termite-mound density, 
winding narrow streets, no wood, pre-industrial society, 
Galileo-era technology level, oppressive density
```

### 变体

| 变体 ID | 描述 | Prompt 追加 |
|---------|------|-------------|
| day | 白天 | `Blue-white sunlight, cold indigo shadows, harsh contrast` |
| night | 夜晚 | `Torchlit warm orange glow, dancing shadows, violet rim light from gas giant` |
| dawn | 黎明 | `Purple and blood-red sky, sulfur smoke, awakening city` |
| crowded | 拥挤场景 | `Dense crowd of dinosaurs, uncomfortable proximity, body heat visible` |

### 使用记录

| 章节 | 页面 | 变体 |
|------|------|------|
| Ch.1 | (待生成) | dawn |

---

## 神殿内部 (Temple Interior)

- **ID**: `temple-interior`
- **首次出现**: 第1章（回忆）
- **参考图**: `refs/temple-interior.png`
- **状态**: ⚠️ 待生成参考图

### 原文描述

> 萨理德的房间，占星大师的居所

### 设计说明

- 延续首都建筑风格
- 更加阴暗、压抑
- 烛光为主要光源（教条之光）
- 可能有天文仪器装饰

### Prompt 关键词

```
Dark temple interior, black basalt walls, bone structural elements,
heavy brass astronomical instruments, candlelit warm orange glow,
up-lighting casting ominous shadows, oppressive atmosphere,
religious iconography, ceremonial space, vaulted pointed arches,
dust motes in candlelight, incense smoke
```

### 变体

| 变体 ID | 描述 | Prompt 追加 |
|---------|------|-------------|
| salid-chamber | 萨理德的房间 | `Wooden incline bench for immobile occupant, scrolls and star charts, cluttered with instruments` |
| ceremonial | 仪式场景 | `Ceremonial lighting, multiple candles, formal arrangement` |

---

## 望远镜塔楼 (Telescope Tower)

- **ID**: `telescope-tower`
- **首次出现**: 第1章（远景）
- **参考图**: `refs/telescope-tower.png`
- **状态**: ⚠️ 待生成参考图

### 原文描述

> 阿夫塞仰望望远镜塔楼

### 设计说明

- 高耸的天文观测塔
- 利用竖屏条漫的垂直构图
- 象征求真与突破

### Prompt 关键词

```
Tall observatory tower, bone structural ribs, brass-rimmed aperture,
black basalt base, star-watching platform, vertical grandeur,
low angle view, reaching toward sky, astronomical purpose,
pre-industrial telescope housing, spiral structure
```

### 变体

| 变体 ID | 描述 | Prompt 追加 |
|---------|------|-------------|
| silhouette | 剪影 | `Silhouetted against sunset/dawn sky, dramatic outline` |
| night | 夜间观测 | `Starlit, observation in progress, warm light from aperture` |
