---
name: ios-debugger-agent
description: Build, run, and debug iOS apps on Simulator. Use when launching an app, inspecting simulator UI or logs, or diagnosing runtime behavior. Works for UIKit and SwiftUI, CocoaPods and SPM.
---

# iOS Debugger Agent

## Overview
Build and run the current scheme on a booted iOS simulator, drive its UI, and capture logs.

Capability split — follow it:
- **Build / run / install / launch / screenshot / accessibility tree** → XcodeBuildMCP tools, referred to below by bare function name (e.g. `build_run_sim`, `screenshot`). The live in-session name may carry a namespace prefix (e.g. `mcp__plugin_build-ios-apps_xcodebuildmcp__build_run_sim`) — **match by function name from the loaded tool list; do not hardcode the prefix.**
- **UI semantic driving (find element, tap, type, scroll, assert)** → prefer the `ios-simulator-skill` (accessibility-driven, stable, low-token) over pixel coordinates.
- **Code navigation / diagnostics** → `swift-lsp` plugin.

## Core Workflow
Follow this sequence unless the user asks for a narrower action.

### 1) Discover the simulator
- Call `list_sims` and pick the one with state `Booted`. If several iOS runtimes exist, prefer the one the user named, else a recent iPhone.
- If none are booted, you may boot one with `boot_sim` (ask first unless the user already asked to run).

### 2) Detect the project shape (CocoaPods vs plain)
- If the repo has a `Podfile` / `*.xcworkspace`, this is a **CocoaPods** project: you MUST build the `.xcworkspace`, never the bare `.xcodeproj`.
- **Pre-build self-check**: if the build later fails with `The sandbox is not in sync with the Podfile.lock`, run `pod install` in the repo, then rebuild. (Run it proactively if `Podfile`/`Podfile.lock` changed or the repo was just cloned.)
- The app scheme is usually the product target's own scheme — ignore the dozens of Pod dependency schemes (`Alamofire`, `Moya`, `Pods-*`, etc.).

### 3) Set session defaults
- Call `session_set_defaults` with:
  - `workspacePath` (CocoaPods) or `projectPath` (plain)
  - `scheme` for the app target
  - `simulatorId` from the booted device
  - Optional: `configuration: "Debug"`

### 4) Build + run
- Call `build_run_sim` (no args needed once defaults are set).
- **If the build fails**, read the error; handle the CocoaPods sandbox case above, otherwise retry (optionally `preferXcodebuild: true`) or escalate to the user before any UI interaction.
- **After a successful build, verify the app actually rendered** — call `screenshot` (and/or `snapshot_ui` for the accessibility tree) and look at it. A blank frame or stuck launch screen is a failure to launch, not success.
- If the app is already built and only launch is requested, use `launch_app_sim`.
- If bundle id is unknown:
  1) `get_sim_app_path`
  2) `get_app_bundle_id`

## UI Interaction & Debugging
When asked to inspect or drive the running app:

- **Map the screen / find elements** → use the `ios-simulator-skill` (`screen_mapper.py`, `navigator.py --find-text/--find-type`). It reads the accessibility hierarchy and returns structured elements — far more reliable than coordinates.
- **Tap / type / scroll** → `navigator.py --find-text "Login" --tap`, `--enter-text "..."`, etc. from the `ios-simulator-skill`.
- **Visual confirmation** → `screenshot`; read the image, don't assume.
- **Accessibility snapshot (for assertions on labels/ids)** → `snapshot_ui`.
- This plugin's `.mcp.json` enables the `ui-automation` workflow, so XcodeBuildMCP UI tools may also be present; if you use them, go by the tool list actually loaded in-session rather than assuming names.

## Logs & Console Output
- Stream device logs scoped to the app (always available):
  ```bash
  xcrun simctl spawn "<udid>" log stream --level debug \
    --predicate 'processImagePath CONTAINS "<AppName>"'
  ```
  Run it with Bash `run_in_background` while you drive the app, then summarize the important lines.
- With the `logging` workflow enabled, XcodeBuildMCP may also expose log-capture tools — use them if present.

## Recording & Artifacts
- Single screenshots miss multi-step flows, non-contiguous taps, and timing bugs. For those, **record** with `record_sim_video` (`{start:true}` → drive → `{stop:true}`). The mp4 is for the user to replay; the model can't read mp4 — extract frames with ffmpeg (`-vf fps=1`) and Read those.
- Keep every screenshot / video / frame in **one per-run temp dir** (the session scratchpad, or `$TMPDIR/ios-run-<id>/`) and `rm -rf` it when the task ends. Default screenshots to `path` mode; use `base64` only for a one-off glance (it costs context tokens).
- Full record → frame-extraction → cleanup rules, plus the optional live mirror, live in the `ios-simulator-browser` skill.

## Troubleshooting
- Build fails on CocoaPods → `pod install`, then rebuild.
- Build still fails → retry with `preferXcodebuild: true`, or surface the exact error to the user.
- Wrong app launches → confirm the scheme and bundle id (you may be on a Pod scheme).
- UI elements not found → re-map the screen with the `ios-simulator-skill` after layout settles.
