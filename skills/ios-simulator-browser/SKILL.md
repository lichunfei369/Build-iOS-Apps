---
name: ios-simulator-browser
description: Watch, record, and drive a running iOS Simulator; extract video frames for multi-step / timing bug analysis; render SwiftUI previews from importable Swift packages. Use when a user wants to see the running app, capture a screen recording of a flow, analyze a bug across multiple interactions, preview a SwiftUI view outside Xcode Canvas, or mirror the simulator for live viewing. (Claude Code has no in-app browser; observation is screenshot / recording based.)
---

# iOS Simulator Observation, Recording & Previews

> Adapted for Claude Code. The Codex original mirrored the simulator into an in-app browser via `serve-sim`. Claude Code has no in-app browser, so observation here is screenshot / screen-recording based, with an optional Chrome-based live mirror. The SwiftUI-preview host generator is preserved.

## Observe / Drive the Running Simulator

> Tool names below (`screenshot`, `snapshot_ui`, `record_sim_video`) are XcodeBuildMCP functions. The live name may be prefixed (e.g. `mcp__plugin_build-ios-apps_xcodebuildmcp__screenshot`) — match by function name from the loaded tool list, don't hardcode the prefix.

1. Get the Simulator UDID from the build/run workflow (`ios-debugger-agent`) or `xcrun simctl list devices available`.
2. Confirm a real frame is rendering before claiming success — a launched process is not proof of a healthy UI.
   - **Still frame** → `screenshot` (read the image).
   - **Element/label assertions** → `snapshot_ui` (accessibility tree, **text — no image, no token cost for "looking"**).
3. To interact (tap / type / scroll), use the `ios-simulator-skill` (accessibility-driven), not pixel coordinates.

**Prefer the accessibility tree over screenshots.** Finding elements, tapping, and asserting can all run on `snapshot_ui` / the `ios-simulator-skill` screen map — text, zero images. Only capture an image when a human must judge something *visual*.

## Record a Flow & Extract Frames (multi-step / timing / non-contiguous-tap bugs)

Single screenshots miss flows that play out over time: janky taps, multi-screen navigation, race conditions. Record instead.

1. **Record** the flow:
   ```
   record_sim_video({ start: true, fps: 30, outputFile: "<RUN_DIR>/flow.mp4" })
   …drive the app through the repro…
   record_sim_video({ stop: true })
   ```
   The mp4 is for a **human to replay** (QuickTime). It is the best artifact for "show me the bug happening."

2. **The model cannot read mp4.** Claude Code's Read tool handles images and PDF, not video. To let the model see the flow, extract frames with ffmpeg and Read those:
   ```bash
   # whole clip, 1 frame/sec
   ffmpeg -i "<RUN_DIR>/flow.mp4" -vf fps=1 "<RUN_DIR>/frame_%03d.jpg"
   # or just the suspicious window
   ffmpeg -ss 00:00:05 -to 00:00:10 -i "<RUN_DIR>/flow.mp4" -vf fps=2 "<RUN_DIR>/frame_%03d.jpg"
   ```
   Then Read `frame_*.jpg`.

3. **Be frugal with frames.** Each extracted frame is an image in context = tokens. Use `fps=1` (or lower), or clip to the few seconds that matter — never extract 30fps wholesale. If ffmpeg is missing: `brew install ffmpeg` (without it, recording is human-replay-only).

## Artifact Management (no junk-image buildup)

- Put **every** screenshot / mp4 / extracted frame under **one per-run directory**: your per-session scratchpad directory (provided to you each session), or `$TMPDIR/ios-run-<id>/`.
- `screenshot` defaults to **`path` mode** → writes a small optimized jpg (~20 KB) into `$TMPDIR`, which macOS purges automatically. For bulk testing, point artifacts at the per-run dir instead.
- Use `returnFormat: "base64"` only for a **one-off glance** — it skips disk but spends context tokens; bulk base64 will blow the context window.
- **On task end, delete the per-run dir** (`rm -rf "<RUN_DIR>"`). Exception: if an mp4 is meant for the user to replay, tell them the path and leave it.

## Optional: Live Mirror (serve-sim + claude-in-chrome)

Use this **only** when (a) a human wants to watch the simulator live, or (b) the app renders without accessibility info (games / Metal / pure canvas) so the accessibility tree is empty and pixels are the only signal.

1. `npx --yes serve-sim@latest "<udid>"` in a long-running terminal (install a cleanup trap; scope `--kill` to the udid).
2. Open the printed `localhost` URL with the `claude-in-chrome` MCP (Claude Code's real-Chrome controller — there is no in-app browser).
3. Caveats: the model still *sees* that page via screenshot; taps on the video stream are **pixel coordinates** (fragile); it needs serve-sim + a Chrome tab alive. For automated testing, prefer accessibility-driven interaction instead.

## SwiftUI Preview Workflow (Swift Package–backed)

Use the bundled launcher when previews live in an **importable Swift package**. It generates a disposable host project outside the user's source tree, installs and launches that host in Simulator, and watches the package for edits.

```bash
# <skill-root> = the absolute base directory Claude Code reports when it loads this skill.
node <skill-root>/scripts/swiftui-preview-browser.mjs \
  /absolute/path/to/Package.swift \
  --package-target "<target>" \
  --device "<simulator-udid>"
```

- Run with Bash `run_in_background` so watch mode keeps running. On a source edit it rebuilds a dylib and hot-swaps it into the running host without relaunching.
- Shows every preview variant in the target with in-simulator page controls; pass `--preview-filter <regex[, ...]>` to narrow (matches names/identifiers like `StatusRowView_Previews`).
- **Observe** with `screenshot` / `record_sim_video` against the printed UDID — no `serve-sim`, no browser required.

## Support Boundary

- Supports Swift Package–backed `PreviewProvider` and `#Preview` through the generated host.
- Does **not** edit the user's `.xcodeproj`, `.xcworkspace`, `Package.swift`, schemes, or build settings to force preview support.
- Previews living only inside an app target (not an importable package) are out of scope — run the app via `ios-debugger-agent` and screenshot/record the real screen.

## Proof

- UI QA → a `screenshot` of the simulator frame.
- Flow / timing QA → an mp4 (for the user) and/or extracted frames (for the model) covering the repro.
- Hot-reload QA → the launcher's `hot reloaded package preview ... in pid ...` line plus a post-edit `screenshot`.
