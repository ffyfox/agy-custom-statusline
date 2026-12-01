# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-01

### Changed

- **Streamlined bilingual READMEs & reference manuals**: Simplified `README.md` and `README.zh-CN.md` into focused landing pages centered on `/statusline-config` onboarding, added SVG previews (`assets/presets-preview*.svg`, `assets/tui-preview*.svg`), and moved full CLI references, the 19-widget catalog, color schemes, and troubleshooting into `docs/reference.md` and `docs/reference.zh-CN.md`. No configuration migration is required.
- **Guided setup Windows notes**: Updated `/statusline-config` skill instructions with PowerShell script path resolution, first-time `--install` restart guidance when `agy` is already running, and Windows isolated-desktop `--ui` guidance.
- **Cross-platform CI & test coverage**: Added `windows-latest` (Node 22) to the GitHub Actions CI matrix alongside `ubuntu-latest` (Node 18/20/22), and expanded `test/verify.js` with Windows regression tests.

### Fixed

- **Windows `statusLine.command` quoting & ownership**: Generated `cmd.exe /c`-compatible quoting on Windows instead of POSIX single quotes (preferring `node` on `PATH` and outer `""...""` wrapping when both executable and script require quotes), and normalized backslashes when detecting existing plugin-owned commands.
- **Windows Terminal & external TUI launcher**: Handled Windows Store App Execution Aliases (such as `WindowsApps\wt.exe`), added Windows Terminal `overlay` (`new-tab`) and `split` (`split-pane`) launch plans inside `WT_SESSION`, added a PowerShell `Start-Process` window fallback ahead of `cmd.exe`, and fixed Windows double-quoting in fallback commands.
- **Windows `cwd` formatting & hidden console probes**: Handled drive roots (`C:\`), trailing backslashes, and case-insensitive `~` home shortening in `cwd` rendering, and suppressed console window flashes (`windowsHide: true`) during synchronous launcher probes and Git status checks.

## [0.1.0] - 2026-11-27

### Added

- **Official `agy` parity**: 1:1 reproduction of the built-in Antigravity CLI status line layout, spacing, 8 official color palettes, narrow-terminal compaction, and Orchestrator planner/effort formatting (`Orchestrator · <Planner> · <effort>`).
- **19 configurable widgets**: All 6 built-in widgets (`vim`, `shortcuts`, `tasks`, `subagents`, `mode`, `model`) plus 13 extended widgets (`context`, `context_extra`, `quota`, `git`, `cwd`, `state`, `artifacts`, `queued`, `sandbox`, `cost`, `title`, `confirm`, `conversation_id`).
- **`context` & `quota` flexible views**:
  - `context.format`: `percent`, `bar`, `bar_percent`, and `tokens` with warn/critical thresholds and narrow-terminal fallback.
  - `quota.bucket`: 6 single and `5h|weekly` paired modes (`gemini-5h`, `gemini-weekly`, `3p-5h`, `3p-weekly`, `gemini-5h+weekly`, `3p-5h+weekly`) with `percent` / `bar` / `bar_percent` formats and per-bucket `showReset` (`none` | `5h` | `weekly` | `both`).
- **5 ready-to-use presets**: `official`, `minimal`, `balanced`, `hud`, and `developer`.
- **Interactive terminal configurator (`--ui`)**: Full-screen ANSI true-color live preview, scenario switcher (`normal`, `alert`, `narrow`, `gallery`), theme cycling (`T`), status line language cycling (`L`), UI language toggle (`G`), per-widget option editor, auto-save, session snapshot undo (`U`), and `--ui --open` overlay/window launcher.
- **Optional status line localization (`statusLocale`)**: Independent `en` | `zh` | `auto` status line text localization that preserves user-customized labels and prefixes.
- **Guided setup & diagnostics**: Bundled `/statusline-config` skill, `--install` / `--uninstall` safety guards, `--doctor` diagnostics, throttled live payload snapshot mirroring for accurate previews, and JSON Schema (`schemas/statusline.schema.json`).
- **Verification & CI**: Zero-dependency portable verification suite (`test/verify.js`) and GitHub Actions workflow.
