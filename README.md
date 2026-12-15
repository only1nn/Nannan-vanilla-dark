# Nannan-vanilla-dark

一款自研的 [OpenIDEA](https://openidea.sh) 深色主题。

- 100 个界面 token + 119 个编辑器 token
- 覆盖界面底色、边框、文字、选中态、按钮、Diff 条纹、VCS 标记与终端 ANSI 16 色
- 纯数据插件：无代码、无 wasm、无需构建

## 概览

主题采用沉稳的深灰底色 `#3b3b3b`、蓝色强调色 `#354f85`、柔和的浅灰前景 `#c0c0c6`，并针对 OpenIDEA 的 token 体系做了完整设计：状态栏、导航栏、补全弹窗、滚动条、搜索匹配等细节都有独立配色。Java 的 import 路径类名与 `extends` 后的类名统一为类型色 `#c9a26d`，保证代码阅读时的连贯性。

## 新功能（1.0.0）

- 首个开源版本发布
- 100 个界面 token、119 个编辑器 token，含完整语法高亮、Diff 与终端配色
- 覆盖 OpenIDEA Islands 主题体系的界面、文字、线条、交互与反馈各类 token
- Java import 路径类名与 `extends` 后类名统一为类型色 `#c9a26d`
- 提供图标 `icon.svg` 与效果预览图

## 安装

1. 打开 OpenIDEA，进入 `设置 → 插件 → 齿轮菜单 → 从磁盘安装插件…`，选择本仓库目录；或把仓库放到 `<项目>/.openidea/plugins/nannan-vanilla-dark/` 后在插件页重新加载。
2. 进入 `设置 → 外观与行为 → 外观 → 主题`，选择 **Nannan-vanilla-dark**。
3. 进入 `设置 → 编辑器 → 配色方案`，选择同名方案（若未自动切换）。

如果颜色没变化：检查是否设置了自定义强调色，或配色方案被单独指定成了其他值。主题 token 的优先级低于用户显式覆盖。

## 效果预览

- `preview/route-a-preview.html` — 主题界面的整体渲染预览
- `preview/import-color-fix.html` — import 类名配色前后对比

浏览器打开即可查看。

## 组成

全部为 JSON 数据，无需编译：

- `themes/nannan-vanilla-dark.theme.json` — 100 个界面 token
- `themes/nannan-vanilla-dark.scheme.json` — 119 个编辑器 token
- `icon.svg` — 主题图标
- `plugin.toml` — 插件清单

## 许可

本项目：**MIT**，版权所有 (c) 2026 nn在发呆。详见 [LICENSE](LICENSE)。

## 借鉴

配色思路参考了 JetBrains 的 Rider Melon Dark，其原始主题文件与 Apache-2.0 许可全文保留在 `reference/`，署名与来源见 [NOTICE](NOTICE)。本项目与 JetBrains 无关联，未使用其商标或图形标识。
