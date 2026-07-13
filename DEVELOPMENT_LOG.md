# MarkdownNotebook 开发日志

> 一个基于 ArkTS 与 ArkUI 的纯血鸿蒙 Markdown 笔记应用。

MarkdownNotebook 已进入正式发布后的 `1.0.x` 维护阶段，当前版本重点修复主页、弹层和公式预览一致性。

## 当前状态

```text
App Version: 1.0.1
Development Status: Released Product Maintenance
Platform: HarmonyOS
Language: ArkTS
UI Framework: ArkUI
```

### 1.0.1（公式与预览体验修正版）

- 将主页“新建笔记 / 外部导入 / 批量管理”操作区移出笔记滚动容器，列表滚动时操作区保持固定。
- 修正主页左上角侧栏按钮的状态图标映射，手机和平板展开、收起时不再显示相反图形。
- 笔记“更多”菜单增加窗口底部避让，根据菜单高度限制弹出位置，底部笔记的操作项不再被屏幕裁切。
- 设置弹窗按设备形态分流：手机使用纯色、无阴影的全屏设置页，消除居中面板下方露出的灰蓝色遮罩块；平板继续限制最大高度并在弹窗内部滚动。
- 更新渠道文案改为“华为应用市场（已上线）”，关于页与检查更新页统一显示 `1.0.1`。
- 设置“更多”新增“开源许可”，声明离线 MathJax 4.0.0、The MathJax Consortium 和 Apache License 2.0；许可证全文继续随安装包保留。
- 完整预览的表格单元格接入现有行内解析和 MathJax SVG 渲染，表格内 `$...$` / `\(...\)` 与对照模式保持一致。
- 应用版本更新为 `1.0.1`，`AppScope/app.json5` 中 `versionCode` 更新为 `1000101`。
- DevEco `assembleHap` 构建通过；保留既有 ArkTS 弃用与异常处理 warning。

### 0.15.3（第十五次迭代光感体验收尾版）

- 汇总并固化 `0.15.1` 至 `0.15.2` 的主页、设置、弹窗和编辑页沉浸光感适配成果。
- 保留主页搜索聚焦反馈、手机横屏右侧目录、平板目录顶部对齐和设置页 UX 转场时长修复。
- 同步更新 README、开发日志和开发计划中的当前版本、验收状态与后续重点。
- 应用版本更新为 `0.15.3`，`AppScope/app.json5` 中 `versionName` 更新为 `0.15.3`，`versionCode` 更新为 `1000043`。
- DevEco `assembleHap` 构建通过；仍保留既有 ArkTS warning。

### 0.15.2（第十五次迭代编辑页光感适配版）

- 主页搜索框补齐沉浸光感材质；获得焦点时增强边缘高光、阴影和轻微空间放大反馈。
- 根据 AGC UX 检测结果延长设置页全屏进入、关闭和二级页切换动画，避免转场实测时长低于 200ms。
- 编辑页顶栏、标签页、快捷控制按钮接入明暗主题光感材质与按压回弹。
- 格式工具组、视窗切换、保存状态条接入边缘高光和空间阴影。
- 编辑页目录面板、手机目录弹层与导出菜单统一接入沉浸光感材质。
- Markdown 正文输入和预览阅读区域保持原有纯净背景，不叠加光效。
- 手机横屏目录改为右侧窄侧栏并从右侧进出；手机竖屏继续使用底部目录弹层。
- 修复平板目录顶部被正文留白共同推移的问题，使目录贴齐工具栏底部。
- 应用版本更新为 `0.15.2`，`versionCode` 更新为 `1000042`。
- DevEco `assembleHap` 构建通过；仍保留既有 ArkTS warning。

### 0.15.1（第十五次迭代沉浸光感试验版）

- 主页快捷操作卡片加入柔光渐变、边缘高光、分层阴影和按压缩放反馈，笔记卡片增加轻量悬浮层次。
- 主页侧栏加入自适应明暗主题的光感渐变，菜单与文件夹选中态增加空间阴影。
- 设置首页条目、详情信息卡和设置面板统一接入光感材质；手机全屏设置布局继续保留既有安全区处理。
- 新增明暗主题光感资源令牌；编辑页在本次试验中保持不变。
- 当前工程兼容 API 22，因此采用 ArkUI 基础材质模拟；华为原生 HDS 沉浸光感（API 23）留待后续单独评估。
- 应用版本更新为 `0.15.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.15.1`，`versionCode` 更新为 `1000041`。
- DevEco `assembleHap` 构建通过；仍保留既有 ArkTS warning。

### 0.15.0（第十五次迭代布局修复首版）

- 设置中心接入主页已有的 `systemSafeTopVp` 系统避让区数据；手机全屏设置页使用“顶部安全区 + 14vp”内边距，设置首页及所有二级页不再与状态栏或刘海区域重叠。
- 手机端文件夹名称输入弹层由底部抽屉调整为屏幕中央圆角卡片，左右保留 16vp 安全间距。
- 修复侧栏展开时新建文件夹弹层跟随主页内容向右平移的问题：文件夹创建、创建子文件夹和重命名弹层提升到主页最外层，保持侧栏展开，并让遮罩及弹窗覆盖在侧栏上方、相对整屏居中。
- 应用版本更新为 `0.15.0`，`AppScope/app.json5` 中 `versionName` 更新为 `0.15.0`，`versionCode` 更新为 `1000040`。
- DevEco `assembleHap` 构建通过；仍保留既有 ArkTS warning，包括部分 `showToast` deprecated 和函数可能抛异常提示。

### 0.14.6（第十四次迭代自动化验收修复版）

- 修复华为自动化检测指出的底部批量管理胶囊低对比度问题：空选状态不再使用系统 disabled 透明态，改为高对比可读样式，并在点击时由业务逻辑拦截空选操作。
- 全屏页面转场时长统一提高到手机 260ms、中等窗口 300ms、宽屏 340ms，避免云测按帧数折算后低于 200ms。
- 设置页打开/关闭以及设置列表与详情页切换接入 `animateTo` 与 `TransitionEffect.opacity`，减少“下一帧直接切换”的 0ms 转场风险。
- `EntryAbility` 的方向策略由 `auto_rotation` 调整为 `auto_rotation_restricted`，保留自动旋转能力，同时遵守系统旋转锁定。
- 应用版本更新为 `0.14.6`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.6`，`versionCode` 更新为 `1000039`。
- DevEco `assembleApp` 构建通过；仍保留既有 ArkTS warning，包括部分 `showToast` deprecated 和函数可能抛异常提示。

### 0.14.5

**第十四次迭代收尾版**

- 手机端主页侧栏改为最小抽屉宽度，打开时将内容区整体推向右侧，内容区叠加半透明遮罩；点击遮罩会带动画收起侧栏。
- 手机端主页三个快捷操作支持长按气泡提示，搜索栏对齐官方样例并增强可读性。
- 编辑页右上角菜单新增“视窗”分组，使用 `code` 和 `eye` 图标切换“源码模式”和“预览模式”，补足手机端缺少渲染按钮的问题。
- Markdown 预览代码块改为可折行的 `Text + Span` 渲染结构，避免手机端长代码横向截断。
- 平板源码页底部留白收紧，编辑页内容更接近沉浸式展示。
- 对照模式左侧改为可编辑源码区，右侧预览随输入同步刷新。
- 细化手机横屏布局：主页卡片、搜索框和间距压缩，编辑页使用紧凑工具栏，手机横屏不启用对照双栏，目录仍使用底部面板。
- `EntryAbility` 增加 `orientation: auto_rotation`，允许应用窗口随设备横竖屏变化触发布局适配。
- 文件关联声明继续补齐 `FileOpen` linkFeature 和多种 URI/类型组合，增强系统文件管理器“打开方式”匹配能力。
- 应用版本保持为 `0.14.5`，`AppScope/app.json5` 中 `versionName` 为 `0.14.5`，`versionCode` 为 `1000038`。
- DevEco `assembleApp` 构建通过；仍保留既有 ArkTS warning，包括部分 `showToast` deprecated 和函数可能抛异常提示。

### 0.14.4

**第十四次迭代文件关联与编辑菜单更新**

- 继续排查系统文件管理器打开 `.md` 文件时不显示本应用的问题，结合日志确认系统选择器带有 `FileOpen` linkFeature。
- 在 `module.json5` 中为 `.md`、`.markdown`、`.txt` 的 file/datashare/content 路径匹配补充 `linkFeature: FileOpen`。
- 手机端编辑页渲染入口从顶部工具栏迁移到右上角菜单，避免窄屏工具栏被挤压。
- 编辑页导出菜单整理为“视窗”和“导出”两个分组，保持分享、导出能力不丢失。
- 应用版本更新为 `0.14.4`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.4`，`versionCode` 更新为 `1000037`。
- DevEco `assembleApp` 构建通过。

