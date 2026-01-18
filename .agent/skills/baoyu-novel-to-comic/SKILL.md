---
name: baoyu-novel-to-comic
description: Novel to comic converter with global asset library. Converts novel chapters to comics while maintaining visual consistency across characters, architecture, landscapes, celestial bodies, and props. Use when user asks to create "小说漫画", "章节漫画", "novel comic", "chapter to comic", or "novel adaptation".
---

# Novel to Comic Converter

将小说章节自动转换为漫画，全书共享角色库和世界观设定。

## Usage

```bash
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt
/baoyu-novel-to-comic --init                    # 初始化项目（首次使用）
/baoyu-novel-to-comic --chapter 1               # 按章节编号生成
```

## Options

| Option | Values |
|--------|--------|
| `--init` | 初始化项目，创建 shared/ 目录结构 |
| `--chapter` | 指定章节编号 (自动查找对应文件) |
| `--step` | 执行到指定阶段后停止 (见下表) |
| `--style` | webtoon (default), manga, realistic, custom |
| `--aspect` | 9:16 (default, webtoon), 3:4 (portrait), 4:3 (landscape) |
| `--pages` | auto (default), 或指定页数 |
| `--skip-existing` | 跳过已生成的章节 |

### 分步执行 (`--step`)

允许只执行工作流的部分阶段，便于检查中间结果或手动调整后继续。

| `--step` 值 | 执行内容 | 输出 |
|-------------|----------|------|
| `0` 或 `init` | Phase 0: 项目初始化 | `shared/` 目录结构 |
| `1` 或 `analyze` | Phase 1: 章节分析 | `analysis.md` |
| `2` 或 `storyboard` | Phase 1-2: 分析 + 分镜 | `analysis.md`, `storyboard.md` |
| `3` 或 `images` | Phase 1-3: 分析 + 分镜 + 图像 | 上述 + `*.png` |
| `4` 或 `pdf` | Phase 1-4: 完整流程 | 上述 + `chapter-N.pdf` |
| (默认) | 完整流程 | 所有输出 |

**示例**:

```bash
# 只执行章节分析，生成 analysis.md 后停止
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt --step 1

# 或使用名称
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt --step analyze

# 执行到分镜脚本，不生成图像
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt --step storyboard

# 从现有 storyboard.md 继续生成图像（跳过分析）
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt --resume 3
```

### 断点续做 (`--resume`)

从指定阶段继续执行（假设之前的阶段已完成）:

| `--resume` 值 | 从哪里继续 | 前提条件 |
|---------------|-----------|----------|
| `2` | 从分镜开始 | `analysis.md` 已存在 |
| `3` | 从图像生成开始 | `storyboard.md` 已存在 |
| `4` | 仅合并 PDF | 图像已生成 |

**示例**:

```bash
# 手动修改了 storyboard.md 后，从图像生成继续
/baoyu-novel-to-comic chapters/Chapter1/第1章.txt --resume 3
```

## Project Structure

本技能要求特定的项目结构。首次使用时会自动检测并帮助创建。

```
[novel-project]/
├── 📂 shared/                           # 全局共享资源（跨章节）
│   │
│   ├── 📂 style/                        # 风格系统
│   │   ├── master-style.md              # 核心画风指南
│   │   └── color-script.md              # 全书色彩脚本（按幕/情绪）
│   │
│   ├── 📂 characters/                   # 角色库
│   │   ├── library.md                   # 角色描述与 Prompt 模板
│   │   ├── biology.md                   # 生物特征（如适用）
│   │   └── 📂 sheets/                   # 角色参考图
│   │       └── *.png
│   │
│   └── 📂 world/                        # 世界素材库
│       ├── overview.md                  # 世界观总览
│       │
│       ├── 📂 architecture/             # 建筑素材
│       │   ├── library.md
│       │   └── 📂 refs/
│       │
│       ├── 📂 landscape/                # 地貌素材
│       │   ├── library.md
│       │   └── 📂 refs/
│       │
│       ├── 📂 celestial/                # 天空与星体
│       │   ├── library.md
│       │   └── 📂 refs/
│       │
│       ├── 📂 props/                    # 道具素材
│       │   ├── library.md
│       │   └── 📂 refs/
│       │
│       └── 📂 vehicles/                 # 载具（船、轿子等）
│           ├── library.md
│           └── 📂 refs/
│
├── 📂 chapters/
│   └── 📂 Chapter N/
│       ├── 第N章.txt                    # 章节原文
│       └── 📂 comic/                    # 本章漫画输出
│           ├── analysis.md              # 章节分析
│           ├── storyboard.md            # 分镜脚本
│           ├── new-characters.md        # 本章新登场角色（如有）
│           ├── 📂 prompts/
│           ├── *.png                    # 漫画页面
│           └── chapter-N.pdf
│
└── full-comic.pdf                       # 合并全书 PDF
```

