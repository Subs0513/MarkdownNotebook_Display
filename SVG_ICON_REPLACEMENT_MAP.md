# SVG 图标替换位置清单

版本记录：`0.12.1`

本文档记录 MarkdownNotebook 当前 SVG 矢量图标的资源位置、已替换界面和后续仍可补充的图标素材。  
注意：HarmonyOS 资源编译不接受 `entry/src/main/resources/base/media/icons` 这种子目录，SVG 文件必须直接放在 `entry/src/main/resources/base/media` 下。

## 当前规则

- SVG 资源目录：`entry/src/main/resources/base/media`
- 代码引用方式：`$r('app.media.xxx')`
- 文件命名规则：只使用小写字母、数字和下划线，避免连字符。
- 示例：`file-markdown.svg` 应命名为 `file_markdown.svg`。
- 不再使用：`$r('app.media.icons.xxx')`

## 已接入的 SVG 文件

| 文件名 | 当前用途 |
| --- | --- |
| `arrow_left.svg` | 返回按钮、设置二级页返回 |
| `chevron_right.svg` | 设置列表进入二级页、导出菜单二级入口 |
| `code.svg` | 编辑器工具栏源码模式 |
| `document_black.svg` | 侧栏“全部笔记” |
| `download.svg` | 导出菜单 |
| `edit_3.svg` | 重命名笔记、重命名文件夹 |
| `eye.svg` | 编辑器工具栏预览模式 |
| `file_markdown.svg` | 首页笔记卡片 Markdown 文件标识 |
| `folder.svg` | 侧栏文件夹 |
| `folder_input.svg` | 笔记移动到文件夹 |
| `folder_plus.svg` | 新建子文件夹 |
| `menu.svg` | 编辑页更多菜单 |
| `more_horizontal.svg` | 首页笔记更多操作 |
| `panel_left_open.svg` | 编辑页打开大纲 |
| `plus.svg` | 新建笔记、新建标签 |
| `rotate_ccw.svg` | 从最近删除恢复 |
| `settings.svg` | 首页设置入口 |
| `share.svg` | 分享菜单 |
| `star.svg` | 收藏入口、侧栏收藏 |
| `star_filled.svg` | 已收藏状态 |
| `trash.svg` | 最近删除、删除笔记、删除文件夹 |
| `x.svg` | 关闭弹层、关闭标签、关闭大纲 |

## 当前保留但暂未接入的 SVG

| 文件名 | 建议用途 |
| --- | --- |
| `document_gray.svg` | 可用于灰色空状态、禁用状态或未选中文件标识 |
| `panel_left_close.svg` | 可用于“大纲已打开时收起大纲” |
| `plus_circle.svg` | 可用于强调型新建入口或空状态新建按钮 |

## 仍保留的 PNG / 分层资源

| 文件名 | 当前用途 | 说明 |
| --- | --- | --- |
| `app_icon.png` | 应用图标 | 启动器图标建议继续单独验证后再替换 |
| `background.png` | 分层图标背景 | 暂不纳入本次 SVG 替换 |
| `foreground.png` | 分层图标前景 | 暂不纳入本次 SVG 替换 |
| `layered_image.json` | 分层图标配置 | 与启动图标资源配套 |
| `startIcon.png` | 设置页关于页应用图标 | 已在设置页展示，后续可换为专用 Logo SVG |

## 已替换位置

### 首页内容区

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 设置入口 | `entry/src/main/ets/components/home/HomeContent.ets` | `settings.svg` |
| 新建笔记卡片 | `entry/src/main/ets/components/home/HomeContent.ets` | `plus.svg` |
| 笔记卡片文件标识 | `entry/src/main/ets/components/home/HomeContent.ets` | `file_markdown.svg` |
| 笔记更多操作 | `entry/src/main/ets/components/home/HomeContent.ets` | `more_horizontal.svg` |

### 首页侧栏

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 全部笔记 | `entry/src/main/ets/components/home/HomeSidebar.ets` | `document_black.svg` |
| 收藏 | `entry/src/main/ets/components/home/HomeSidebar.ets` | `star.svg` |
| 最近删除 | `entry/src/main/ets/components/home/HomeSidebar.ets` | `trash.svg` |
| 文件夹列表 | `entry/src/main/ets/components/home/HomeSidebar.ets` | `folder.svg` |