### 0.14.3

**第十四次迭代系统栏与安全区修复**

- 主页改为沉浸式系统栏展示，顶部仍保留安全区，修复深色模式下顶部/底部大黑边突兀的问题。
- 编辑页复用主页安全区数值，降低顶部工具栏过高和摄像头遮挡风险。
- 编辑页从主页打开时改为左右层级转场，避免父子页面关系使用淡入淡出造成层级感不清。
- 手机端设置页、最近删除批量管理提示和目录抽屉继续回归，修复侧栏按钮遮挡设置返回按钮等细节。
- 应用版本更新为 `0.14.3`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.3`，`versionCode` 更新为 `1000036`。
- DevEco `assembleApp` 构建通过。

### 0.14.2

**第十四次迭代对比度修复**

- 按华为自动化测试反馈提高文字、图标和 Markdown 预览语义色对比度，确保正文文字与背景对比度满足 4.5:1，图标或标题文字与背景对比度满足 3:1。
- 分离按钮/开关选中底色与蓝色文字语义色，修正深色模式下文件关联开关颜色不合适的问题。
- Markdown 预览不再直接使用解析层硬编码浅色，链接、公式、高亮、代码元信息等改为主题资源色。
- 首页与编辑页全屏切换使用 `UIContext.animateTo` 系统动画入口，按设备宽度采用 220/250/300ms 时长。
- 应用版本更新为 `0.14.2`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.2`，`versionCode` 更新为 `1000035`。
- DevEco `assembleApp` 构建通过；仍保留既有 ArkTS warning，包括部分 `showToast` deprecated 和函数可能抛异常提示。

### 0.14.1

**第十四次迭代目录修复**

- 修复手机端目录抽屉内容在剩余区域中居中显示的问题：目录列表容器改为自动高度，并让滚动区域顶部锚定，确保目录项从顶部开始排列。
- 应用版本更新为 `0.14.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.1`，`versionCode` 更新为 `1000034`。
- DevEco `assembleApp` 构建通过；仍保留既有 ArkTS warning，包括部分 `showToast` deprecated 和函数可能抛异常提示。

### 0.14.0

**第十四次迭代视觉与移动端修复**

- 参考官方样例重做主页侧栏控制按钮，使用官方圆形侧栏展开/收起图标，并补齐深色模式同名资源，避免深色模式下左上角图标不可见。
- 编辑页“目录”按钮改为与主页侧栏按钮同一套官方圆形资源，展开和收起状态分别使用不同图标。
- 手机端目录恢复为底部抽屉，内容从顶部开始排列，避免置顶遮挡正在编辑的正文。
- 设置页打开时隐藏 `SideBarContainer` 官方侧栏控制按钮，避免手机端遮挡设置页返回按钮。
- 最近删除页只读提示改为“以下文件为只读状态”，为“批量管理”等操作按钮保留空间。
- 主页多选入口改名为“批量管理”，批量管理状态保留批量移动和批量删除能力，并调整选中标记位置与点击反馈。
- 设置页文件关联项由勾选框改为右侧开关；隐私声明入口文案改为“查看完整隐私声明”。
- 应用版本更新为 `0.14.0`，`AppScope/app.json5` 中 `versionName` 更新为 `0.14.0`，`versionCode` 更新为 `1000033`。
- 当前环境中 DevEco/Hvigor 构建需要写入 `C:\Users\Puppet\.hvigor`，受沙盒权限限制未完成本轮构建；需在 DevEco Studio 或具备写入权限的环境中补跑构建和真机回归。

### 0.13.7

**第十三次迭代回归修复**

- 修复从编辑页返回首页后，首页设置、笔记更多菜单和新建文件夹等入口可能无法响应的问题：撤销无效的事件令牌转发调试方案，恢复主页子组件到父页面的直接回调；将设置、笔记更多、文件夹创建/重命名/删除、笔记移动/重命名/删除等首页弹层统一抽到 `Index.ets` 的 `buildHomeOverlays()`，并挂载到 `SideBarContainer` 的主页内容 `Stack` 内部，避免编辑页切换后外层兄弟弹层树失去响应或状态刷新异常。
- 修复插入 Markdown 表格后预览模式没有表格渲染结果的问题：预览器新增表格块渲染，对照预览保留表格行显示。
- 调整手机端大纲为顶部抽屉，不再从屏幕中部/底部浮出。
- 关闭源码编辑框的输入预览提示，避免输入文本后连续空格触发系统输入提示窗乱码。
- 外部导入文件编辑时，不再在自动保存阶段强制写回原始 URI，避免部分系统文件来源因权限不可持续而弹出“写回 Markdown 文件失败，请检查文件权限”；当前以应用内笔记副本稳定保存为主。
- 手机端编辑工具栏改为同一行横向布局，并同步底部输入区预留高度。
- 应用版本更新为 `0.13.7`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.7`，`versionCode` 更新为 `1000032`。

#### 0.13.7 回归问题排查记录

- 问题现象：从首页进入编辑页并返回后，首页的“设置”、笔记卡片“更多”和侧栏“新建文件夹”有按压反馈，但不会打开弹窗或执行后续动作；在部分中间方案中还出现过返回后无法再次进入编辑页、初始进入后所有按钮失效的问题。
- 判断过程：按压反馈说明不是透明遮罩拦截，也不是按钮完全不可点；临时加入父子组件点击日志后确认点击可以到达子组件或父组件，但状态变化后的弹层未稳定显示，问题更接近 ArkUI 组件树/层级生命周期在编辑页和首页互斥切换后的刷新异常。
- 无效尝试：单纯提高外层弹层 `zIndex`、条件渲染外层弹层、强制刷新首页 key、改用 `homeActionRequest` 事件令牌从子组件转发到父组件，都没有解决；其中事件令牌方案还增加了额外状态链路，最终撤销。
- 最终方案：保留 `editorVisible/homeVisible` 的应用内页面切换方式，但让主页按钮回到直接回调；把主页相关弹层从根 `Stack` 的 `SideBarContainer` 兄弟节点移动到 `SideBarContainer` 的内容区 `Stack` 内，与 `HomeContent` 同属主页内容子树。这样编辑页销毁/返回后，主页内容和弹层一起重建，状态更新可以正确触发展示。
- 验证结果：DevEco `assembleHap` 构建通过；实机回归确认编辑页返回主页后，“设置”“更多”“新建文件夹”和再次进入编辑页恢复正常。

版本号规则：

- `a.b.c` 中 `a` 为大版本号，用于未来正式发布版本迭代。
- `a.b.c` 中 `b` 为迭代次数。
- `a.b.c` 中 `c` 为本次迭代内的更新次数。

当前已经具备：

- 笔记和文件夹本地存储。
- Markdown 源码编辑。
- 编辑内容自动保存。
- Markdown 只读预览。
- 笔记收藏、重命名和移入最近删除。
- 文件夹创建、排序和删除。
- 基础多标签编辑。
- 标题与正文数据库搜索、收藏、回收站和文件夹管理。
- Markdown 文件导入、单篇导出、系统分享和系统打印。
- 常用 Markdown 编辑快捷键和 `==高亮==` 扩展语法。
- LaTeX 公式基础识别与基础数学排版显示。
- 外部 `.md` 文件导入/直达编辑页和重复打开去重；自动保存以应用内笔记副本为准，避免外部 URI 权限不可持续导致写回失败。
- 旧版 `router` API 移除，首页以应用内状态承载编辑页。
- 统一设备画像基础，首页和编辑页开始按窗口断点调整布局参数。
- 手机竖屏下的主页卡片、侧栏抽屉、编辑页标签/工具栏和设置中心面板开始专项压缩适配。
- 本地单元测试和 HarmonyOS 设备测试。

### 0.13.5

**第十三次迭代工具栏图标与视窗分组更新**
围绕横屏编辑页工具栏的视觉一致性和 SVG 图标资源接入继续整理。

- 将编辑页工具栏动作按钮改为纯图标按钮，不再使用“图标 + 文字”组合；按钮名称保留在 `accessibilityText` 中。
- 将“视窗”标签移到源码/预览/对照分段控件外侧，分组关系更清晰。
- 工具栏按钮、固定工具区和横向工具区统一圆角风格，与底部状态胶囊的圆润感保持一致。
- 新增 SVG 图标已匹配到标题、撤回、重做、加粗、斜体、高亮、删除线、代码、公式、链接、列表、待办和表格等工具栏动作。
- 将 `heading-1.svg`、`redo-2.svg`、`list-checks.svg` 等带连字符的资源文件改为下划线命名，符合 HarmonyOS 资源名只能使用字母、数字和下划线的规则。
- SVG 运行时资源继续保留在 `entry/src/main/resources/base/media`。自定义子文件夹不适合直接承载 `$r('app.media.xxx')` 运行时资源，否则资源编译器可能无法生成引用。
- 应用版本更新为 `0.13.5`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.5`，`versionCode` 更新为 `1000030`。
- 应用内发布标签更新为“第十三次迭代工具栏图标与视窗分组更新”。

