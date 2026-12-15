# Nannan-vanilla-dark

<div align="center">
  <img src="icon.svg" alt="Nannan-vanilla-dark" width="128" height="128" />
</div>
<p align="center">
  <a href="https://github.com/only1nn/Nannan-vanilla-dark">GitHub</a> ·
  <a href="https://gitee.com/liu_houlin/Nannan-vanilla-dark">Gitee</a> ·
  <a href="https://openidea.sh">OpenIDEA</a>
</p>
<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

A self-developed dark theme for [OpenIDEA](https://openidea.sh), with a complete UI palette, editor syntax highlighting, diff colors and a terminal ANSI palette.

- 100 UI tokens + 119 editor tokens
- Data-only plugin: no code, no wasm, no build step
- MIT licensed

- [Overview](#overview)
- [Features](#features-100)
- [Installation](#installation)
- [Previews](#previews)
- [Contents](#contents)
- [License](#license)
- [Credits](#credits)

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
