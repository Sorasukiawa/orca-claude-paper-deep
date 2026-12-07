# Claude Paper Deep

基于 MIT 开源主题 [Claude Paper](https://github.com/GongXLiang/Claude-paper) 调深的 **Orca 暖炭深色主题包**，包含 **B1 微深暖夜** 与 **B2 深炭暖夜** 两档深色、配套终端配色，以及两套 SIL OFL 开源字体（`Figtree`、`Newsreader`）。

Deeper warm-charcoal dark variants (**B1 Soft Deep** & **B2 Charcoal Deep**) derived from MIT-licensed [Claude Paper](https://github.com/GongXLiang/Claude-paper) for Orca, paired with matching terminal palettes and SIL OFL `Figtree` & `Newsreader` fonts. Pure static `data` plugin — zero code execution, zero permissions required.

![Claude Paper Deep Cover](assets/cover.png)

## 配色档位 / Variants

| 档位 / Variant | 侧栏底 (`--background`) | 主画布 (`--editor-surface`) | 卡片面 (`--card`) | 强调色 (`--primary`) | 适用场景 / Best For |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Claude Paper · 微深暖夜 (B1)** | `#161513` | `#1E1D1B` | `#232220` | `#D97757` | 比原版暖夜沉一档，日常柔和耐看 / One step deeper than Warm Night |
| **Claude Paper · 深炭暖夜 (B2)** | `#100F0E` | `#161513` | `#1B1A18` | `#D97757` | 更深沉的暖炭黑，适合暗光或 OLED 屏 / Deep charcoal for dim rooms & OLED |

![B1 vs B2 Comparison](assets/b1-b2-compare.png)

## 安装 / Install

在 Orca 的 **Settings → Plugins** 搜索 **Claude Paper Deep** 直接安装，或在终端运行：

```bash
orca plugin install Sorasukiawa/orca-claude-paper-deep
```

纯静态 `data` 插件，不运行任何本地代码，无需权限确认即可启用。

## 推荐搭配 / Recommended Appearance Setup

打开 Orca 的 **Settings → Appearance**：
1. **Theme**：选 `Claude Paper · 微深暖夜 (B1)` 或 `Claude Paper · 深炭暖夜 (B2)`
2. **Terminal Theme**：同步选对应的 B1 / B2 终端配色
3. **Match Terminal Appearance**：保持 **关闭（Off）**，以保留聊天区与终端的独立层次
4. **Icon Theme**：推荐搭配原版 [Claude Paper](https://github.com/GongXLiang/Claude-paper) 自带的 `Claude Paper · 纸折图标`
5. **UI / Chat Font**：可选内置的 `Figtree`（柔和无衬线）或 `Newsreader`（书卷衬线）

## 本地校验 / Validation

```bash
orca plugin validate .
```

## 致谢与许可 / License & Credits

- Theme tokens derived from [GongXLiang/Claude-paper](https://github.com/GongXLiang/Claude-paper) under the MIT License (`LICENSE`).
- Bundled `Figtree` and `Newsreader` WOFF2 fonts are licensed under SIL OFL 1.1 (`THIRD_PARTY_LICENSES.md`).