验收情况：

```text
Version metadata: 0.13.5
Editor toolbar icon-only buttons: Updated
Editor toolbar rounded controls: Unified
View label outside segmented control: Updated
SVG toolbar mapping: Connected
SVG resource names: Normalized
SVG media subfolder: Not moved due to Harmony resource rules
DevEco assembleHap: Passed for 0.13.5
```

横屏工具栏、SVG 渲染、深色模式图标对比度和设备回归仍需在真机环境中验证。

### 0.13.4

**第十三次迭代竖屏交互与弹窗修复**
围绕手机竖屏可用性、深色模式弹窗和主页返回稳定性修复一组集中问题。

- 手机窄屏下编辑页大纲改为底部抽屉展示，不再从左侧挤占或遮挡正文输入区域。
- 修复编辑页退出后主页仍处于全屏窗口布局的问题；返回主页时恢复系统栏和非全屏布局，避免顶部设置按钮消失、主页点击失效。
- 返回主页时统一关闭笔记菜单、文件夹菜单、设置、重命名、移动、删除和新建文件夹等浮层，并在手机窄屏下重新收起侧栏。
- 首页手机顶部改为标题/设置与搜索框两行布局，并增加顶部安全距离，避免新建笔记后标题与状态栏重叠。
- 新建文件夹、重命名、永久删除、移动文件夹、文件夹操作、笔记更多菜单和插入链接弹窗改为响应式弹层：手机使用底部弹窗，宽屏保持居中或浮层。
- 上述弹层统一接入主题色资源，修复深色模式下白底、浅色输入框和文字看不清的问题。
- 侧栏菜单显示按 key 映射为正常中文，避免历史乱码标题影响手机竖屏菜单。
- 暂时删除编辑工具栏中的“图片”插入入口，`image` action 不再由工具栏插入；旧笔记中的图片解析和预览能力保留，图片插入后续重新设计。
- 设置页语法说明同步标注“图片预览保留，插入入口后续完善”。
- 应用版本更新为 `0.13.4`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.4`，`versionCode` 更新为 `1000029`。
- 应用内发布标签更新为“第十三次迭代竖屏交互与弹窗修复”。

验收情况：

```text
Version metadata: 0.13.4
Phone outline bottom sheet: Connected
System bar restoration after editor: Fixed
Home overlay cleanup on editor close: Connected
Phone home safe header: Updated
Responsive home dialogs: Updated
Dark mode dialog colors: Updated
Phone note/folder action sheets: Updated
Sidebar menu mojibake display: Fixed
Image insert toolbar entry: Removed
Image insert follow-up: Added to improvement notes
DevEco assembleHap: Passed for 0.13.4
```

手机竖屏真机仍需重点回归：外部文件打开后返回主页、侧栏按钮、设置按钮、全部弹窗、深色模式、输入法弹出后的编辑体验。

### 0.13.2

**第十三次迭代横屏对照视窗更新**
围绕横屏编辑效率新增视窗切换能力。

- 横屏模式下新增“视窗”三段按钮，支持源码、预览和左右对照展示。
- 左右对照模式下左侧保留源码编辑，右侧使用逐行 Markdown 预览；完整块级排版仍保留在单独预览模式。
- 删除工具栏中旧的单独“预览/源码”切换按钮，横屏模式统一使用“视窗”三段按钮切换。
- 对照模式下源码区和逐行预览区统一 23vp 行高、顶部 padding 和底部预留区，让左侧最顶上一行与右侧最顶上一行按源码行号对齐。
- Markdown 预览标题解析改为正则识别 1-6 级标题，兼容行首缩进和 BOM，避免 H1 被按普通文本显示。
- 对照模式下源码侧和逐行预览侧接入同步滚动，一侧滚动时另一侧直接复用同一个 `Scroller.currentOffset()` 纵向位置，避免高度估算造成错位。
- 移除对照模式中的标题、空行、段落、列表和代码块高度估算映射，改为两侧同构行列表同步，修复越滚越不同步的问题。
- 对照预览改为单行裁剪展示，避免长文本换行后内容互相覆盖、黏在一起；需要完整换行排版时使用“预览”模式。
- 纯源码模式清理编辑区顶部留白并收窄底部预留区，避免工具栏下方和状态栏上方出现两块突兀的白色空框。
- 对照模式左侧源码展示改为独立 `MarkdownSplitSourceView`，不再嵌套 `TextArea` 内部滚动，修复源码滚到中段后无法继续下滑、滚动条异常和同步被截断的问题。
- 外部文件打开流程增加独立打开事件序号，修复从系统文件管理器打开后停留在主页、需要再次点开笔记的问题。
- 竖屏不显示三段视窗按钮，避免压缩工具栏；如果从横屏对照切回竖屏，会自动退回源码或预览单栏。
- 对照视图复用现有源码数据和分屏滚动组件，不改变保存、撤回、重做和外部文件写回链路。
- 应用版本更新为 `0.13.2`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.2`，`versionCode` 更新为 `1000027`。
- 应用内发布标签更新为“第十三次迭代横屏对照视窗更新”。

验收情况：

```text
Version metadata: 0.13.2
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
Portrait fallback: Connected
DevEco assembleHap: Passed for 0.13.2
```

横屏/竖屏切换、对照视图同步滚动、外部文件直达编辑页和设备回归仍需在设备环境中验证。

