# MarkdownNotebook 第一阶段测试报告

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 测试日期 | 2026-06-22 |
| 测试依据 | `phase-1-test-plan.md` |
| 设备序列号 | 59GYD25A10201415 |
| 设备型号 | MRDI-W00 |
| 系统版本 | OpenHarmony-6.1.0.115 |
| 应用包名 | com.sebastian.markdownnotebook |
| 应用版本 | 0.0.8 |
| 构建类型 | Debug |
| 测试结论 | 有条件通过 |

## 执行摘要

| 类别 | 通过 | 失败 | 错误 | 未执行 |
| --- | ---: | ---: | ---: | ---: |
| 构建与安装 | 4 | 0 | 0 | 0 |
| 自动化测试 | 10 | 0 | 0 | 0 |
| 启动冒烟测试 | 1 | 0 | 0 | 0 |
| 计划内手工与边界测试 | 0 | 0 | 0 | 多项 |

自动化测试最终结果：

```text
Tests run: 10
Pass: 10
Failure: 0
Error: 0
Ignore: 0
```

## 构建与安装结果

### P1-BUILD-001：主 HAP 构建

结果：通过。

- ArkTS 编译成功。
- HAP 打包成功。
- HAP 签名成功。
- 生成 `entry-default-signed.hap`。

### P1-BUILD-002：测试 HAP 构建

结果：通过。

- `ohosTest` ArkTS 编译成功。
- 测试 HAP 打包和签名成功。
- 生成 `entry-ohosTest-signed.hap`。

### 主 HAP 安装

结果：通过。设备返回 `install bundle successfully`。

### 测试 HAP 安装

结果：通过。设备返回 `install bundle successfully`。

## 自动化测试结果

### Markdown 命令

| 用例 | 结果 |
| --- | --- |
| 标题级别限制 | 通过 |
| 常用 Markdown 片段生成 | 通过 |

### Markdown 解析

| 用例 | 结果 |
| --- | --- |
| 块级样式解析 | 通过 |
| 行内样式解析 | 通过 |

### 编辑器标签页

| 用例 | 结果 |
| --- | --- |
| 删除标签后新标签 ID 保持唯一 | 通过 |
| 关闭标签后选择相邻标签 | 通过 |

### Repository 与数据库

| 用例 | 覆盖内容 | 结果 |
| --- | --- | --- |
| persists note and folder changes | 创建文件夹、创建笔记、查询、正文更新、收藏、软删除、恢复、永久删除 | 通过 |
| persists favorite state changes | 添加收藏、读取收藏、取消收藏、再次读取 | 通过 |
| filters soft deleted notes and restores them | 未删除列表过滤、全部列表查询、软删除恢复 | 通过 |
| renames notes and keeps them when folders are deleted | 笔记重命名、删除文件夹、笔记保留并转为未分类 | 通过 |

## 启动冒烟测试

步骤：

1. 在设备上启动 `EntryAbility`。
2. 等待应用进程创建。
3. 查询应用进程。

结果：通过。

- Ability 启动返回 `start ability successfully`。
- 应用进程存在，测试时 PID 为 `39181`。

## 测试过程中发现的问题

### TEST-INFRA-001：设备测试数据库上下文无效

首次执行结果：

```text
Parameter error.Illegal context
Tests run: 1, Error: 1, Pass: 0
```

原因：

测试使用了 AbilityDelegator 的 AppContext，该上下文不能直接用于当前 RDB 初始化。

修复：

改为通过 `getCurrentTopAbility()` 获取测试 UIAbility，并使用 `ability.context` 初始化 Repository。

回归结果：

- 单个 Repository 用例通过。
- 扩展为 4 个 Repository 用例后全部通过。
- 合并纯逻辑测试后最终 10 个用例全部通过。

## 未执行项目

以下用例需要人工操作、清除应用数据、故障注入或更长时间的性能环境，本次没有执行：

1. 全新卸载后的首次启动建库。
2. 应用强制结束和重启后的 UI 数据恢复。
3. 文件夹创建、选中、长按、重命名和移动的触摸交互。
4. 三点菜单的点击热区、位置和层级。
5. 收藏后菜单文案从“收藏”切换为“取消收藏”的界面验证。
6. 正文自动保存状态的界面时序。
7. 输入正文后立即返回的保存验证。
8. 笔记和文件夹计数的界面一致性。
9. 最近删除列表的界面显示。
10. 100 KB、1 MB 正文性能测试。
11. 100 个文件夹、1000 篇笔记压力测试。
12. 数据库锁定、磁盘空间不足和写入失败注入。
13. 横屏、竖屏和不同屏幕尺寸适配。

未执行原因：

- 清除数据会删除设备上现有测试/用户数据，本次未擅自执行。
- 当前没有接入稳定的 ArkUI 自动化操作脚本。
- 故障注入和大数据测试尚未建设专用测试夹具。

## 编译警告与风险

### RISK-001：RDB API 异常警告较多

`RdbNoteRepository.ets` 中多个 RDB API 被编译器标记为“Function may throw exceptions”。

影响：

- 当前页面调用处有基础 `try/catch`，但 Repository 尚未统一转换错误类型。
- 数据库损坏、锁定、空间不足时的提示可能不够准确。

建议：

- 增加统一的 Repository 错误模型。
- 为数据库打开、查询和写入分别记录错误码。
- 增加错误注入测试。

### RISK-002：存在已弃用 API

当前仍使用旧版 `router` 和部分已弃用提示 API。

影响：

- 当前版本可以运行。
- 后续 SDK 升级可能增加兼容风险。

建议：在后续迭代迁移至新版 Navigation 和提示接口。

### RISK-003：UI 交互尚未自动回归

收藏菜单、重命名弹窗和触摸热区近期多次调整，但当前只有数据层自动化测试。

建议：下一步补充 ArkUI 自动化测试，至少覆盖三点菜单、收藏切换、重命名和最近删除。

## 结论

第一阶段的数据层和核心纯逻辑测试通过：

- 主 HAP 和测试 HAP均可构建、签名和安装。
- 应用可以在目标设备启动。
- 10 个自动化测试全部通过。
- Repository 的笔记、正文、文件夹、收藏、软删除、恢复和重命名操作通过设备实测。

由于首次安装、应用重启持久化、真实触摸交互和大数据边界尚未完整执行，本阶段结论为：

**有条件通过**

在发布或进入稳定版本前，必须完成未执行项目中的重启持久化、菜单交互、自动保存和数据压力测试。
