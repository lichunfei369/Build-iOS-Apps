# Build iOS Apps

在 iOS 模拟器上**构建、运行、调试、自动化测试、性能/内存分析、UI 打磨**的 Claude Code 插件。
支持 **UIKit 与 SwiftUI**、**CocoaPods 与 SPM**。

一个统一入口 `/iosgo` 按意图把任务分诊到 9 个专项 skill;底层由 **XcodeBuildMCP + ios-simulator-skill + swift-lsp** 三者协同完成。

---

## 快速开始

```
/iosgo run        # 构建并在模拟器跑起来
/iosgo leaks      # 抓内存泄漏 / retain cycle
/iosgo profile    # 性能采样(启动 / 运行时延迟)
/iosgo            # 不带参数 → 先问你要做哪一类
```

也可以**直接用自然语言**描述需求,对应 skill 会自动触发,不必记命令。例如:

- “跑模拟器,登录页帮我截图看看”
- “点密码登录,输入账号密码,点登录,把日志总结给我”
- “这个列表滑动卡顿,排查一下”
- “HomeVC 这个文件太大了,帮我重构”

---

## 功能(9 个 Skill)

| Skill | 做什么 | 什么时候用 |
|---|---|---|
| **ios-debugger-agent** | 构建运行 + UI 自动化驱动 + 日志捕获(运行类核心) | 跑起来 / 启动到某页 / 看界面 / 点按输入 / 看日志 |
| **ios-simulator-browser** | 观察模拟器画面、录屏抽帧、SwiftUI 预览、可选实时镜像 | 看运行画面 / 录制多步 bug / 渲染 SPM 包预览 |
| **ios-memgraph-leaks** | 内存泄漏 / retain cycle 取证(before-after 证据) | 内存增长 / 泄漏 / 循环引用 |
| **ios-ettrace-performance** | ETTrace 采样,符号化火焰图分析 | 启动慢 / CPU 热点 / 运行时延迟 |
| **ios-app-intents** | App Intents / App Shortcuts / Siri / Spotlight / 小组件动作 | 把 app 动作暴露到系统层 |
| **swiftui-ui-patterns** | SwiftUI 布局 / 导航 / 状态 / 组件模式与示例 | 写或重构 SwiftUI 界面 |
| **swiftui-view-refactor** | SwiftUI 视图重构(MV 优先,拆分大 View) | 臃肿 View / 理顺数据流与 Observation |
| **swiftui-performance-audit** | SwiftUI 运行时性能审查(先看代码,再要 profile) | SwiftUI 卡顿 / 过度刷新 / 掉帧 |
| **swiftui-liquid-glass** | iOS 26+ Liquid Glass 玻璃材质 UI 的实现与审查 | 采用 / 检查 Liquid Glass |

---

## 底层工具

### XcodeBuildMCP（插件自带，已启用 `simulator + ui-automation + debugging + logging` 全部 workflow）

| 类别 | 工具 |
|---|---|
| 构建 / 运行 | `build_sim`、`build_run_sim`、`clean`、`list_schemes`、`discover_projs`、`show_build_settings` |
| 模拟器生命周期 | `list_sims`、`boot_sim`、`open_sim`、`install_app_sim`、`launch_app_sim`、`stop_app_sim` |
| UI 自动化 | `snapshot_ui`（无障碍树+elementRef）、`tap`、`type_text`、`swipe`、`drag`、`gesture`、`long_press`、`touch`、`button`、`key_press`、`key_sequence`、`wait_for_ui`、`batch` |
| 观察 / 录制 | `screenshot`、`record_sim_video` |
| LLDB 调试 | `debug_attach_sim`、`debug_breakpoint_add/remove`、`debug_continue`、`debug_stack`、`debug_variables`、`debug_lldb_command`、`debug_detach` |
| 测试 / 覆盖率 | `test_sim`、`get_coverage_report`、`get_file_coverage` |
| 信息 / 会话 | `get_app_bundle_id`、`get_sim_app_path`、`session_set_defaults`、`session_show_defaults` |

> 实际工具名带命名空间前缀 `mcp__plugin_build-ios-apps_xcodebuildmcp__<工具>`,skill 里按功能名引用即可。

### ios-simulator-skill（顶层 skill）

无障碍语义驱动的 UI 操作脚本（`screen_mapper.py` / `navigator.py`），是 UI 查找、点击、输入的首选方式（比像素坐标稳、省 token）。

### swift-lsp（官方插件）

Swift 代码导航、诊断、重构定位。

---

## 关键约定

- **UI 驱动优先无障碍语义**(`snapshot_ui` / `ios-simulator-skill`),而非盲点像素坐标。
- **CocoaPods 项目用 `.xcworkspace`**;依赖变更或刚拉代码先 `pod install` 再构建。
- **运行日志自动落盘**:`build_run_sim` 返回里带 `runtimeLogPath` / `osLogPath`,操作后直接读即可。
- **产物管理**:截图 / 录屏 / 抽帧统一落临时目录、收尾清理。录屏 mp4 给人回放,模型分析用 `ffmpeg` 抽帧(`-vf fps=1`)后读帧图。

---

## 依赖

- **XcodeBuildMCP** —— 插件 `.mcp.json` 自带(`npx xcodebuildmcp@latest`)。
- **ios-simulator-skill** —— UI 语义驱动,本插件多处依赖。
- **swift-lsp** —— 代码导航 / 诊断。
- **系统**:Xcode + 命令行工具;CocoaPods 项目需 `pod install`。
- **ffmpeg** —— 录屏抽帧(`brew install ffmpeg`)。
- 可选:**ettrace** —— `ios-ettrace-performance` 用(`brew install emergetools/homebrew-tap/ettrace`)。

---

## 安装 / 更新

安装(本地 marketplace):

```bash
# 把 <plugin-dir> 换成本插件目录的实际路径(路径含空格时用引号包裹)
claude plugin marketplace add "<plugin-dir>"
claude plugin install build-ios-apps@build-ios-apps-local
```

> ⚠️ 修改插件源后,cache 是**副本**,必须重装刷新 —— 光 `/reload-plugins` 读的是旧 cache:
>
> ```bash
> claude plugin uninstall build-ios-apps@build-ios-apps-local
> claude plugin install   build-ios-apps@build-ios-apps-local
> ```
> 然后在会话里 `/reload-plugins`。