## Script Directory

**Agent Execution Instructions**:
1. Determine this SKILL.md file's directory path as `SKILL_DIR`
2. Script path = `${SKILL_DIR}/scripts/<script-name>.ts`
3. Replace all `${SKILL_DIR}` in this document with the actual path

**Script Reference**:
| Script | Purpose |
|--------|---------|
| `scripts/merge-to-pdf.ts` | Merge comic pages into PDF |

## Workflow

### Phase 0: Project Initialization (首次使用)

检测项目结构，如缺少 `shared/` 目录则进入初始化流程。

**检测逻辑**:
1. 检查 `shared/` 目录是否存在
2. 如不存在，检查项目根目录是否有可迁移的文件（如已有的风格指南、角色文件）
3. 引导用户完成初始化

**初始化步骤**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  1. 创建目录结构                                                          │
│  ─────────────────────────                                               │
│  shared/style/                                                            │
│  shared/characters/sheets/                                                │
│  shared/world/architecture/refs/                                          │
│  shared/world/landscape/refs/                                             │
│  shared/world/celestial/refs/                                             │
│  shared/world/props/refs/                                                 │
│  shared/world/vehicles/refs/                                              │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  2. 迁移现有文件（如有）                                                   │
│  ─────────────────────────                                               │
│  检测常见文件名并提示迁移:                                                  │
│  - *_comic_style.md → shared/style/master-style.md                       │
│  - *_prompts.md, character*.md → shared/characters/library.md            │
│  - *_skin*.md, *_biology*.md → shared/characters/biology.md              │
│  - *_world*.md → 拆分至 shared/world/ 各子目录                            │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│  3. 生成核心参考图                                                        │
│  ─────────────────────────                                               │
│  基于 library.md 内容，为关键素材生成参考图:                                 │
│  - 主要角色 → shared/characters/sheets/                                   │
│  - 核心场景（首都、神殿等）→ shared/world/architecture/refs/               │
│  - 天空/星体 → shared/world/celestial/refs/                               │
└─────────────────────────────────────────────────────────────────────────┘
```

### Phase 1: Chapter Analysis → `analysis.md`

读取章节原文，进行深度分析。

**Actions**:
1. 读取章节原文
2. **场景划分 (Scene Breakdown)**:
   - 识别所有场景切换点
   - 记录每个场景: 时间、地点、人物、情绪基调
3. **对话提取 (Dialogue Extraction)**:
   - 提取所有对话
   - 标注说话者
   - 简化为漫画气泡适用的长度
4. **动作提取 (Action Beats)**:
   - 识别关键动作描写
   - 标注动作的视觉表现力（高/中/低）
5. **新角色检测**:
   - 识别本章首次出现的角色
   - 如有新角色，创建 `new-characters.md` 并提示更新全局角色库
6. **素材引用标记**:
   - 识别场景中使用的建筑、地貌、道具等
   - 匹配 `shared/world/` 中的素材 ID
   - 如有未定义素材，标记为 `@undefined` 待补充
7. **页数推荐**:
   - 基于场景数量和对话密度计算
   - 短章节 (< 3000字): 4-6 页
   - 中等章节: 7-10 页
   - 长章节 (> 8000字): 11-15 页

**analysis.md Format**:

```yaml
---
chapter: 1
title: "第一章 萨理德"
source_file: "第1章.txt"
word_count: 5200
scene_count: 4
dialogue_count: 23
recommended_pages: 8
new_characters: ["萨理德"]
undefined_assets: ["telescope-tower"]
generated: "YYYY-MM-DD HH:mm"
---