### 0.13.1

**第十三次迭代代码块体验更新**
围绕 Markdown 代码块输入和 Typora 风格预览完成体验增强。

- 输入三个反引号后按回车会自动补全为成对代码围栏，并把光标停在代码内容空行。
- Markdown 预览中的代码围栏不再直接显示原始反引号，而是显示为代码框标题、行号、竖线分隔和代码正文。
- 代码块内容按行显示左侧行号，中间使用竖线分隔，右侧保留等宽代码文本。
- 行内代码颜色更新为独立代码语义色，与普通正文区分。
- 新增浅色/深色代码语义资源，后续可继续用于完整代码块背景和语法高亮。
- 修正早期 RichEditor 字符模拟方案，Markdown 预览改为 ArkUI 组件树渲染，代码块使用真实背景、边框、行号栏和代码内容区。
- 新增轻量代码 tokenizer，先覆盖关键字、字符串、注释、数字、操作符和普通文本的多色标注。
- 当前实现基于 ArkUI 原生组件树；更细粒度语法高亮后续需要语言级 tokenizer。
- 应用版本更新为 `0.13.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.1`，`versionCode` 更新为 `1000026`。
- 应用内发布标签更新为“第十三次迭代代码块体验更新”。

验收情况：

```text
Version metadata: 0.13.1
Code fence enter completion: Connected
Typora-like code block frame: Connected
Typora-like code block line numbers: Connected
Lightweight code syntax colors: Connected
Inline code semantic color: Updated
Code theme tokens: Added
Native rendering path: ArkUI component tree
DevEco assembleHap: Pending for 0.13.1
```

完整 DevEco 构建、真机输入法回车行为、预览模式代码块视觉和深色模式对比度仍需在设备环境中验证。

### 0.13.0

**第十三次迭代开发版**
启动第十三次迭代：视觉系统、深色模式与资源整理。

- 本次迭代目标调整为统一浅色/深色主题色，补齐 `dark/element` 资源，并逐步清理页面中散落的颜色、字号、间距和圆角定义。
- 后续重点检查首页、编辑页、设置中心、弹层和菜单在深色模式下的对比度与层级关系。
- 系统状态栏、导航栏和应用背景一致性列入本迭代视觉回归范围。
- 工具栏、状态栏、弹层和菜单将建立统一视觉规则，减少页面级临时样式。
- 补齐 `base/element/color.json` 与 `dark/element/color.json` 的同名主题资源，覆盖页面背景、侧栏背景、表面色、文字、图标、边框、强调色和危险色。
- 首页主内容、首页侧栏、设置中心、编辑页顶部栏、编辑工具栏、编辑页主体和 Markdown 预览面板已开始接入主题资源。
- 设置中心弹层已移除固定浅色主体、固定深色文字和固定浅色列表项，主入口、二级页、信息卡片、文件关联行、图标和强调按钮改为跟随主题资源。
- 保留 Markdown 语法渲染中的代码、链接、公式、引用等语义颜色，后续单独建立 Markdown 语义色规则。
- 应用版本更新为 `0.13.0`，`AppScope/app.json5` 中 `versionName` 更新为 `0.13.0`，`versionCode` 更新为 `1000025`。
- 应用内发布标签更新为“第十三次迭代开发版”。

验收计划：

```text
Version metadata: 0.13.0
Iteration: 13
Light theme tokens: Added
Dark theme tokens: Added
Home content theme resource adoption: Connected
Home sidebar theme resource adoption: Connected
Settings center theme resource adoption: Connected
Editor shell theme resource adoption: Connected
Markdown semantic colors: Pending
Action overlays and menus theme resource adoption: Pending
Dark mode contrast pass: Pending device verification
System bar visual alignment: Planned
DevEco assembleHap: Pending for 0.13.0
```

### 0.13.0 

已完成版本元数据切换和第一批主题资源接入；完整 DevEco 构建、真机安装、深色模式视觉检查和设备回归仍需在本迭代后续执行。

### 0.12.3

**第十二次迭代主页操作区更新**
围绕主页新建、导入和多选入口完成交互调整。

- 主页顶部操作区调整为“新建笔记 / 外部导入 / 多选”三段式入口。
- 新增主页“外部导入”入口，调用系统文档选择器选择 `.md`、`.markdown` 或 `.txt` 文件，并复用现有外部文件导入流程。
- 新增显式多选模式；普通状态下笔记卡片不再显示多选圆框。
- 普通列表和最近删除列表的选中控件统一改为与设置页文件关联一致的系统 Checkbox 样式。
- 最近删除页保留只读提示，并提供“多选”和“全部永久删除”入口。
- 应用版本更新为 `0.12.3`，`AppScope/app.json5` 中 `versionName` 更新为 `0.12.3`，`versionCode` 更新为 `1000024`。

验收情况：

```text
Version metadata: 0.12.3
Home action strip: Updated
Home external import picker: Connected
Explicit multi-select mode: Connected
Recycle bin multi-select style: Updated
System checkbox selection style: Connected
```

完整 DevEco 构建、真机文件选择器导入流程和设备回归仍需在 DevEco Studio 与设备环境中执行。

### 0.12.2

**第十二次迭代修复和文件关联更新**
围绕主页重命名、系统返回、设置中心和系统文件打开能力完成修复与补充。

- 修复主页文件重命名后搜索列表仍显示旧标题的问题；重命名成功后会同步刷新普通列表和搜索结果。
- 从文件管理器打开的外部 Markdown/text 文件按无重命名权限处理，应用内禁止重命名；应用内新建草稿仍可重命名。
- 修复编辑页长按标签重命名后顶部标签不立即刷新，需要退出再进入才显示新名称的问题。
- 统一主页面和编辑页新建笔记默认名称为“未命名笔记”。
- 为主页面增加系统级返回处理：编辑页返回主页，设置二级页返回设置首页，弹层优先关闭，主页根状态下需要连续返回两次才退出到桌面。
- 设置“关于”页应用图标改为使用当前应用图标资源 `app_icon`。
- “检查更新”按钮改为跳转华为应用市场应用详情页。
- 文件关联静态声明补充 `text/markdown`、`text/x-markdown` 和 `text/plain`，覆盖 `file`、`datashare` 和 `content` 三类 URI 来源。
- 外部文件导入标题识别补充 `.markdown` 和 `.txt`，并增强 Want 参数中的 URI 提取兼容性。
- 设置中心新增“文件关联”页面，可选择应用内建议处理的 `.md`、`.markdown`、`.txt` 类型。
- 应用版本更新为 `0.12.2`，`AppScope/app.json5` 中 `versionName` 更新为 `0.12.2`，`versionCode` 更新为 `1000023`。

验收情况：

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

本次已完成完整 Hvigor `assembleHap` 构建，`CompileResource`、`CompileArkTS`、打包和签名均通过。设备文件管理器是否显示本应用仍需安装新版 HAP 后在真机文件管理器中验证，因为系统打开方式依赖安装包静态声明和系统对文件类型的识别结果。

### 0.12.1

**第十二次迭代图标资源更新**
完成应用内部 SVG 矢量图标替换和资源目录修复。

- 将已提供的 SVG 图标素材接入首页、侧栏、编辑页顶部栏、编辑器工具栏、设置中心、导出菜单、笔记操作弹层和文件夹操作弹层。
- 修复 HarmonyOS 资源编译限制导致的 `base/media/icons` 子目录扫描失败问题；SVG 资源已平铺到 `entry/src/main/resources/base/media`。
- 将带连字符的 SVG 文件名统一改为下划线命名，避免资源引用名称不兼容。
- 更新代码引用为 `$r('app.media.xxx')`，不再使用 `$r('app.media.icons.xxx')`。
- 更新 `SVG_ICON_REPLACEMENT_MAP.md`，记录当前 SVG 替换状态、资源目录规则和仍保留的启动图 PNG 资源。
- 应用版本更新为 `0.12.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.12.1`，`versionCode` 更新为 `1000022`。

