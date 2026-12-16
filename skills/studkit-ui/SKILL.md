---
name: studkit-ui
description: "Strict screenshot-to-Roblox-UI and UX builder: extracts an exact Visual Spec from reference screenshots, syncs shared UI theme tokens, builds responsive StarterGui trees in Studio, and verifies parity with screen_capture and Device Simulator."
---

# `studkit-ui` — Strict Screenshot-to-UI & UX Replication

Build Roblox UI directly inside `StarterGui` that strictly matches a provided reference screenshot (or shared game theme) and works cleanly across desktop, tablet, and mobile.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/ui-fidelity.md](../studkit/references/ui-fidelity.md) in full before planning or creating any `GuiObject`.
2. Call `list_roblox_studios`, `get_studio_state` (must be `Edit` mode to build), `list_roblox_skills`, `get_best_practices`, and load `rbx-device-simulator-lua` via `get_roblox_skill`.
3. Inspect `StarterGui`, `ReplicatedStorage` (check for existing UI theme tokens), and `ServerStorage.Studkit.PlaceConfig` via `search_game_tree` and `script_read`.

## Workflow

### 1. Visual Spec Extraction (Before Building)
- When the user supplies a screenshot, produce the **Visual Spec Table** defined in [ui-fidelity.md](../studkit/references/ui-fidelity.md): anchor zones, sizing ratios, exact hex colors, `UIGradient` stops/angles, `UICorner` radii, `UIStroke` thickness/colors, closest Roblox fonts/weights, padding, custom icon slots, and interactive/edge states (`hover`, `pressed`, `selected`, `disabled`, `empty`, `loading`, `error`, `overflow`).
- Identify any artwork requiring `rbxassetid://` uploads up front instead of fabricating ugly placeholder geometry.
- Pause for user confirmation if `gate` is `align` or `checkpoint` (skip pause only when explicitly told `gate=auto` or already approved in this turn).

### 2. Theme Tokens & Responsive Build (`Edit` Mode)
- Create or update a shared UI Theme `ModuleScript` in `ReplicatedStorage` when establishing a game's visual language so future screens stay consistent.
- Build the `ScreenGui` hierarchy using `execute_luau` (`datamodel_type: "Edit"`), wrapped in `ChangeHistoryService` recording when supported so `Ctrl+Z` reverts cleanly.
- Enforce `ZIndexBehavior = Enum.ZIndexBehavior.Sibling`, intentional `ScreenInsets` / `IgnoreGuiInset`, `Scale` + `UIAspectRatioConstraint` + `UISizeConstraint`, `UIListLayout` / `UIGridLayout` + `UIPadding`, and `UITextSizeConstraint`.
- Wire client UI state and interruptible `TweenService` hover/press feedback in `StarterPlayerScripts` (or clean `ResetOnSpawn = false` modules) using `multi_edit`, supporting mouse/keyboard, touch, and gamepad (`UserInputService.PreferredInput`).

### 3. Visual Parity & Device Verification Loop
1. Capture the UI in Studio with `screen_capture` (with `StarterGui.ShowDevelopmentGui = true` in Edit mode when previewing static screens).
2. Compare the captured Studio image directly against the reference screenshot across every Visual Spec row. Fix any drift in spacing, proportions, colors, gradients, strokes, or typography and re-capture until faithful.
3. Run `rbx-device-simulator-lua` checks across desktop and phone viewports to verify zero clipping, zero TopBar overlap, and readable touch targets.
4. Run a Playtest (`start_stop_play`) clicking real buttons via `user_mouse_input` (`instance_path: "LocalPlayer.PlayerGui..."`), testing `empty`, `populated`, `overflow`, and respawn states, and checking `get_console_output` for zero errors. Always return Studio to `Edit` mode.

## Output

Report **Results** with created/modified `StarterGui` and script paths, the side-by-side visual parity checklist (`PASS` / `FAIL` / `Unverified`), device viewport results, any missing custom `rbxassetid://` art slots, and ask before calling `save_place`.
