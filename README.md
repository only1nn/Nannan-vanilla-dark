# Nannan-vanilla-dark

一款用于 [OpenIDEA](https://openidea.sh) 的深色主题，从 JetBrains Rider Melon Dark 移植并精修。

- 100 个界面 token + 119 个编辑器 token
- 覆盖界面底色、边框、文字、选中态、按钮、Diff 条纹、VCS 标记与终端 ANSI 16 色
- 纯数据插件：无代码、无 wasm、无需构建

## 概览

主题保留了 Rider Melon Dark 的核心观感：沉稳的深灰底色 `#3b3b3b`、蓝色强调色 `#354f85`、柔和的浅灰前景 `#c0c0c6`。在此基础上补齐了 OpenIDEA 官方转换器未覆盖的 token，并针对 Java import 类名做了专门处理。

## 新功能（1.0.0）

- 首个开源版本发布
- 100 个界面 token、119 个编辑器 token，含完整语法高亮、Diff 与终端配色
- 手工补齐转换器遗漏的 13 个界面 token，以及表面、文字、语法细节
- import 路径类名与 `extends` 后类名统一为类型色 `#c9a26d`
- 提供图标 `icon.svg` 与效果预览图

## 安装

1. 打开 OpenIDEA，进入 `设置 → 插件 → 齿轮菜单 → 从磁盘安装插件…`，选择本仓库目录；或把仓库放到 `<项目>/.openidea/plugins/nannan-vanilla-dark/` 后在插件页重新加载。
2. 进入 `设置 → 外观与行为 → 外观 → 主题`，选择 **Nannan-vanilla-dark**。
3. 进入 `设置 → 编辑器 → 配色方案`，选择同名方案（若未自动切换）。

如果颜色没变化：检查是否设置了自定义强调色，或配色方案被单独指定成了其他值。主题 token 的优先级低于用户显式覆盖。

## 效果预览

- `preview/route-a-preview.html` — 路线 A 转换结果的 IDE 界面渲染预览
- `preview/import-color-fix.html` — import 类名配色修正前后对比

浏览器打开即可查看。

## 构建方式

1. 从 JetBrains 的 `Rider UI Themes` 插件 jar 中解出 `RiderMelonDark.theme.json` 与 `colorSchemes/RiderMelonDark.xml`（已放在 `reference/`）。
2. 用 OpenIDEA 官方转换器 `convertIntellijTheme()` / `convertIcls()` 转换，得到 63 个界面 token 与 109 个编辑器 token。
3. 手工补齐转换器未映射的 token，得到最终的 100 / 119。
4. 全部为 JSON 数据，无需编译。

## 许可与署名

- 本项目：**MIT**，版权所有 (c) 2026 nn在发呆。详见 [LICENSE](LICENSE)。
- 原始主题 Rider Melon Dark：JetBrains s.r.o.，[JetBrains/rider-theme-pack](https://github.com/JetBrains/rider-theme-pack)，**Apache-2.0**。原始文件与许可全文保留在 `reference/`，详见 [NOTICE](NOTICE)。
- 本项目非 JetBrains 官方出品，与 JetBrains 无关联，未使用其商标或图形标识。
