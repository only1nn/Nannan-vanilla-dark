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
  简体中文 | <a href="README.md">English</a>
</p>

一款自研的 OpenIDEA 深色主题，包含完整的界面配色、编辑器语法高亮、Diff 与终端 ANSI 配色。

- 100 个界面 token + 119 个编辑器 token
- 纯数据插件：无代码、无 wasm、无需构建
- MIT 开源

- [概览](#概览)
- [功能](#功能100)
- [安装](#安装)
- [预览](#预览)
- [文件结构](#文件结构)
- [许可](#许可)
- [借鉴与致谢](#借鉴与致谢)

## 概览

主题使用沉稳的深灰底色 `#3b3b3b`、蓝色强调色 `#354f85` 与柔和的浅灰前景色 `#c0c0c6`。状态栏、导航栏、补全弹窗、滚动条、搜索匹配等细节均有独立配色。Java 中 `import` 路径的类名与 `extends` 后的类名共用类型色 `#c9a26d`，让代码阅读更统一。

## 功能（1.0.0）

- 首个开源版本
- 100 个界面 token 与 119 个编辑器 token，覆盖语法高亮、Diff 与终端配色
- 完整覆盖 OpenIDEA Islands 的 token 体系：表面、文字、线条、交互与反馈
- Java 的 `import` 路径类名与 `extends` 后的类名使用同一类型色 `#c9a26d`
- 附带原创图标（`icon.svg`）与渲染预览

## 安装

1. 在 OpenIDEA 中打开 `设置 → 插件 → 齿轮菜单 → 从磁盘安装插件…`，选择本目录；或把仓库放到 `<project>/.openidea/plugins/nannan-vanilla-dark/`，然后在插件页重新扫描。
2. 打开 `设置 → 外观与行为 → 外观 → 主题`，选择 **Nannan-vanilla-dark**。
3. 打开 `设置 → 编辑器 → 配色方案`，选择同名方案（若未自动切换）。

如果颜色没有变化，检查是否设置了自定义强调色或显式配色方案。主题 token 的优先级低于用户覆盖项。

## 预览

用浏览器打开以下文件查看渲染效果：

- [preview/theme-preview.html](preview/theme-preview.html) — 主题整体渲染预览
- [preview/import-color-fix.html](preview/import-color-fix.html) — Java import 配色前后对比

## 文件结构

全部为 JSON 数据，无需编译。

- [themes/nannan-vanilla-dark.theme.json](themes/nannan-vanilla-dark.theme.json) — 100 个界面 token
- [themes/nannan-vanilla-dark.scheme.json](themes/nannan-vanilla-dark.scheme.json) — 119 个编辑器 token
- [icon.svg](icon.svg) — 主题图标
- [plugin.toml](plugin.toml) — 插件清单

## 许可

MIT。Copyright (c) 2026 nn在发呆。详见 [LICENSE](LICENSE)。

## 借鉴与致谢

配色思路参考了 JetBrains 的 Rider Melon Dark。原始主题文件与 Apache-2.0 许可全文保留在 `reference/`，署名与来源说明见 [NOTICE](NOTICE)。本项目与 JetBrains 无关，不使用其商标或美术素材。