验收情况：

```text
Version metadata: 0.12.1
SVG media directory: Fixed
Internal SVG icon replacement: Connected
Missing SVG reference scan: Passed
Conflict marker scan: Passed
DevEco assembleHap: Passed
```

本次已完成完整 Hvigor `assembleHap` 构建，`CompileResource`、`CompileArkTS`、打包和签名均通过。当前仍保留若干既有 ArkTS 警告，主要为 `showToast` 废弃提示和部分函数可能抛异常提示。

### 0.12.0

**第十二次迭代开发版**
启动第十二次迭代：手机比例专项适配。

- `DeviceProfile` 增加手机竖屏专用布局判断和主页、编辑页、设置页尺寸策略。
- 首页搜索框、标题、笔记卡片、新建入口和列表间距开始按手机窄屏压缩。
- 首页侧栏在手机宽度下改用更接近抽屉的宽度，避免展开后占满横向空间。
- 编辑页顶部标签宽度在手机上缩短，顶部操作按钮同步收紧。
- 编辑页工具栏在窄屏下改为固定常用按钮与横向工具区上下排列，保留预览、撤回、重做等高频入口。
- Markdown 源码编辑区增加手机底部留白，降低输入法和右下角状态胶囊遮挡正文的风险。
- 设置中心在手机宽度下改为近似全屏单页面板，二级页内容不再被固定宽度卡片挤窄。
- 新增本地纯逻辑测试，覆盖手机主页堆叠、卡片高度、编辑器紧凑工具栏、标签宽度、源码底部留白和设置弹层宽度。
- 应用版本更新为 `0.12.0`，`AppScope/app.json5` 中 `versionName` 更新为 `0.12.0`，`versionCode` 更新为 `1000021`。

验收情况：

```text
Version metadata: 0.12.0
Phone home sizing rules: Added
Phone sidebar drawer width: Connected
Editor compact toolbar: Connected
Editor source keyboard padding: Connected
Settings phone full-page panel: Connected
DeviceProfile mobile sizing tests: Added
```

完整 DevEco 构建、手机竖屏输入法遮挡验证和多设备截图矩阵仍需在 DevEco Studio 与实机/模拟器上执行。

### 0.11.1

**第十一次迭代开发版**
启动第十一次迭代：设备识别与响应式布局基础。

- 新增 `DeviceProfile` 统一窗口画像模块，集中计算宽度、高度、方向、宽高比、断点和布局模式。
- 首页根容器接入 `onAreaChange`，按窗口画像在手机和自由窗口下自动收起侧栏。
- 首页标题避让、搜索框宽度和内容区左右留白改为从统一画像获取。
- 编辑页根容器接入 `onAreaChange`，大纲窗口和右下角状态胶囊根据窗口宽度调整。
- 编辑页大纲按钮改为左侧分栏显示，正文编辑区随大纲展开向右让位；大纲内容保持置顶。
- 工具栏移除六级标题按钮，改为“正文”按钮；快捷键从 `Ctrl+6` 调整为 `Ctrl+0`，用于将当前标题行恢复为正文。
- 根据上架审核意见，删除自建首次启动隐私弹窗和本地同意状态拦截；隐私声明入口保留在设置中心并继续打开华为托管协议页面。
- 新增第十一次迭代手工验收矩阵，覆盖手机竖屏、手机横屏、平板竖屏、平板横屏和自由窗口。
- 应用版本更新为 `0.11.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.11.1`，`versionCode` 更新为 `1000020`。

验收情况：

```text
DeviceProfile module: Added
Home responsive profile: Connected
Editor responsive profile: Connected
DeviceProfile unit cases: Added
Toolbar body action: Added
Custom privacy popup: Removed
Unterminated quote scan: Passed
```

完整 DevEco 构建和多设备截图矩阵仍需在 DevEco Studio 与实机/模拟器上执行。

### 0.10.6

**第十次迭代最终更新**
修复外部 Markdown 文件重复打开导致首页重复显示的问题：

- 数据库版本升级到 3，`notes` 表新增 `external_uri` 字段和索引。
- 外部 `.md` 导入时优先按 URI 查找已有笔记，存在时更新内容并直接打开，不再创建重复笔记。
- 对旧版本已经产生的同名同内容重复项，保留最新一条并清理安全可识别的重复副本。
- 编辑页保存、重命名、自动保存和整库快照流程都会保留 `externalUri`，避免后续打开丢失外部文件映射。
- 应用版本更新为 `0.10.6`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.6`，`versionCode` 更新为 `1000018`。
- 应用内发布标签更新为“第十次迭代最终版”，本条作为第十次迭代最后一次更新记录。

验收情况：

```text
Version metadata: 0.10.6
External duplicate import: Fixed
External markdown write-back mapping: Preserved
APP_RELEASE_LABEL: 第十次迭代最终版
Local static consistency checks: Passed
```

完整 DevEco 构建、数据库升级和同一 `.md` 文件多次双击打开回归仍需在设备上执行；后续功能开发转入第十一次迭代。

### 0.10.5

修复桌面启动入口显示异常：

- 将 `EntryAbility_label` 从占位文本 `label` 改为 `MarkdownNotebook`。
- 将 Ability 图标和启动页图标统一指向正式 `app_icon`，避免桌面继续显示默认四宫格图标。
- 将 AppScope 正式图标同步到 entry 模块资源，保证 Ability 入口可以正确引用。
- 应用版本更新为 `0.10.5`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.5`，`versionCode` 更新为 `1000017`。

验收情况：

```text
Version metadata: 0.10.5
Launcher label: MarkdownNotebook
Launcher icon: app_icon
Local static consistency checks: Passed
```

完整 DevEco 构建、重新安装后的桌面图标刷新验证仍需在设备上执行。

### 0.10.4

补齐第七次迭代遗留的旧版 `router` API 移除目标：

- 首页打开编辑页改为应用内状态切换，不再调用 `router.pushUrl()`。
- 编辑页改为接收 `initialNoteId`、`initialReadOnly` 和 `initialExternalFileUri`，不再调用 `router.getParams()`。
- 编辑页返回通过 `onBack` 回调交给首页处理，不再调用 `router.back()`。
- 顶部栏移除旧版 `router.back()` 兜底。
- 页面清单仅保留 `pages/Index`，编辑页作为组件由首页直接承载。
- 应用版本更新为 `0.10.4`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.4`，`versionCode` 更新为 `1000016`。

验收情况：

```text
Version metadata: 0.10.4
Legacy router API removal: Completed
External markdown direct editor flow: Kept
Local static consistency checks: Passed
```

完整 DevEco 构建、真机安装和文件管理器双击打开回归仍需在 DevEco Studio 和设备上执行。

### 0.10.3

增强外部 Markdown 文件打开和写回流程：

- 外部 `.md` 文件双击打开后，应用导入内容并直接进入编辑页。
- 编辑页保存、返回、切换标签、分享或导出前，会同步保存本地笔记并尝试写回原始 Markdown 文件 URI。
- 编辑过程中增加延迟写回原文件，减少只在退出时保存导致的修改丢失风险。
- 外部文件读取增加 `openSync` fallback，兼容部分 `file`、`datashare`、`content` URI 不能直接 `readText` 的情况。
- Ability 入口除 `want.uri` 外，也尝试从 `want.parameters.uri` 和 `want.parameters.fileUri` 提取文件 URI。
- 应用版本更新为 `0.10.3`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.3`，`versionCode` 更新为 `1000015`。