### 笔记操作弹层

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 恢复笔记 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `rotate_ccw.svg` |
| 收藏笔记 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `star.svg` |
| 取消收藏 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `star_filled.svg` |
| 重命名笔记 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `edit_3.svg` |
| 移动到文件夹 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `folder_input.svg` |
| 删除 / 永久删除 | `entry/src/main/ets/components/home/NoteActionOverlay.ets` | `trash.svg` |

### 文件夹操作弹层

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 新建子文件夹 | `entry/src/main/ets/components/home/FolderActionOverlay.ets` | `folder_plus.svg` |
| 重命名文件夹 | `entry/src/main/ets/components/home/FolderActionOverlay.ets` | `edit_3.svg` |
| 删除文件夹 | `entry/src/main/ets/components/home/FolderActionOverlay.ets` | `trash.svg` |

### 编辑页顶部栏

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 返回首页 | `entry/src/main/ets/components/EditorTopBar.ets` | `arrow_left.svg` |
| 关闭当前标签 | `entry/src/main/ets/components/EditorTopBar.ets` | `x.svg` |
| 新建标签 | `entry/src/main/ets/components/EditorTopBar.ets` | `plus.svg` |
| 打开大纲 | `entry/src/main/ets/components/EditorTopBar.ets` | `panel_left_open.svg` |
| 更多菜单 | `entry/src/main/ets/components/EditorTopBar.ets` | `menu.svg` |

### 编辑器工具栏

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 预览模式 | `entry/src/main/ets/components/EditorToolbar.ets` | `eye.svg` |
| 源码模式 | `entry/src/main/ets/components/EditorToolbar.ets` | `code.svg` |

说明：编辑器工具栏中的撤回、重做、标题、加粗、斜体、列表、代码块、表格、公式等按钮目前仍以文字标签为主，后续如需要“全图标化工具栏”，需要继续补充对应 SVG 素材。

### 导出菜单

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 系统分享 | `entry/src/main/ets/components/EditorExportMenu.ets` | `share.svg` |
| 导出 Markdown | `entry/src/main/ets/components/EditorExportMenu.ets` | `download.svg` |
| 二级入口箭头 | `entry/src/main/ets/components/EditorExportMenu.ets` | `chevron_right.svg` |

### 设置中心

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 设置项进入二级页 | `entry/src/main/ets/components/home/SettingsOverlay.ets` | `chevron_right.svg` |
| 关闭设置中心 | `entry/src/main/ets/components/home/SettingsOverlay.ets` | `x.svg` |
| 二级页返回 | `entry/src/main/ets/components/home/SettingsOverlay.ets` | `arrow_left.svg` |
| 二级页关闭 | `entry/src/main/ets/components/home/SettingsOverlay.ets` | `x.svg` |
| 关于页应用图标 | `entry/src/main/ets/components/home/SettingsOverlay.ets` | `startIcon.png` |

### 编辑页大纲面板

| 位置 | 文件 | 使用图标 |
| --- | --- | --- |
| 关闭大纲 | `entry/src/main/ets/pages/EditorPage.ets` | `x.svg` |

## 建议继续补充的 SVG 素材

这些素材不是当前构建必需，但如果后续希望让工具栏更完整，可以继续补：

| 建议文件名 | 用途 |
| --- | --- |
| `undo_2.svg` | 撤回 |
| `redo_2.svg` | 重做 |
| `heading_1.svg` | 一级标题 |
| `heading_2.svg` | 二级标题 |
| `heading_3.svg` | 三级标题 |
| `heading_4.svg` | 四级标题 |
| `heading_5.svg` | 五级标题 |
| `pilcrow.svg` | 正文段落 |
| `bold.svg` | 加粗 |
| `italic.svg` | 斜体 |
| `highlighter.svg` | 高亮 |
| `strikethrough.svg` | 删除线 |
| `code_2.svg` | 行内代码 |
| `sigma.svg` | 行内公式 / 块级公式 |
| `quote.svg` | 引用 |
| `list.svg` | 无序列表 |
| `list_ordered.svg` | 有序列表 |
| `list_checks.svg` | 待办列表 |
| `indent_increase.svg` | 增加缩进 |
| `indent_decrease.svg` | 减少缩进 |
| `link.svg` | 插入链接 |
| `image.svg` | 插入图片 |
| `table.svg` | 插入表格 |
| `separator_horizontal.svg` | 分隔线 |
| `check.svg` | 多选选中状态 |

## 0.12.1 验收记录

```text
Version metadata: 0.12.1
SVG media directory: Fixed
Internal SVG icon replacement: Connected
Missing SVG reference scan: Passed
Conflict marker scan: Passed
DevEco assembleHap: Passed
```
