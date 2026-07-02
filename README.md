# Formal Light Pro — Pure White Formal Theme for Typora 0.11.18 / 纯白正式风格主题

A **pure-white light formal theme** for Typora 0.11.18. White background `#FFFFFF` with pure black text, elegant Optima + Songti SC font pairing, soft blue accents and calm green links for restrained visual hierarchy. Designed for résumés, formal documents, and business writing.

一个适配 Typora 0.11.18 的**纯白浅色正式风格**主题。纯白底色 `#FFFFFF` 搭配纯黑文字，采用 Optima + 宋体（Songti SC）优雅字体组合，柔和浅蓝强调色与沉稳绿色链接形成克制的层次感。专为简历、正式文档、商务写作场景设计。

---

## Preview / 预览

- Background / 底色：pure white / 纯白 `#FFFFFF`, ultra-clean / 极致干净
- Fonts / 字体：English / 英文 Optima (humanist sans-serif / 人文主义无衬线) + Chinese / 中文 宋体, elegant and formal / 优雅正式
- Accent / 强调色：soft blue / 柔和浅蓝 `#7090C8`, clear on white but not harsh / 白底上清晰不刺眼
- Links / 链接色：deep green / 深绿色 `#3A8850`, strong contrast on white / 白底上对比清晰
- Code blocks / 代码块：light grey background / 浅灰底色 `#F5F5F5`, soft separation / 与正文柔和区分
- Tables / 表格：minimal borders / 极浅边框 `#E0E0E0`, subtle header distinction / 表头微弱区分

---

## Installation / 安装步骤

### 1. Find the Typora theme folder / 找到 Typora 主题文件夹

| System / 系统 | Path / 路径 |
|------|------|
| **macOS** | Typora → **Preferences…** → **Appearance** → **Open Theme Folder** |
| **Windows** | Typora → **File** → **Preferences** → **Appearance** → **Open Theme Folder** |
| **Linux** | Typora → **Preferences** → **Appearance** → **Open Theme Folder** |

> Manual paths / 手动定位：
> - **macOS**: `~/.config/Typora/themes/`
> - **Windows**: `C:\Users\<user>\AppData\Roaming\Typora\themes\`
> - **Linux**: `~/.config/Typora/themes/`

### 2. Copy theme files / 放入主题文件

```
formal-light-pro.css        ← main stylesheet / 主样式文件
formal-light-pro.meta.json  ← theme metadata / 主题配置文件
```

### 3. Restart Typora / 重启 Typora

Quit completely / 完全退出（macOS: `Cmd+Q`, Windows: right-click tray icon → exit）, then reopen / 重新打开.

### 4. Activate theme / 切换主题

Typora → menu bar / 菜单栏 **Themes / 主题** → select **Formal Light Pro** from the dropdown / 在下拉列表中选中 **Formal Light Pro**.

---

## Files / 文件说明

| File / 文件 | Purpose / 作用 |
|------|------|
| `formal-light-pro.css` | Core stylesheet — colors, fonts, layout definitions / 核心样式表 |
| `formal-light-pro.meta.json` | Theme metadata for Typora / 主题元数据 |

---

## Customization / 自定义修改指南

Open `formal-light-pro.css` and search for the following tags / 搜索以下标签快速定位：

| Tag / 搜索标签 | What you can modify / 可修改内容 |
|----------|------------|
| `[COLORS]` | All color variables / 所有颜色变量 |
| `[FONTS]` | Font stack / 字体栈 |
| `[LAYOUT]` | Width, padding, line-height, font-size / 宽度、内边距、行高、字号 |
| `[CODE]` | Inline & fenced code block styles / 代码块样式 |
| `[TABLE]` | Table borders, header, stripes, padding / 表格样式 |
| `[QUOTE]` | Blockquote border, background, radius / 引用块样式 |
| `[HEADINGS]` | Heading sizes, colors, spacing / 标题样式 |
| `[LINK]` | Link colors and hover state / 链接样式 |
| `[SIDEBAR]` | Sidebar/file-tree colors and states / 侧边栏样式 |

### Quick tweaks / 常见微调

**1. Background / 调整底色** — search / 搜 `[COLORS]`:
```css
--bg-color: #FFFFFF;   /* try / 可改成 #FAFAFA or / 或 #F5F0EB (warm white / 暖白) */
```

**2. Font / 更换字体** — search / 搜 `[FONTS]`:
```css
--body-font: "Optima", "Songti SC", "宋体", serif;
```
> Recommended formal fonts / 推荐正式字体：Palatino, Georgia, Garamond, 思源宋体 / Noto Serif CJK

**3. Font size / 调整字号** — search / 搜 `[LAYOUT]`:
```css
--base-font-size: 15px;
```

**4. Line height / 调整行高** — same area / 同一区域:
```css
--base-line-height: 1.8;
```

---

## Design Philosophy / 配色理念

Pure white `#FFFFFF` with pure black text, continuing the visual language of Formal Dark Pro. Content blocks are distinguished by 2%–10% darkness differences. Accents use a brighter soft blue (`#7090C8`) for readability on white; links use a deeper green (`#3A8850`) for sufficient contrast.

纯白底色 `#FFFFFF` 搭配纯黑主文字，延续 Formal Dark Pro 的视觉语言体系。不同内容区块之间仅以 2%~10% 的微弱暗度差异区分。强调使用更明亮的柔和浅蓝色（`#7090C8`）保证白底可读性；链接使用更深绿色（`#3A8850`）保证白底对比度。

---

## Compatibility / 兼容性

- Minimum / 最低支持版本：Typora **0.11.18**
- Fully compatible with Typora 1.x / 完全兼容 Typora 1.x
- Cross-platform / 跨平台：macOS / Windows / Linux
- All CSS is CSS3 standard / 所有 CSS 均为 CSS3 标准

---

## License / 许可证

MIT License — free to use, modify, and distribute. / 自由使用、修改、分发。