验收情况：

```text
Version metadata: 0.10.3
External markdown open flow: Improved
External markdown write-back: Added
Local static consistency checks: Passed
```

完整 DevEco 构建、文件管理器双击打开实机验证和不同 URI 来源回归仍需在设备上执行。

---

### 0.10.2

修正第十次迭代内的导出菜单文案：

- 编辑页导出菜单保留“分享”和“导出为 .md 文件”两个入口。
- 将原“导出为 md 文件”补齐为“导出为 .md 文件”，与文件扩展名写法保持一致。
- 应用版本更新为 `0.10.2`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.2`，`versionCode` 更新为 `1000014`。

验收情况：

```text
Version metadata: 0.10.2
Export menu .md label: Fixed
Local static consistency checks: Passed
```

---

### 0.10.1

完成第十次迭代“数据可靠性与整库交换”核心能力：

- 新增 `LibraryExchangeService`，提供笔记库快照构建、JSON 序列化、解析和恢复合并计划。
- 快照覆盖文件夹层级、笔记内容、收藏状态、删除状态、创建时间和更新时间。
- 恢复计划不会覆盖现有数据，重复文件夹 key、重名文件夹和重名笔记会自动生成可预期的新名称。
- 新增 `namingStrategy`，统一非法字符、空标题、超长标题和重名处理。
- 首页新建笔记、文件夹命名和 Markdown 导出文件名接入统一命名策略。
- 新增 `RepositoryError`，数据库未初始化和初始化失败会转换为应用层错误。
- `RdbNoteRepository` 初始化失败改为抛出应用层错误，避免直接暴露底层异常。
- 新增本地纯逻辑测试，覆盖快照序列化/解析、恢复冲突合并和命名策略。
- 新增第十次迭代测试报告和手工回归清单。
- 应用版本更新为 `0.10.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.10.1`，`versionCode` 更新为 `1000013`。

验收情况：

```text
Version metadata: 0.10.1
Library snapshot tests: Added
Restore merge plan tests: Added
Naming strategy tests: Added
Repository error wrapper: Added
Local static consistency checks: Passed
```

完整 DevEco 构建、系统文件选择器入口、真机安装和设备回归仍需在发布前执行。

---

### 0.9.2

修正第九次迭代中的公式渲染深度：

- 新增 `markdownMathRenderer.ets`，将常见 LaTeX 公式转换为基础数学显示文本。
- 支持 `^` 上标、`_` 下标、`\frac{...}{...}` 分数、`\sqrt{...}` 平方根和常见希腊字母/数学符号。
- 行内公式和块级公式预览不再只是换色显示原始文本，而会显示如 `E=mc²`、`¹⁄₂x²`、`aᵢ`、`α + √(x)` 这类数学形式。
- 保持本地离线实现，不引入外部公式排版引擎；复杂矩阵、多行对齐和分段函数仍作为后续 Typora 级渲染方向。
- 新增本地纯逻辑测试覆盖公式数学显示文本转换。
- 应用版本更新为 `0.9.2`，`AppScope/app.json5` 中 `versionName` 更新为 `0.9.2`，`versionCode` 更新为 `1000012`。

验收情况：

```text
Version metadata: 0.9.2
Latex math display text tests: Added
Local static consistency checks: Passed
```

完整 DevEco 构建、真机安装和设备回归仍需在发布前执行。

---

### 0.9.1

完成第九次迭代“工具栏、Markdown 操作与 LaTeX 公式识别”：

- 工具栏增加分组提示，并新增表格、行内公式、块级公式和任务切换入口。
- 代码块插入改为带 `text` 语言占位，便于后续语法高亮和语言识别。
- 新增表格模板插入、任务列表勾选/取消勾选、行内公式和块级公式插入。
- Markdown 预览新增基础表格识别，表头、分隔线和数据行使用可读降级显示。
- Markdown 预览新增 LaTeX 公式识别，支持 `$...$`、`\(...\)`、`$$...$$` 和 `\[...\]`。
- 公式内容使用专门样式显示，保持本地、离线和安全可用；暂不引入外部公式排版引擎。
- 公式解析避开代码块和行内代码，转义美元符号按普通文本处理。
- 新增本地纯逻辑测试，覆盖行内公式、块级公式、表格预览、任务切换、表格插入和公式插入。
- 新增第九次迭代测试报告和手工回归清单。
- 应用版本更新为 `0.9.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.9.1`，`versionCode` 更新为 `1000011`。

验收情况：

```text
Version metadata: 0.9.1
Inline math tests: Added
Block math tests: Added
Table preview tests: Added
Toolbar transform tests: Added
Manual regression checklist: Added
Local static consistency checks: Passed
```

完整 DevEco 构建、真机安装和设备回归仍需在发布前执行。

---

### 0.8.1

完成第八次迭代“编辑页面体验完善”：

- 编辑器顶部标签收窄并改用更稳定的关闭按钮触发区域，减少多标签切换和关闭时的误触。
- 最近删除笔记打开时在编辑器顶部显示“只读”状态，并禁用新建标签和标签重命名入口。
- 工具栏新增统一可用性规则：只读、预览和加载失败状态下禁用编辑类按钮，预览模式需要先切回源码再编辑。
- 底部保存状态按“编辑中、保存中、已保存、保存失败”提供不同颜色和边框，保存失败更容易识别。
- 链接、图片地址、导出菜单和标签重命名弹层改为互斥打开，避免多个浮层互相遮挡。
- 新增 `editorUiStateHelper`，集中维护编辑页工具栏状态、保存状态视觉和弹层互斥规则。
- 新增本地纯逻辑测试，覆盖工具栏可用性、阻塞提示、保存状态样式和弹层互斥。
- 新增第八次迭代测试报告和手工回归清单。
- 应用版本更新为 `0.8.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.8.1`，`versionCode` 更新为 `1000010`。

验收情况：

```text
Version metadata: 0.8.1
Editor toolbar state tests: Added
Save status visual tests: Added
Overlay exclusivity tests: Added
Manual regression checklist: Added
Local static consistency checks: Passed
```

完整 DevEco 构建、真机安装和设备回归仍需在发布前执行。

---

### 0.7.1

第六次迭代已按 `development_plan.md` 校正确认为完成到 `0.0.16`。从本版本开始进入第七次迭代，采用新的 `a.b.c` 版本规则：

- `a` 为大版本号，用于未来正式发布版本迭代。
- `b` 为迭代次数。
- `c` 为本次迭代内的更新次数。

本次更新：

- 应用版本更新为 `0.7.1`，`AppScope/app.json5` 中 `versionName` 更新为 `0.7.1`，`versionCode` 更新为 `1000009`。
- 应用内版本常量更新为 `0.7.1`，发布状态标记为“第七次迭代开发版”。
- README、开发计划和开发日志同步进入第七次迭代。
- 第七次迭代目标为导航迁移与技术债清理，重点处理弃用的 `router` API。

验收情况：

```text
Iteration 6 status: Completed at 0.0.16
Version metadata: 0.7.1
Iteration 7 status: Started
Version scheme: a.b.c documented
```

---

### 0.0.16

围绕主页、设置中心、分享和文件夹管理继续打磨，作为 0.0.16 稳定测试版本：

- 删除“最近笔记”入口，主页默认进入“全部笔记”。
- 修复首页文件列表和侧边栏内容被垂直居中的问题，列表恢复置顶排列并保持纵向滚动。
- 设置中心的软件图标从“设置”标题移至“关于”页面。
- 修复笔记重命名后首页列表不立即显示新名称的问题。
- 首页和编辑页中新建笔记统一为空白正文，并自动生成不重复标题。
- 分享功能改为先生成真实 `.md` 文件，再调用系统分享面板。
- 文件夹模型增加父级字段，数据库版本升级到 2，旧文件夹默认迁移为根目录文件夹。
- 新建和重命名文件夹时自动避开重复名称。
- 移除文件夹长按菜单中的移动功能，保留新建子文件夹和层级展示能力。
- 文件夹侧边栏支持父子层级展示，子文件夹缩进显示。
- 应用版本更新为 `0.0.16`，`AppScope/app.json5` 中 `versionName` 更新为 `0.0.16`，`versionCode` 更新为 `1000008`。

本地静态检查：

```text
Version metadata: 0.0.16
Recent-notes menu: Removed
Home list top alignment: Implemented
Blank unique note creation: Implemented
Folder duplicate-name guard: Implemented
Folder hierarchy display: Implemented
Local static consistency checks: Passed
```

完整 DevEco 构建、真机安装和设备回归仍需在发布前执行。

---

### 0.0.15

完善主页、最近删除、编辑器工具栏与隐私协议接入，作为 0.0.15 稳定测试版本：

- 主页文件列表新增多选能力，支持选中多个文件后批量移入最近删除。
- 最近删除页面新增多选批量恢复、批量永久删除，以及一键全部永久删除能力。
- 最近删除中的文件进入编辑页后强制只读打开，阻止保存、编辑类工具按钮、新建标签和重命名等修改行为。
- 主页的全部、最近、收藏、最近删除列表统一改为顶部排列；空状态提示不再居中堆在页面中部。
- 主页文件名展示统一补充 `.md` 扩展名，仅影响列表显示，不修改数据库中的真实标题。
- 编辑页顶部工具栏拆分为两个悬浮卡片：左侧固定显示预览、撤回、重做，右侧为可横向滑动的其余 Markdown 工具。
- 编辑页预览按钮状态调整为源码模式显示空心圆，渲染结果模式显示实心圆，便于识别当前状态。
- 编辑页工具栏文案优化：`H1-H6` 改为 `标题1-标题6`，`加粗`、`斜体`、`高亮` 改为 `加粗(B)`、`斜体(I)`、`高亮(H)`。
- 调整编辑页工具栏左右边距与两个悬浮卡片间距，使用内边距保证卡片不会贴屏幕边缘。
- 恢复主页设置按钮为文本风格齿轮，避免系统 emoji 风格图标导致视觉不一致。
- 隐私协议接入华为托管协议链接：
  `https://agreement-drcn.hispace.dbankcloud.cn/index.html?lang=zh&agreementId=1978669157268348096`