## 场景列表 (Scene Breakdown)

### Scene 1: 首都清晨
- **时间**: 黎明
- **地点**: @capital-city
- **人物**: 阿夫塞
- **情绪**: 期待、紧张
- **关键动作**:
  - 阿夫塞穿过拥挤的街道
  - 仰望望远镜塔楼
- **光照**: 蓝白阳光，冷调

### Scene 2: 萨理德的房间
- **时间**: 上午
- **地点**: @temple-interior (变体: salid-chamber)
- **人物**: 阿夫塞, 萨理德
- **情绪**: 压抑、威严
- **关键动作**:
  - 萨理德无法站立，只能躺在斜板上
  - 阿夫塞行礼
- **光照**: 昏暗烛光

...

## 对话提取 (Dialogues)

| # | 说话者 | 原文 | 漫画简化版 |
|---|--------|------|-----------|
| 1 | 萨理德 | "你就是新来的学徒？让我看看你的眼睛。" | "新学徒？让我看看你的眼睛。" |
| 2 | 阿夫塞 | "是的，占星师大人。我叫阿夫塞。" | "是的，大人。我叫阿夫塞。" |
...

## 新角色

### 萨理德 (Salid)
- **首次出现**: Scene 2
- **描述**: 极度肥胖的宫廷占星师，无法站立...
- **状态**: ⚠️ 需添加至 shared/characters/library.md

## 引用素材

| 素材 ID | 类型 | 状态 |
|---------|------|------|
| capital-city | architecture | ✓ 已定义 |
| telescope-tower | architecture | ⚠️ 未定义 |
| face-of-god | celestial | ✓ 已定义 |
```

### Phase 2: Auto Storyboard → `storyboard.md`

基于分析结果，全自动生成分镜脚本。

**分镜原则**:
1. **忠实原著叙事**: 按原文顺序，不重构
2. **场景=页面**: 通常一个场景对应 1-2 页
3. **对话密度控制**: 每页不超过 5 个对话气泡
4. **动作优先**: 高视觉表现力的动作应占大格
5. **情绪转折=翻页**: 情绪突变时使用页面切换

**自动注入流程**:
```
每个分镜格自动组合以下元素:
1. shared/style/master-style.md → 全局画风
2. shared/style/color-script.md → 当前幕的色彩脚本
3. shared/characters/library.md → 出场角色描述
4. shared/world/*/library.md → 场景素材描述
5. 章节特定内容 → 动作、表情、对话
```

**storyboard.md Format**:

参考 `references/storyboard-template.md`，但针对小说适配:

```yaml
---
chapter: 1
title: "萨理德"
style: "webtoon"
aspect_ratio: "9:16"
page_count: 8
character_refs:
  - shared/characters/sheets/afsan.png
  - shared/characters/sheets/salid.png
world_refs:
  - shared/world/architecture/refs/capital-city.png
  - shared/world/celestial/refs/face-of-god.png
generated: "YYYY-MM-DD HH:mm"
---

# 第一章：萨理德 - 分镜脚本

---

## Page 1 / 8: 首都黎明

**Filename**: 01-page-capital-dawn.png
**Scene Reference**: Scene 1
**Assets**:
  - @bg: capital-city (day)
  - @celestial: face-of-god (dawn, low on horizon)

### Panel 1 (全屏高度竖图)

**构图**: 垂直长格，自下而上
**摄像机**: 低角度仰视
**内容**:
  - 前景: 阿夫塞的背影，尾巴形成视觉引导线向上
  - 中景: 层叠的玄武岩建筑，狭窄街道
  - 远景: 望远镜塔楼剪影
  - 天空: 上帝之脸占据 1/3 画面，橙色风暴条纹

**角色描述** (自动注入):
> @afsan: 年轻、极度瘦削，绿色皮肤，穿着简单皮革挽具...

**场景描述** (自动注入):
> @capital-city: 黑色玄武岩墙壁，尖窄拱门，巨型生物骨骼作为立柱...

**文字元素**:
- 旁白框: 「首都。空气中弥漫着体臭和期待。」

**Visual Prompt**:
[完整 Prompt 将在 Phase 3 自动生成]

---

## Page 2 / 8: 进入神殿

**Filename**: 02-page-entering-temple.png
...
```

### Phase 3: Generate Images

**For each page**:
1. 组装完整 Prompt:
   - 画风前缀 (from master-style.md)
   - 色彩脚本 (from color-script.md)
   - 角色描述 (from characters/library.md)
   - 场景素材 (from world/*/library.md)
   - 页面特定内容 (from storyboard.md)
