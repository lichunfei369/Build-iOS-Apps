---
description: iOS 开发统一入口 —— 构建运行 / 调试 / 性能 / 内存 / SwiftUI / App Intents 分诊
argument-hint: "[run|debug|leaks|profile|ui|intents] 可选意图,后接自由描述"
---

# iOS 开发统一入口

你是这套 `build-ios-apps` 插件的总调度。根据用户输入(`$ARGUMENTS`)判断意图,**加载并遵循对应 skill**,不要自己另起一套流程。

底层能力分工(始终遵守):
- **构建 / 运行 / 安装 / 截图 / 日志 / scheme 发现** → XcodeBuildMCP(`mcp__xcodebuildmcp__*`)。
- **UI 语义驱动(找元素、点按、输入、滚动、断言)** → 优先用 `ios-simulator-skill`(accessibility 驱动,稳且省 token),而非像素坐标。
- **代码导航 / 诊断 / 重构定位** → `swift-lsp` 插件。
- CocoaPods 项目必须用 `.xcworkspace`;依赖变更或刚拉代码先 `pod install` 再构建。

## 分诊表

| 用户意图(关键词) | 加载的 skill |
|---|---|
| 跑起来 / run / 构建运行 / 启动到某页 / 看界面 | `ios-debugger-agent`(构建运行 + UI 驱动 + 日志) |
| 卡顿 / 慢 / 启动耗时 / CPU / 火焰图 / profile | SwiftUI 用 `swiftui-performance-audit`;需要采样用 `ios-ettrace-performance` |
| 内存 / 泄漏 / retain cycle / 内存增长 | `ios-memgraph-leaks` |
| Siri / 快捷指令 / Shortcuts / Spotlight / 小组件动作 | `ios-app-intents` |
| SwiftUI 布局 / 导航 / 状态 / 组件 / 重构 | `swiftui-ui-patterns` / `swiftui-view-refactor` |
| Liquid Glass / iOS 26 玻璃材质 | `swiftui-liquid-glass` |
| 在浏览器看模拟器 / SwiftUI 预览 | `ios-simulator-browser`(已适配:截图/录屏,无 Codex 内置浏览器依赖) |

## 流程

1. **判定意图**:从 `$ARGUMENTS` 或上下文识别上表中的一类;不明确就用一句话向用户确认是哪类。
2. **加载对应 skill** 并严格执行其中的工作流。
3. **跨 skill 协作**:性能/内存类 skill 需要先把 app 跑到目标流程时,先用 `ios-debugger-agent` 构建运行,再交回专项 skill。
4. **验证后再下结论**:运行类任务必须截图/快照确认真有界面渲染,而不是"进程起来了"就算成功。

无参数时,先问用户要做哪一类(给出上表的几个选项),再进入对应 skill。
