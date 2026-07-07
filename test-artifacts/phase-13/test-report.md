# 第十三次迭代测试报告

| 项目 | 内容 |
| --- | --- |
| 应用版本 | 0.13.2 |
| 阶段 | 第十三次迭代：视觉系统、深色模式与资源整理 |
| 当前状态 | 开发中 |

## 本次已覆盖

- `base/element/color.json` 与 `dark/element/color.json` 已补齐同名主题资源。
- 首页主内容、首页侧栏、设置中心、编辑顶部栏、编辑工具栏、编辑页主体和 Markdown 预览面板已接入主题资源。
- `0.13.1` 已接入代码围栏回车自动补全。
- Markdown 预览中的代码块已改为 ArkUI 组件树渲染，具备真实背景、边框、行号栏、竖线分隔和代码正文区。
- 轻量代码 tokenizer 已覆盖关键字、字符串、注释、数字、操作符和普通文本的多色标注。
- `0.13.2` 横屏模式下已新增源码、预览、对照三段视窗按钮。
- 对照模式下左侧为源码编辑，右侧为 Markdown 渲染预览。
- 横屏工具栏已删除旧的单独“预览/源码”切换按钮。
- 对照模式已收紧源码和预览的顶部 padding、块间距和行距，尽量提高左右按行对应程度。
- 对照模式已接入左右同步滚动，滚动源码或预览侧时另一侧会跟随纵向位置。
- 对照模式同步策略已从像素同步改为顶部可见源码行锚定，左侧顶部源码行会驱动右侧滚到同一源码行的渲染位置。
- 对照预览已恢复普通段落和列表的自然高度，避免长文本换行后互相覆盖。
- Markdown 预览标题解析已加固，行首带 BOM 或缩进的 H1-H6 不再按普通文本显示。
- 纯源码模式已减少顶部和底部突兀空白带。
- 对照模式左侧源码滚动改为独立渲染滚动层，避免 TextArea 内部滚动截断。
- 外部文件打开流程已增加独立打开事件，系统文件管理器打开后应直接进入编辑页。

## 验收记录

```text
Version metadata: 0.13.4
Light theme tokens: Added
Dark theme tokens: Added
Home content theme resource adoption: Connected
Home sidebar theme resource adoption: Connected
Settings center theme resource adoption: Connected
Editor shell theme resource adoption: Connected
Markdown semantic colors: In Progress
Action overlays and menus theme resource adoption: Updated
Code fence enter completion: Connected
Typora-like code block frame: Connected
Typora-like code block line numbers: Connected
Lightweight code syntax colors: Connected
Landscape editor view switch: Connected
Split source-preview view: Connected
Legacy source-preview toggle: Removed in landscape toolbar
Split view compact line spacing: Connected
Markdown heading parse robustness: Reinforced
Split synchronized scrolling: Connected
Split line-based scroll alignment: Added
Split preview text overlap: Avoided by single-line rows
Source editor blank bands: Reduced
Split source scroll range: Rebuilt
External file direct editor open: Reinforced
Inline code semantic color: Updated
Phone outline bottom sheet: Connected
System bar restoration after editor: Fixed
Home overlay cleanup on editor close: Connected
Phone home safe header: Updated
Responsive home dialogs: Updated
Dark mode dialog colors: Updated
Phone note/folder action sheets: Updated
Sidebar menu mojibake display: Fixed
Image insert toolbar entry: Removed
DevEco assembleHap: Passed for 0.13.4
Device dark mode visual pass: Pending
```

## 后续回归

- 在设备上安装本次 `assembleHap` 产物并执行交互回归。
- 在真机或模拟器中验证输入三个反引号后回车补全代码围栏。
- 在预览模式检查代码框背景、边框、行号、竖线和多色标注。
- 在横屏模式检查源码、预览、对照三段视窗切换。
- 在源码模式检查顶部/底部空白带；在预览模式检查 H1-H6 标题显示；在对照模式检查长段落和列表是否不重叠，左侧顶部行为“验收标准”等普通行时右侧是否滚到同一源码行的渲染位置，并继续检查标题锚点、段落间距、代码块起始位置、源码侧完整滚动和同步滚动。
- 从系统文件管理器打开 `.md`、`.markdown` 或 `.txt` 文件，确认应用启动后直接进入编辑页。
- 切换浅色/深色模式，检查代码块与页面背景对比度。
- 继续覆盖操作弹层、菜单和更完整的 Markdown 语义色。
