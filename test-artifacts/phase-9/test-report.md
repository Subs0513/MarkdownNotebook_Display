# 第九次迭代测试报告

| 项目 | 内容 |
| --- | --- |
| 应用版本 | 0.9.2 |
| 阶段 | 第九次迭代：工具栏、Markdown 操作与 LaTeX 公式识别 |
| 测试类型 | 本地纯逻辑测试、静态一致性检查、手工回归清单 |
| 测试日期 | 2026-06-26 |

## 测试范围

- 行内公式 `$...$` 和 `\(...\)` 识别及基础数学显示。
- 块级公式 `$$...$$` 和 `\[...\]` 识别及基础数学显示。
- `\frac{...}{...}` 分数、`^` 上标、`_` 下标、`\sqrt{...}` 和常见数学符号转换。
- 行内代码、代码块和转义美元符号不被公式规则误解析。
- 表格表头、分隔线和数据行基础预览。
- 工具栏表格、行内公式、块级公式、任务切换和带语言占位代码块插入。
- 任务列表在 `- [ ]` 与 `- [x]` 之间切换。
- Markdown 语法文档与实现状态同步。

## 自动化覆盖

新增或更新本地纯逻辑用例：

```text
markdownParser parses inline math without touching inline code or escaped dollars
markdownParser renders common latex math into mathematical display text
markdownParser parses tables and block math as stable preview nodes
markdownTextTransforms builds code links images and dividers at the selection
markdownTextTransforms inserts tables and math formulas from toolbar actions
markdownTextTransforms toggles task list states without changing normal list text
```

## 静态一致性检查

```text
Version metadata: 0.9.2
AppScope versionName: 0.9.2
AppScope versionCode: 1000012
APP_VERSION: 0.9.2
APP_RELEASE_LABEL: 第九次迭代完成版
Inline math parser: Present
Latex math display renderer: Present
Block math parser: Present
Table parser: Present
Toolbar transform tests: Present
Local static consistency checks: Passed
```

## 手工回归清单

1. 在源码中输入 `$E=mc^2$` 和 `\(a+b\)`，切到预览后确认显示为类似 `E=mc²` 的数学形式。
2. 输入 `$\frac{1}{2}x^2$`、`$a_i$`、`$\alpha + \sqrt{x}$`，确认分数、上标、下标和符号被转换显示。
3. 输入块级公式 `$$...$$` 和 `\[...\]`，确认预览不会空白或崩溃，并尽量使用数学显示文本。
4. 输入 `` `$x$` `` 和代码块中的 `$x$`，确认不会被识别为公式。
5. 输入 `\$5`，确认预览按普通美元符号显示。
6. 使用工具栏插入表格，确认源码模板完整，预览能区分表头、分隔线和数据行。
7. 使用工具栏插入行内公式和块级公式，确认光标选区落在公式内容上。
8. 对 `- [ ] 任务` 使用任务切换，确认变为 `- [x] 任务`，再次切换可恢复。
9. 插入代码块，确认围栏带 `text` 语言占位。

## 结论

第九次迭代已完成 Markdown 工具栏扩展、基础表格预览和 LaTeX 公式基础数学显示的本地测试覆盖。完整 DevEco 构建、真机安装、长文档视觉回归和设备测试仍需在发布前执行。
