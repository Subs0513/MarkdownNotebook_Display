# MarkdownNotebook

MarkdownNotebook 是一个使用 ArkTS 与 ArkUI 开发的 HarmonyOS 本地 Markdown 笔记应用。

当前版本：`1.0.1`（公式与预览体验修正版）。

## 主要功能

- 本地笔记与文件夹持久化。
- 主页支持全部、收藏、最近删除和文件夹视图。
- 主页左侧导航使用 ArkUI `SideBarContainer` 官方侧栏能力，手机窄屏下以抽屉宽度收起和展开。
- 文件夹支持创建、重命名、删除和子文件夹层级展示。
- 新建笔记和新建文件夹会自动避开重名。
- 首页和编辑页中新建的笔记默认内容为空。
- 文件列表支持“批量管理”模式；主页面和最近删除可批量移动或批量删除。
- 最近删除中的文件以只读状态打开，避免误编辑已删除内容。
- 文件名在主页列表中以 `.md` 扩展名展示。
- 标题和正文搜索、收藏、重命名、移动、恢复与永久删除。
- Markdown 源码编辑、自动保存和只读预览；对照模式下左侧源码可编辑，右侧预览会同步刷新。
- 编辑页支持目录分栏，手机窄屏下目录以底部抽屉展示，标签、工具栏和编辑区边距会自动压缩。
- 编辑页右上角菜单提供“视窗”分组，可在手机端切换源码模式和预览模式；平板横屏支持源码、预览和对照视图。
- 标题、加粗、斜体、高亮、删除线、代码、引用、列表、待办、表格、LaTeX 公式、链接和分隔线等常用语法；表格单元格也支持行内公式。
- 公式使用随安装包提供的离线 MathJax 4 生成 SVG，支持矩阵、分段函数和多行对齐等常用 TeX 数学环境，不依赖 CDN。
- 多标签编辑、长按标签重命名、撤回与重做。
- 单篇 `.md` / `.markdown` / `.txt` 外部导入、导出、系统分享、系统打印和 Markdown 文件关联。
- 笔记库快照导出/恢复核心逻辑，包含文件夹层级、笔记内容和冲突合并策略。
- 设置中心、华为托管隐私声明、个人信息清单、开源许可和服务协议。

## 功能展示图
![展示图1](展示图\展示图1.png)

![展示图2](展示图\展示图2.png)

![展示图3](展示图\展示图3.png)

![展示图4](展示图\展示图4.png)


## 常用快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+A` | 全选 |
| `Ctrl+S` | 立即保存 |
| `Ctrl+B` | 加粗 |
| `Ctrl+I` | 斜体 |
| `Ctrl+H` | 高亮 |
| `Ctrl+K` | 插入链接 |
| `Ctrl+1` 至 `Ctrl+5` | 标题1 至 标题5 |
| `Ctrl+0` | 正文 |
| `Ctrl+Z` / `Ctrl+Y` | 撤回 / 重做 |
| `Tab` / `Shift+Tab` | 缩进 / 减少缩进 |

## Markdown 文件

- 从应用菜单可将当前笔记导出为 UTF-8 `.md` 文件。
- 分享时会生成真实 `.md` 文件，并调用系统分享面板。
- 系统文件管理器打开 Markdown 或文本文件时，本应用会尝试出现在“打开方式”列表。
- 首次选择本应用并点击“始终”后，系统可默认使用 MarkdownNotebook 打开 `.md`、`.markdown` 或 `.txt`。
- 外部 `.md`、`.markdown` 或 `.txt` 文件会导入为本地笔记并直接进入编辑页；再次打开同一外部文件时会更新已有笔记，只保留最新一次打开结果。
- 外部文件导入后以应用内笔记副本稳定自动保存，避免系统文件来源权限不可持续时反复弹出写回失败提示。
- 外部打开的 Markdown/text 文件不允许在应用内重命名；应用内新建的草稿仍可重命名，并会立即刷新主页列表和编辑页顶部标签。

## 隐私声明

应用内隐私声明已接入华为托管协议页面：
https://agreement-drcn.hispace.dbankcloud.cn/index.html?lang=zh&agreementId=1978669157268348096

设置页“隐私声明”可打开该页面。当前版本不再提供自建首次启动隐私弹窗，不提供账号、云同步、广告或分析统计功能，不向开发者服务器主动上传笔记内容。

## 开发状态

`1.0.1` 是应用上线后的首个维护版本。本版固定主页三个快捷操作卡片，修复侧栏按钮图标映射和底部笔记操作菜单裁切；设置页在手机使用无底部露色的全屏布局、在平板使用限高弹窗；完整预览中的表格单元格使用与正文、对照模式相同的 MathJax 行内公式渲染。

第十四次迭代已完成官方侧栏、批量管理、主题对比度、文件关联、预览代码块和横竖屏适配。0.15.0 在此基础上让手机全屏设置页复用主页系统安全区数据；文件夹创建、创建子文件夹和重命名弹层改为整屏居中卡片，并显示在保持展开的侧栏上方。

版本号规则采用 `a.b.c`：

- `a` 为大版本号，用于未来正式发布版本迭代。
- `b` 为迭代次数。
- `c` 为本次迭代内的更新次数。

