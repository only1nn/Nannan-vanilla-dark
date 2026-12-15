# Nannan-vanilla-dark

**A self-developed dark theme for [OpenIDEA](https://openidea.sh)** — complete UI palette, editor syntax highlighting, diff colors and a terminal ANSI palette.

[Repository](https://gitee.com/liu_houlin/Nannan-vanilla-dark) · [Install](#installation) · [Previews](#previews) · [Manifest](plugin.toml) · [License](LICENSE) · [中文简介](#中文简介)

| | |
|---|---|
| **UI tokens** | 100 |
| **Editor tokens** | 119 |
| **Type** | Data-only plugin — no code, no wasm, no build step |
| **License** | MIT |
| **Version** | 1.0.0 |

## Overview

The theme uses a calm dark-gray base `#3b3b3b`, a blue accent `#354f85` and a soft light-gray foreground `#c0c0c6`. Details such as the status bar, navigation bar, completion popup, scrollbar and search matches each have their own colors. Java import paths and class names after `extends` share the type color `#c9a26d` for consistent code reading.

## Features (1.0.0)

- First public release
- 100 UI tokens and 119 editor tokens, covering syntax highlighting, diff and terminal colors
- Full coverage of the OpenIDEA Islands token system: surfaces, text, lines, interactions and feedback
- Java import paths and class names after `extends` use the same type color `#c9a26d`
- Ships an original icon (`icon.svg`) and rendered previews

## Installation

1. In OpenIDEA, go to `Settings → Plugins → gear menu → Install Plugin from Disk…` and select this folder; or place the repo at `<project>/.openidea/plugins/nannan-vanilla-dark/` and reload from the Plugins page.
2. Go to `Settings → Appearance & Behavior → Appearance → Theme` and pick **Nannan-vanilla-dark**.
3. Go to `Settings → Editor → Color Scheme` and pick the scheme with the same name (if it did not switch automatically).

If colors do not change, check whether a custom accent color or an explicit color scheme is set. Theme tokens have lower priority than user overrides.

## Previews

Open these files in a browser to see the rendered result:

- [preview/theme-preview.html](preview/theme-preview.html) — rendered overview of the theme
- [preview/import-color-fix.html](preview/import-color-fix.html) — before/after comparison of Java import colors

## Contents

Everything is JSON data; no compilation is needed.

- [themes/nannan-vanilla-dark.theme.json](themes/nannan-vanilla-dark.theme.json) — 100 UI tokens
- [themes/nannan-vanilla-dark.scheme.json](themes/nannan-vanilla-dark.scheme.json) — 119 editor tokens
- [icon.svg](icon.svg) — theme icon
- [plugin.toml](plugin.toml) — plugin manifest

## License

MIT. Copyright (c) 2026 nn在发呆. See [LICENSE](LICENSE).

## Credits

The color direction draws on JetBrains' Rider Melon Dark. Its original theme files and the full Apache-2.0 license text are kept in `reference/`; attribution and source details are in [NOTICE](NOTICE). This project is not affiliated with JetBrains and uses no JetBrains trademarks or artwork.

---

## 中文简介

一款自研的 OpenIDEA 深色主题，含 100 个界面 token 与 119 个编辑器 token，覆盖语法高亮、Diff 与终端 ANSI 配色。MIT 开源。配色思路借鉴了 JetBrains Rider Melon Dark，原始文件与署名保留在 `reference/` 与 [NOTICE](NOTICE)。安装与使用步骤见上文英文部分。

[返回顶部](#nannan-vanilla-dark)
