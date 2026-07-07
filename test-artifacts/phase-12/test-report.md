# 第十二次迭代测试报告

| 项目 | 内容 |
| --- | --- |
| 应用版本 | 0.12.3 |
| 阶段 | 第十二次迭代：手机比例专项适配、SVG 图标替换和文件关联补充 |
| 测试类型 | 本地纯逻辑测试、源码静态检查、Hvigor 构建、手工验收清单 |
| 测试日期 | 2026-07-01 |

## 测试范围

- 首页手机竖屏下侧栏自动收起，并使用更接近抽屉的侧栏宽度。
- 首页标题、搜索框、新建入口、笔记卡片和列表间距按窄屏压缩。
- 编辑页手机宽度下标签宽度缩短，顶部按钮尺寸收紧。
- 编辑页工具栏在窄屏下改为两行结构，固定保留预览、撤回和重做入口。
- Markdown 源码编辑区在手机宽度下增加底部留白，降低输入法和状态栏遮挡风险。
- 设置中心手机宽度下改为近似全屏面板，二级页保持单页滚动结构。
- 应用内部图标资源改为 SVG 媒体资源，资源目录不再使用嵌套 `media/icons` 目录。
- 系统级返回接入主页面返回栈，根页面连续返回两次才退出到桌面。
- 设置“关于”页应用图标、检查更新入口和文件关联设置完成补充。
- `.md`、`.markdown`、`.txt` 文件关联声明和应用内开关完成补充。

## 自动化覆盖

新增本地纯逻辑用例：

```text
deviceProfile uses phone portrait dimensions for the main mobile surfaces
```

## 0.12.2 修复和文件关联补充验收

| 项目 | 结果 |
| --- | --- |
| 应用版本 | 0.12.2 |
| 更新内容 | 主页重命名刷新、编辑页重命名刷新、系统返回、设置页图标、应用市场更新入口和文件关联 |
| 构建结果 | Hvigor `assembleHap` 通过 |

验收记录：

```text
Version metadata: 0.12.2
Home rename refresh: Fixed
External source rename: Blocked for external files
Editor tab rename refresh: Fixed
Draft default title: Unified
System back stack: Connected
About app icon: Fixed
AppGallery update link: Connected
Markdown/text file association: Expanded
File association settings: Added
DevEco assembleHap: Passed
```

## 真机回归重点

- 从编辑页侧滑返回应回到主页，不应直接退回桌面。
- 设置二级页侧滑返回应回到设置首页。
- 主页根状态下第一次返回提示“再按一次返回桌面”，第二次返回退出。
- 从文件管理器打开 `测试.md` 后，应用应进入编辑页并建立外部文件映射。
- 外部打开的 Markdown/text 文件不允许在应用内重命名，重命名入口应提示“外部文件不支持在应用内重命名”。
- 应用内新建笔记可以重命名，重命名后主页列表和编辑页顶部标签应立即显示新名称。
- 主页面和编辑页面新建笔记默认名称均应为“未命名笔记”，重复时自动追加序号。
- 文件管理器中 `.md`、`.markdown`、`.txt` 的打开方式需要重新安装新版 HAP 后验证。

## 覆盖规则

| 规则 | 手机竖屏预期 |
| --- | --- |
| `shouldStackHomeHeader(390 x 780)` | true |
| `homeNoteCardHeight(390 x 780)` | 78 |
| `editorToolbarCompact(390 x 780)` | true |
| `editorTabWidth(390 x 780)` | 132 |
| `editorSourceBottomPadding(390 x 780)` | 132 |
| `settingsDialogWidth(390 x 780)` | 390 |

## 手工验收清单

| 场景 | 验收点 |
| --- | --- |
| 手机竖屏首页 | 侧栏默认收起；标题、搜索框、设置入口不重叠；笔记卡片文字不溢出。 |
| 手机竖屏编辑页 | 标签可横向滑动；预览、撤回、重做入口始终可见；更多工具可横向滚动。 |
| 手机竖屏输入法 | 光标附近文本尽量可见；底部状态胶囊不长期遮住最后一行正文。 |
| 手机竖屏设置中心 | 设置页和二级页以接近全屏方式展示，内容宽度可读。 |
| 外部文件重命名 | 外部打开的文件提示不可重命名；应用内草稿仍可重命名并即时刷新。 |
| 平板横屏回归 | 主页侧栏、编辑页大纲和原有工具栏布局不因手机适配退化。 |

## 静态检查

```text
Version metadata: 0.12.2
Phone home sizing rules: Added
Phone sidebar drawer width: Connected
Editor compact tabs: Connected
Editor compact toolbar: Connected
Editor source bottom padding: Connected
Settings phone full-page panel: Connected
Internal SVG icon replacement: Connected
SVG media directory: Fixed
Unterminated quote scan: Passed
DevEco assembleHap: Passed
```

## 已知风险

- 设备文件管理器是否显示本应用仍需安装新版 HAP 后在真机文件管理器中验证，系统打开方式依赖安装包静态声明和系统对文件类型的识别结果。
- 外部文件写回能力仍受系统 URI 授权影响；如果系统未授予写权限，应用会保留本地笔记副本。
- 当前仍保留若干既有 ArkTS 警告，主要为 `showToast` 废弃提示和部分函数可能抛异常提示，不影响本次打包。

## 0.12.3 Home Action And Selection Update

```text
Version metadata: 0.12.3
Home action strip: Updated
Home external import picker: Connected
Explicit multi-select mode: Connected
Recycle bin multi-select style: Updated
System checkbox selection style: Connected
DevEco assembleHap: Pending
Device file picker import: Pending
```
