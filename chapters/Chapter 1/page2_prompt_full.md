# Page 2: 异星日落 - 整页合成提示词 (Full Page Prompt)

> **目标**: 将三个Panel合成为一张完整的竖屏条漫页面 (Vertical Webtoon Page)

---

## 🎨 整页合成提示词 (Single Image Prompt)

```
**(Vertical Webtoon Comic Page, 9:16 Aspect Ratio, Three Panels Layout)**. A comic page from a sci-fi dinosaur graphic novel, Moebius style, Seinen manga aesthetic.

**PANEL 1 (Top, Wide Landscape Format):**
An **alien sunset** on a prehistoric volcanic planet. The sun is a **distorted, fat oval shape** due to atmospheric refraction. The sky is a **psychedelic spectrum**: deep crimson at the horizon, transitioning to violet, then deep indigo at the top. Clouds are **neon magenta** with thick oil-painting brushstrokes. Silhouettes of jagged **black basalt rocks** in the foreground. Sulfur haze tints the lower atmosphere.

**PANEL 2 (Middle, Main Character Shot):**
**Afsan** (young theropod dinosaur, very thin and bony build, **sleek green scales**, pristine skin texture) standing on a porous black basalt rock, stretching comfortably. Horizontal posture with long heavy tail extending for counter-balance. Three-toed feet gripping rock. Wearing leather harness with scrolls and brass astrolabe. Jaw slightly open. **Comic sound effect text "咔哒 咔哒" (Click-Click)** near his head in hand-drawn bold font. Bathed in warm purple-red alien sunset light with cool blue shadows underneath.

**PANEL 3 (Bottom, Extreme Close-up):**
Extreme close-up of **Afsan's eye**. The eyeball is a solid **wet black obsidian sphere**, highly reflective, with a semi-transparent nictitating membrane at the corner. The eye reflects the distorted oval sun and purple-red horizon. Tiny **granular green scales** surround the eye with pristine texture. **Narration caption box** with parchment texture at the bottom containing Chinese text: **"但阿夫塞喜欢日落，不只为了色彩... 而是因为随之而来的——夜晚。"**

**PAGE LAYOUT:**
- Panels arranged vertically from top to bottom.
- **Panel 1** occupies top portion (wide landscape).
- **Panel 2** is the largest, center of page.
- **Panel 3** at the bottom as a horizontal strip close-up.
- Black gradient gutters between panels suggesting time passage from sunset to dusk.
- Speech bubbles and caption boxes integrated seamlessly.

**STYLE:** Moebius style, Dinotopia lighting, Enki Bilal decadent tones, painterly oil texture, dramatic lighting, high detail, 4k resolution, professional comic book art, masterpiece quality.
```

---

## 📐 排版视觉参考 (Layout Reference)

```
┌─────────────────────────────────────┐
│  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  │
│  █  PANEL 1: 异星日落风景         █  │
│  █  (扁卵形太阳 + 霓虹紫红天空)    █  │
│  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  │
│         ░░░ 黑色渐变过渡 ░░░         │
│  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  │
│  █                               █  │
│  █  PANEL 2: 阿夫塞舒展身体      █  │
│  █  (全身像 + "咔哒咔哒" 声效)   █  │
│  █                               █  │
│  █         🦖                    █  │
│  █                               █  │
│  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  │
│         ░░░ 紫蓝色渐变过渡 ░░░       │
│  ▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄  │
│  █  PANEL 3: 眼睛特写 👁️          █  │
│  █  [旁白: 但阿夫塞喜欢日落...]   █  │
│  ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  │
└─────────────────────────────────────┘
```

---

## 🔧 生成参数建议 (Generation Settings)

| 参数 | 推荐值 |
|------|-------|
| **宽高比 (Aspect Ratio)** | 9:16 或 9:19 (更长的条漫) |
| **分辨率 (Resolution)** | 1080x1920 或更高 |
| **风格模型** | 推荐 Midjourney v6 / SDXL 漫画风格 LoRA |
| **负面提示词 (Negative)** | `round sun, Earth-like sky, cartoonish, chibi, low quality, blurry text` |

---

## 📝 备注

- 如果AI难以一次性生成完整三格布局，可考虑分别生成后使用图像编辑工具垂直拼接。
- 文字元素（声效字、旁白框）如果生成效果不佳，可后期在漫画排版软件（如Clip Studio Paint）中添加。