2. 保存 Prompt 至 `prompts/NN-page-*.md`
3. 调用图像生成技能
4. **Session 管理**: 使用 `novel-{slug}-ch{N}` 作为 sessionId 前缀

**Image Generation Skill Selection**:
- Check available image generation skills
- If multiple skills available, ask user preference

**Character/Asset Reference Handling**:
- If skill supports reference image: pass `shared/characters/sheets/*.png` and `shared/world/*/refs/*.png`
- If skill does NOT support reference: include full text descriptions in prompt

### Phase 4: Merge to PDF

After all images generated:

```bash
npx -y bun ${SKILL_DIR}/scripts/merge-to-pdf.ts <comic-dir>
```

Creates `chapter-N.pdf` with all pages as full-page images.

### Phase 5: Completion Report

```
Chapter Comic Complete!
Chapter: [N] | Title: [title] | Pages: [count] | Style: [style]
Location: [path]
✓ analysis.md
✓ storyboard.md
✓ 01-page-*.png ... NN-page-*.png
✓ chapter-N.pdf

New assets detected:
- ⚠️ telescope-tower (architecture) - 需补充至全局库

Sessions used: novel-quintaglio-ch1-*
```

---

## Asset Library Format

### library.md 标准格式

每个素材库 (`shared/world/*/library.md`) 使用统一格式:

```markdown
# [类别]素材库 ([Category] Asset Library)

## [素材名称] ([Asset Name])

- **ID**: `[kebab-case-id]`
- **首次出现章节**: [N]
- **参考图**: `refs/[id].png`

### 描述

> [原文中的描述或设计说明]

### Prompt 关键词

```
[逗号分隔的英文关键词，用于注入 AI 图像生成 Prompt]
```

### 变体

| 变体 | 描述 | Prompt 追加 |
|------|------|-------------|
| day | 白天 | `Blue-white daylight, cold indigo shadows` |
| night | 夜晚 | `Torchlit orange, violet rim light` |
| storm | 风暴 | `Dark clouds, rain, dramatic lighting` |

---

## [下一个素材]
...
```

---

## Page Modification

### Edit Single Page

1. Identify page to edit (e.g., `03-page-temple.png`)
2. Update prompt in `prompts/03-page-temple.md`
3. Regenerate image using same session ID
4. Regenerate PDF

### Add New Page

1. Specify insertion position
2. Create new prompt with appropriate slug
3. Generate new page image
4. **Renumber files**: All subsequent pages increment NN by 1
5. Update `storyboard.md`
6. Regenerate PDF

### Delete Page

1. Remove image file and prompt file
2. **Renumber files**: All subsequent pages decrement NN by 1
3. Update `storyboard.md`
4. Regenerate PDF

---

## Merge Full Book

After multiple chapters are complete:

```bash
/baoyu-novel-to-comic --merge-all
```

Merges all chapter PDFs into `full-comic.pdf`.

---

## References

Detailed templates and guidelines in `references/` directory:
- `analysis-template.md` - Chapter analysis format
- `storyboard-template.md` - Storyboard structure for novels
- `asset-library-template.md` - Asset library format
- `prompt-assembly.md` - How prompts are assembled from multiple sources
