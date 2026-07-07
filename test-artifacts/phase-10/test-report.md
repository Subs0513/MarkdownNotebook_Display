# 第十次迭代测试报告

| 项目 | 内容 |
| --- | --- |
| 应用版本 | 0.10.6 |
| 阶段 | 第十次迭代：数据可靠性与整库交换（最终更新） |
| 测试类型 | 本地纯逻辑测试、静态一致性检查、手工回归清单 |
| 测试日期 | 2026-06-27 |

## 测试范围

- 整库快照构建、JSON 序列化和解析。
- 文件夹层级、笔记内容、收藏状态、删除状态、创建时间和更新时间保留。
- 恢复计划在文件夹 key 冲突、文件夹重名和笔记重名时不覆盖现有数据。
- 恢复计划中父子文件夹 key 映射保持一致。
- 统一命名策略处理非法字符、空标题、超长标题和重复标题。
- Repository 初始化失败与未初始化错误转换为应用层错误。
- 编辑页导出菜单文案使用“导出为 .md 文件”。
- 外部 `.md` 文件双击打开后直达编辑页，并在保存时尝试写回原文件。
- 同一外部 `.md` 文件重复打开时复用已有笔记，不在首页生成重复副本。
- 旧版 `router` API 移除后的首页到编辑页状态切换。
- 桌面入口名称和图标资源一致性。

## 自动化覆盖

新增本地纯逻辑用例：

```text
libraryExchange normalizes unsafe names with the shared naming strategy
libraryExchange serializes and parses a complete library snapshot
libraryExchange plans restore without overwriting existing folders or notes
```

## 静态一致性检查

```text
Version metadata: 0.10.6
AppScope versionName: 0.10.6
AppScope versionCode: 1000018
APP_VERSION: 0.10.6
APP_RELEASE_LABEL: 第十次迭代最终版
LibraryExchangeService: Present
Naming strategy: Present
Repository error wrapper: Present
Export menu .md label: Fixed
External markdown open and write-back flow: Improved
Legacy router API removal: Completed
Launcher icon and label: Fixed
External duplicate import: Fixed
Final update in iteration: Yes
Local static consistency checks: Passed
```

## 手工回归清单

1. 导出当前笔记库快照，确认快照中包含所有笔记和文件夹层级。
2. 将快照导入已有数据的应用，确认不会覆盖现有笔记和文件夹。
3. 构造重名笔记和重名文件夹，确认恢复后自动追加序号。
4. 构造重复文件夹 key，确认恢复后新 key 可预期且子文件夹 parentKey 同步映射。
5. 构造非法字符、空标题和超长标题，确认命名策略生成安全名称。
6. 模拟数据库初始化失败，确认页面收到应用层错误提示而不是底层异常文本。
7. 从系统文件管理器双击 `.md` 文件，确认应用直接进入编辑页。
8. 修改外部打开的 `.md` 文件内容并保存/返回，确认原文件内容被写回。
9. 连续多次双击打开同一个 `.md` 文件，确认首页只保留最新一次打开对应的笔记卡片。
10. 重新安装应用后确认桌面显示 `MarkdownNotebook` 名称和正式图标。
11. 返回首页、最近删除只读打开、外部文件打开、编辑页返回前保存流程均不再依赖旧版 `router` API。

## 结论

第十次迭代已最终完成整库交换核心逻辑、命名冲突策略、Repository 应用层错误包装、外部文件写回、重复打开去重、导航技术债收口和桌面入口资源修复。本地静态一致性检查已通过；系统文件选择器入口、真实压缩包导入导出、系统备份恢复和完整设备回归转入后续迭代/发布前验证。
