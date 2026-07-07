# 第十一次迭代测试报告

| 项目 | 内容 |
| --- | --- |
| 应用版本 | 0.11.1 |
| 阶段 | 第十一次迭代：设备识别与响应式布局基础 |
| 测试类型 | 本地纯逻辑测试、源码静态检查、手工验收矩阵 |
| 测试日期 | 2026-06-27 |

## 测试范围

- 新增 `DeviceProfile` 统一窗口画像模块。
- 按窗口宽度、高度、方向、宽高比计算断点和布局模式。
- 首页接入窗口画像，窄窗口和自由窗口下自动收起侧栏。
- 首页标题、搜索框宽度和内容左右留白从统一画像获取。
- 编辑页接入窗口画像，大纲窗口和右下角状态胶囊宽度随窗口变化。
- 侧栏官方控制按钮继续使用系统 `SideBarContainer` 控件。

## 自动化覆盖

新增本地纯逻辑用例：

```text
deviceProfile classifies common window shapes by size and ratio
deviceProfile collapses the home sidebar for compact windows
```

覆盖窗口：

| 窗口尺寸 | 预期布局模式 |
| --- | --- |
| 390 x 780 | phonePortrait |
| 760 x 390 | phoneLandscape |
| 720 x 720 | freeWindow |
| 1280 x 800 | tabletLandscape |

## 手工验收矩阵

| 场景 | 首页预期 | 编辑页预期 |
| --- | --- | --- |
| 手机竖屏 | 侧栏自动收起，标题避开侧栏按钮，搜索和卡片不重叠 | 状态胶囊不超过屏幕宽度，大纲窗口不超出屏幕 |
| 手机横屏 | 侧栏自动收起，顶部区域不压住标题 | 工具栏仍可横向滚动，编辑区高度可用 |
| 平板竖屏 | 侧栏可手动收起，内容区保持主要宽度 | 大纲和状态栏保持浮层，不挤压编辑区 |
| 平板横屏 | 保持当前主体验，搜索框和卡片宽度不退化 | 顶栏、大纲、状态胶囊位置稳定 |
| 折叠屏/自由窗口 | 按实时窗口宽高重新分类，避免内容重叠 | 浮层宽度随窗口收缩 |

## 静态检查

```text
DeviceProfile module: Added
Index window profile: Connected
HomeContent responsive inputs: Connected
EditorPage window profile: Connected
EditorBottomBar responsive width: Connected
Editor outline split panel: Connected
Toolbar body action Ctrl+0: Connected
Unterminated quote scan: Passed
```

## 构建说明

当前 Codex 沙箱内无法完整复现 DevEco 构建：`hvigorw` 会尝试联网安装 wrapper 依赖，网络被拒绝；本地 Hvigor 入口又在读取 `C:\Users\Puppet` 时被沙箱拦截。请在 DevEco Studio 中执行正式构建和设备矩阵回归。

## 结论

第十一次迭代已建立统一的设备和窗口分类基础，并让首页、编辑页开始从统一画像读取响应式参数。手机竖屏专项交互、设置中心响应式、编辑页工具栏压缩等更深入适配留到第十二次迭代继续推进。