- 首次启动隐私弹窗和设置页“隐私声明”均新增完整隐私声明打开入口。
- 隐私声明摘要按华为托管协议内容更新，覆盖个人信息收集与使用、个人信息管理、信息存储地点及期限、联系方式等内容。
- 应用版本更新为 `0.0.15`，`AppScope/app.json5` 中 `versionName` 更新为 `0.0.15`，`versionCode` 更新为 `1000007`。

验收情况：

```text
Version metadata: 0.0.15
Privacy agreement link: Connected
Home multi-select flow: Implemented
Recycle bin batch actions: Implemented
Deleted-note read-only mode: Implemented
Editor toolbar split layout: Implemented
Local static consistency checks: Passed
```


---

### 0.0.14

**稳定测试版**
进入稳定测试并完善设置、隐私与发布信息：

- 设置中心的七个入口全部接入可滚动的二级页面。
- 二级页面使用独立标题和返回按钮，内容统一从顶部、左侧开始排列。
- 新增 Markdown 语法、问题反馈、检查更新、隐私声明、个人信息清单、关于和服务协议页面。
- 新增首次启动隐私同意弹窗，同意状态持久保存在本机。
- 隐私状态读取完成前不加载笔记；拒绝隐私条款时退出应用。
- 补充开发者郭朝阳（Sebastian）和反馈邮箱 `subs0513@outlook.com`。
- 明确应用上线后通过华为应用市场检查和安装更新。
- 应用版本更新为 `0.0.14`，发布状态标记为“稳定测试版”。
- 修复首页笔记列表和侧栏内容超过可视区域后无法滚动的问题。
- 最近删除页面移除新建笔记入口及空列表提示，避免提供与回收站语义冲突的操作。
- 同步更新 README、开发计划、项目结构和测试资料。

验证结果：

```text
Main HAP build: Passed
Test HAP build: Passed
Release status: Stable testing
```

### 0.0.13

完成第五阶段首页功能闭环，并增强编辑器、文件交换与系统集成：

- 首页搜索框同时匹配笔记标题和正文。
- 文件夹创建、文件夹重命名和笔记移动改为真实可持久化交互。
- 编辑工具栏采用 Word 风格分组，并补充按钮无障碍说明。
- Markdown 新增 `==高亮==` 扩展语法及预览渲染。
- 新增 Typora 风格标题、粗体、斜体、链接、代码块、高亮、缩进和历史快捷键。
- 补充 `Ctrl+A` 全选与 `Ctrl+S` 立即保存，高亮快捷键调整为 `Ctrl+H`。
- 文件名并入标签页，长按标签页可重命名；编辑/预览入口并入工具栏。
- 工具栏改为浅白灰悬浮卡片和“图标 + 名称”按钮，底部状态栏改为灰色悬浮胶囊。
- 编辑器标签页改为左对齐水平列表，多标签支持横向滑动。
- 右上角菜单新增分享、导出 Markdown 和系统打印，并补充导出文件名与打印转义测试。
- 修复 `Ctrl+1` 一级标题动作映射，完整覆盖 `Ctrl+1` 至 `Ctrl+6` 标题快捷键测试。
- 首页搜索下沉到 Repository 数据库查询，并补充标题与正文搜索设备测试。
- 打印改为等待隐藏打印页面加载完成后再调用系统打印，避免慢设备打印空白。
- 模式按钮文案改为“预览/源码”，与实际切换状态保持一致。
- 打印 Web 改为按需创建，并在打印成功、失败或取消后释放，避免打印返回后长期占用资源。
- 注册 `.md`/Markdown 系统文件关联，外部文件读取后创建本地笔记并进入编辑器。
- 主 HAP 已通过编译、打包和签名。

验证结果：

```text
Local tests defined: 33
Device tests defined: 5
Test HAP build: Passed
```

主 HAP 与测试 HAP 均成功编译、打包和签名。第四阶段的 32 个自动化用例曾全部执行通过；0.0.13 新增后的 38 个用例已通过编译，完整设备执行仍列入发布前回归。

### 0.0.12

完成第四阶段 Markdown 语法与编辑交互：

- 根据 `MARKDOWN_SYNTAX.md` 检查解析链路，补充粗斜体、链接与图片标题、加号列表、嵌套引用和硬换行支持。
- 工具栏改为读取当前光标与选区；标题、引用和列表作用于当前行或选中行，行内语法包装选中文字。
- 补齐 H1-H6、删除线、图片、缩进、反向缩进、撤销和重做操作。
- 链接和图片新增地址输入弹层，不再只能插入固定示例地址。
- 支持无选区占位内容、操作后选区恢复、列表回车续写、空列表退出和有序列表编号递增。
- 支持 Tab / Shift+Tab 缩进，以及 Ctrl+Z / Ctrl+Y 撤销和重做。
- 将文本变换和编辑历史拆分为纯逻辑模块，补充对应自动化测试。

### 0.0.11

修复第三阶段回归问题：

- 最近删除中的三点菜单现在同时提供“恢复文件”和“永久删除”。
- “恢复文件”调用 Repository 取消软删除，并立即刷新首页列表与分类数量。
- 修复源码切换到渲染模式后 RichEditor 内容为空的问题。
- 根因是只读拦截同时阻止了 `onReady` 中的控制器写入。
- 调整为初始化渲染期间允许控制器写入，渲染完成后再阻止用户修改。
- 新增恢复菜单文案和 RichEditor 初始化写入时序测试。

