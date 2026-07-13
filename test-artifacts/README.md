# 软件测试目录

本目录集中保存 MarkdownNotebook 的测试计划、测试报告、截图和测试日志。

```text
test-artifacts
├── README.md
├── phase-1
│   ├── test-plan.md
│   └── test-report.md
├── phase-2
│   └── test-report.md
├── phase-3
│   └── test-report.md
├── phase-4
│   └── test-report.md
├── phase-5
│   └── test-report.md
├── phase-6
│   └── test-report.md
├── phase-8
│   └── test-report.md
├── phase-9
│   └── test-report.md
├── phase-10
│   └── test-report.md
├── phase-11
│   └── test-report.md
├── phase-12
│   └── test-report.md
├── phase-13
│   └── test-report.md
└── phase-14
    └── test-report.md
```

## 当前状态

- 当前应用版本：`0.14.6`
- 当前阶段：第十四次迭代自动化验收修复版
- 当前测试报告：[phase-14/test-report.md](./phase-14/test-report.md)

## 测试代码位置

HarmonyOS 对测试源码有固定目录要求，因此测试代码不移动到本目录：

- `entry/src/test`：不依赖设备的本地单元测试。
- `entry/src/ohosTest`：需要模拟器或真机执行的设备测试。

## 文件约定

每个开发阶段建立独立子目录：

```text
test-artifacts
├── phase-1
├── phase-2
└── phase-n
```

阶段目录可以包含：

- `test-plan.md`：测试范围、用例和通过标准。
- `test-report.md`：实际执行结果、缺陷和结论。
- `screenshots`：必要的测试截图。
- `logs`：经过筛选且不包含隐私数据的测试日志。

不要在测试资料中保存真实用户笔记、账号信息、设备密钥或签名材料。