后续继续完善超长公式处理、缓存清理、打印公式一致性和多设备回归矩阵；MathLive 可视化公式编辑器仍作为后续增强项。

详细资料：

- [开发日志](./DEVELOPMENT_LOG.md)
- [开发计划](./development_plan.md)
- [Markdown 语法规范](./MARKDOWN_SYNTAX.md)
- [项目结构](./文件结构.md)
- [测试资料](./test-artifacts/README.md)

## 构建验收

1.0.1 已完成主页、弹层和表格公式修复的构建验收：

```text
Version metadata: 1.0.1
Iteration: 15
Iteration focus: Safe-area propagation and full-screen overlay positioning
Light theme tokens: Added
Dark theme tokens: Added
Home content theme resource adoption: Connected
Home sidebar theme resource adoption: Connected
Settings center theme resource adoption: Connected
Editor shell theme resource adoption: Connected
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
Phone home card compression: Connected
Phone sidebar drawer width: Connected
Editor compact tabs: Connected
Editor compact toolbar: Connected
Editor source bottom padding: Connected
Settings phone full-page panel: Connected
DeviceProfile mobile sizing tests: Added
Internal SVG icon replacement: Connected
SVG media directory: Fixed
Previous DevEco assembleHap: Passed for 0.13.5
Home rename refresh: Fixed
System back stack: Connected
AppGallery update link: Connected
Markdown/text file association: Expanded
Home action strip: Updated
Explicit multi-select mode: Connected
Home external import picker: Connected
System checkbox selection style: Connected
External source rename: Blocked for external files
Editor tab rename refresh: Fixed
Draft default title: Unified
Unterminated quote scan: Passed
Markdown semantic colors: Pending
Action overlays and menus theme resource adoption: Updated
Phone outline bottom sheet: Connected
System bar restoration after editor: Fixed
Home overlay cleanup on editor close: Connected
Phone home safe header: Updated
Responsive home dialogs: Updated
Dark mode dialog colors: Updated
Phone note/folder action sheets: Updated
Sidebar menu mojibake display: Fixed
Image insert toolbar entry: Removed
Editor toolbar icon-only buttons: Updated
Editor toolbar rounded controls: Unified
View label outside segmented control: Updated
SVG resource names: Normalized
Editor return home click recovery: Fixed
Markdown table preview block: Added
Phone outline top sheet: Updated
Source editor preview popup: Disabled
Phone toolbar single-row layout: Updated
Dark mode contrast pass: Pending device verification
System bar visual alignment: Connected
Home immersive layout: Connected
Home safe area propagation: Connected
Editor top safe area reuse: Connected
DevEco assembleApp: Passed for 0.14.3
Phone sidebar overlay mode: Connected
Phone sidebar minimum width: Updated
Phone sidebar scrim close: Connected
Phone home action long-press popup: Connected
Phone search bar readability: Updated
Editor menu view switch: Connected
Preview code block wrapping: Connected
Split mode live editing: Connected
Tablet source bottom immersive padding: Updated
Phone landscape profile: Connected
Ability auto rotation: Connected
Batch action disabled contrast: Fixed
Settings full-page transition duration: Extended
Settings overlay fade transition: Connected
Ability auto rotation restricted: Connected
DevEco assembleApp: Passed for 0.14.6
Settings safe top inset reuse: Connected
Folder dialog full-screen centering: Connected
Folder dialog above expanded sidebar: Connected
DevEco assembleHap: Passed for 0.15.0
Home immersive-light material experiment: Connected
Home action press light response: Connected
Settings immersive-light material experiment: Connected
Light/dark immersive-light tokens: Added
Editor immersive-light changes: Intentionally deferred
DevEco assembleHap: Passed for 0.15.1
Editor immersive-light chrome: Connected
Editor toolbar press response: Connected
Editor outline responsive sheet: Connected
Tablet editor outline alignment: Fixed
Home search immersive-light focus state: Connected
Settings transition duration UX check: Fixed
DevEco assembleHap: Passed for 0.15.2
Version metadata: 1.0.1
Documentation consolidation: Completed
Home action area fixed outside note scroller: Connected
Bottom note action menu viewport avoidance: Connected
Settings bounded responsive height: Connected
Open-source attribution page: Added
Table-cell inline MathJax rendering: Connected
DevEco assembleHap: Passed for 1.0.1
```

1.0.1 已完成本地 DevEco `assembleHap` 构建验收。主页固定操作区、底部菜单避让、设置弹窗高度和表格内公式仍建议在手机与平板、横竖屏及深浅主题下做发布前真机抽检。

## 开源组件

- MathJax 4.0.0：Copyright © The MathJax Consortium，依据 Apache License 2.0 使用。
- MathJax 在应用内离线运行，运行时资源与许可证全文位于 `entry/src/main/resources/rawfile/mathjax/`。

## 已知限制

- 预览为只读渲染，不是完整所见即所得编辑器。
- 深色模式和横竖屏已完成本轮基础适配，仍需持续做多设备视觉抽检。
- 图片插入入口已暂时移除，旧笔记图片预览保留，后续重新设计图片选择与地址输入流程。
- 系统文件选择器层面的整库导出/恢复入口仍待接入，核心快照和恢复合并逻辑已完成。
- 系统打印面板搜索打印机的等待时间由 HarmonyOS 打印服务决定。