验证结果：

```text
Tests run: 19
Pass: 19
Failure: 0
Error: 0
Ignore: 0
```

设备界面冒烟验证通过：打开已有笔记并点击“渲染”后，RichEditor 包含实际正文，不再显示空白。

---

### 0.0.10

完成第三阶段“可靠预览与 Markdown 渲染”开发：

- 将 `markdownInlineParser` 正式接入 RichEditor 预览。
- 支持粗体、斜体、删除线、行内代码、链接和图片片段渲染。
- 代码内容使用等宽字体，链接和删除线使用对应文本装饰。
- 图片仅接受 HTTP、HTTPS 和本地文件地址，非法地址显示错误占位。
- 图片保留替代文字，加载失败时仍能识别原内容。
- 转义标记、未闭合标记和未闭合代码块按稳定文本处理。
- 预览继续保持只读，源码编辑仍是唯一正文修改入口。
- 最近删除中的三点菜单改为“永久删除”。
- 永久删除前新增二次确认，确认后调用 Repository 彻底删除。
- 新增 Markdown 边界和删除菜单测试。

验证结果：

```text
Tests run: 18
Pass: 18
Failure: 0
Error: 0
Ignore: 0
```

主 HAP 和测试 HAP 均完成编译、打包、签名和设备安装。

---

### 0.0.9

完成第二阶段“编辑与自动保存”开发：

- 引入 `EditorViewModel`，集中管理标题、正文、保存状态和保存时序。
- 编辑器支持直接修改笔记标题。
- 标题与正文共用 700 毫秒防抖自动保存。
- 返回、系统返回、切换标签和关闭标签前立即保存。
- 保存失败后最多自动重试 3 次，底部状态栏显示重试进度。
- 保存请求串行执行，避免较旧请求覆盖后续编辑。
- Repository 保存后返回数据库实际写入的修改时间。
- 首页只向编辑器传递笔记 ID，并在重新显示时刷新数据。
- 返回首页后可更新标题、摘要、修改时间及最近编辑排序。
- 新增自动保存防抖、快速返回保存和失败重试测试。

验证结果：

- 主 HAP 构建、打包和签名成功。
- `ohosTest` HAP 构建、打包和签名成功。
- 两个 HAP 均已成功安装到连接设备。
- 当时设备处于锁屏状态，自动化测试运行器未能启动；相关用例已在 0.0.10 完整回归通过。

---

### 0.0.8

这次开发主要完成项目结构重整、第一阶段本地存储以及第二阶段部分编辑功能。

#### 项目结构重整

- 重新梳理 HarmonyOS Stage 模型工程结构。
- 将代码划分为：
  - `pages`：页面协调。
  - `components`：可复用 UI。
  - `models`：数据模型。
  - `repositories`：数据访问。
  - `markdown`：Markdown 命令、解析与渲染。
  - `utils`：通用工具。
  - `constants`：编辑器常量。
- 将首页组件移动到 `components/home`。
- 将 Markdown 代码从 `utils` 迁移到独立的 `markdown` 目录。
- 缩减 `Index.ets` 的 UI 代码，使页面主要负责状态和业务协调。
- 统一系统栏控制逻辑。
- 更新项目结构文档和分阶段开发计划。

详细结构见 [文件结构.md](./文件结构.md)。

#### 第一阶段：本地数据存储

第一阶段目标是让笔记和文件夹在应用关闭后仍然保留。

完成内容：

- 扩展笔记模型：
  - 标题与正文。
  - 所属文件夹。
  - 收藏状态。
  - 软删除状态。
  - 创建时间与修改时间。
- 扩展文件夹模型：
  - 唯一键。
  - 标题。
  - 排序值。
  - 创建时间与修改时间。
- 新增 `NoteRepository` 接口。
- 新增 `RdbNoteRepository` 实现。
- 使用 HarmonyOS RDB 保存笔记和文件夹。
- 创建数据表和常用查询索引。
- 实现笔记与文件夹的增删改查。
- 支持收藏、取消收藏、软删除、恢复和永久删除。
- 删除文件夹时保留其中的笔记，并将笔记转为未分类状态。

#### 首页接入真实数据

- 删除硬编码演示数据。
- 首页改为从 Repository 异步加载数据。
- 增加加载中、真实空状态、加载失败和重新加载。
- 新建笔记和文件夹时立即写入数据库。
- 文件夹重命名、移动和删除接入持久化。
- 分类和文件夹数量根据真实数据计算。

#### 编辑与自动保存

- 首页使用笔记 ID 打开编辑器。
- 编辑器根据 ID 从数据库重新加载内容。
- Markdown 源码编辑加入 700 毫秒防抖自动保存。
- 返回首页、切换标签和关闭标签前立即保存。
- 底部状态栏显示：
  - 正在加载。
  - 编辑中。
  - 保存中。
  - 已保存。
  - 保存失败。
- 新建编辑标签时创建真实笔记。
- Markdown 预览调整为只读，避免富文本修改无法转换回 Markdown。

#### 首页笔记操作

- 移除笔记卡片外部显示不完整、点击区域不准确的收藏星标。
- 将笔记操作统一放入三点菜单。
- 三点菜单当前提供：
  - 添加收藏或取消收藏。
  - 重命名文件。
  - 移入最近删除。
- 收藏操作直接使用笔记 ID 更新数据库。
- 修复收藏后菜单仍显示旧状态的问题。
- 增加收藏成功与取消收藏成功提示。
- 新增笔记重命名输入弹窗。
- 重命名结果写入数据库。
- 调整操作菜单层级与点击区域。

#### 软件测试

重新整理测试结构：

```text
entry/src/test
└─ 本地纯逻辑测试

entry/src/ohosTest
└─ HarmonyOS 设备测试

test-artifacts/phase-1
├─ test-plan.md
└─ test-report.md
```

自动化测试最终结果：

```text
Tests run: 10
Pass: 10
Failure: 0
Error: 0
Ignore: 0
```

测试覆盖：

- Markdown 命令生成。
- Markdown 块级与行内解析。
- 编辑器标签页逻辑。
- 笔记和文件夹 CRUD。
- 正文保存。
- 收藏与取消收藏。
- 软删除与恢复。
- 笔记重命名。
- 删除文件夹后保留笔记。

主 HAP 和测试 HAP 均完成编译、打包、签名和设备安装。应用启动冒烟测试通过。

详细测试资料：

- [第一阶段测试计划](./test-artifacts/phase-1/test-plan.md)
- [第一阶段测试报告](./test-artifacts/phase-1/test-report.md)

---

### 0.0.7

- 拆分 `EditorPage.ets`。
- 继续改进 `Index.ets`。
- 初步形成页面、组件和工具代码分层。

##

### 0.0.6

- 改进首页 `Index.ets`。
- 调整首页布局和交互结构。

### 0.0.5

- 进入集中修复问题阶段。
- 当时主要待办：
  - 改进顶部导航栏。
  - 拆分 `EditorPage.ets`。

> 一堆 Bug 等着修，今儿做不动了。

---

## 2026-03-19

### 0.0.4

- 修复 Markdown 渲染问题。
- 调整 RichEditor 的渲染流程。

### 0.0.3

- 开始拆分页面文件。
- 将部分编辑器 UI 从页面中提取为组件。

### 0.0.2

- 改进为沉浸式编辑模式。
- 调整系统状态栏和导航区域显示。

### 0.0.1

- 新建编辑器页面。
- 建立首页到编辑器的基础跳转。

### 0.0.0

- 编写主页面 `Index.ets`。
- 完成应用首页的第一版布局。

