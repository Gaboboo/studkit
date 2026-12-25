---
name: studkit-ui
description: "Strict screenshot-to-Roblox-UI and UX builder: checks Manifest for teammate screens/theme tokens, extracts an exact Visual Spec, patches existing UI incrementally, provides UI imagery preview first via screen_capture, and verifies responsive parity."
---

# `studkit-ui` — Strict Screenshot-to-UI & UX Replication (v1.3)

Build or patch Roblox UI directly inside `StarterGui` with strict visual fidelity to reference screenshots (or the place's existing live UI), Team Create awareness via `Manifest`, targeted low-overhead patching, and an explicit UI imagery preview checkpoint before wiring full logic.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/ui-fidelity.md](../studkit/references/ui-fidelity.md) once per session (never reload if already read in this chat, and skip reloading on targeted asset/copy patches).
2. Call `list_roblox_studios` and `get_studio_state` (`Edit` mode required to build). Call `list_roblox_skills`, `get_best_practices`, and load `rbx-device-simulator-lua` at most once per session (skip `rbx-device-simulator-lua` if layout geometry will not change).
3. Read `ServerStorage.Studkit.PlaceConfig` and list `ServerStorage.Studkit.Manifest` via `search_game_tree` (or read legacy single `ModuleScript`) once per session. Read relevant `Manifest.<Screen>` and theme entries so you reuse teammates' `ReplicatedStorage` UI theme tokens and check for `in_progress` conflicts.

## Targeted Asset/Copy Patch Mode (Low Overhead)

When swapping icons/images, colors, or copy on an existing screen while keeping layout intact (or when the user says `"Edit mode only"` / `"keep layout"`):

- **Asset folder reuse:** Save generated images inside an already-approved MCP Open Cloud upload directory (or confirm the folder path up front) so uploads are not blocked by folder permissions.
- **Minimal touch:** Read only the affected UI script/mapper, patch the image IDs/properties in `Edit` mode, and skip multi-viewport Device Simulator sweeps since layout sizing did not change.
- **Single focused verification pass:** Run **1** Edit-mode check (confirming image load/mapping) and **1** `screen_capture` preview instead of repeating passes. Skip `start_stop_play` when `"Edit mode only"` is requested. Update `Manifest.<Screen>` and stop.

## Workflow

### 1. Visual Spec Extraction (Before Building)
- **With an attached screenshot:** Produce the **Visual Spec Table** defined in [ui-fidelity.md](../studkit/references/ui-fidelity.md): anchor zones, sizing ratios, exact hex colors, `UIGradient` stops/angles, `UICorner` radii, `UIStroke` thickness/colors, closest Roblox fonts/weights, padding, custom icon slots, and interactive/edge states (`hover`, `pressed`, `selected`, `disabled`, `empty`, `loading`, `error`, `overflow`).
- **Without an attached screenshot (adding to an existing game):** Capture **1** `screen_capture` of a representative existing button/modal in `StarterGui` and inspect its live `UICorner`/`UIStroke`/`UIGradient`/`FontFace`/9-slice/shadow properties (skip if already captured in this session) so the locked Visual Spec matches the game's real aesthetic instead of guessing.
- Identify any artwork requiring `rbxassetid://` uploads up front instead of fabricating ugly placeholder geometry.
- Warn if another developer's `Manifest` entry shows active `in_progress` work on the target screen or shared theme tokens.
- Pause for user confirmation when `gate` is `align` or `checkpoint` (skip pause only when `gate=auto` or already approved in this turn).

### 2. Theme Tokens & Incremental Build (`Edit` Mode)
- **Patch existing screens, do not rebuild from scratch:** If the target `ScreenGui` already exists in `Manifest` / `StarterGui`, inspect live properties and update only affected frames/elements instead of wiping and regenerating the entire GUI tree (unless a full redesign was requested). Always call `script_read` on existing UI controllers before `multi_edit`.
- Create or update a shared UI Theme `ModuleScript` in `ReplicatedStorage` when establishing a game's visual language so teammates' screens stay consistent.
- Build or patch `ScreenGui` hierarchies via `execute_luau` (`datamodel_type: "Edit"`), wrapped in `ChangeHistoryService` recording when supported so `Ctrl+Z` reverts cleanly.
- Enforce `ZIndexBehavior = Enum.ZIndexBehavior.Sibling`, intentional `ScreenInsets` / `IgnoreGuiInset`, `Scale` + `UIAspectRatioConstraint` + `UISizeConstraint`, `UIListLayout` / `UIGridLayout` + `UIPadding`, and `UITextSizeConstraint`.

### 3. UI Imagery Preview Gate -> Device & Interaction Verification
1. **UI imagery preview first:** Enable UI preview (`StarterGui.ShowDevelopmentGui = true` when appropriate), capture `screen_capture`, and compare directly against the reference screenshot across every Visual Spec row. Fix any drift and present/confirm the UI imagery preview before proceeding to wire full gameplay logic or build additional screens (unless `gate=auto`).
2. **Wire interactions & verify responsiveness:** Connect client UI controllers and interruptible `TweenService` hover/press states in `StarterPlayerScripts` (`multi_edit`), supporting mouse/keyboard, touch, and gamepad (`UserInputService.PreferredInput`).
3. Run `rbx-device-simulator-lua` across desktop and phone viewports to verify zero clipping, zero TopBar overlap, and readable touch targets.
4. Run a batched `start_stop_play` check clicking real buttons via `user_mouse_input` (`instance_path: "LocalPlayer.PlayerGui..."`), verifying `empty`, `populated`, `overflow`, and `get_console_output` with zero errors. Return Studio to `Edit` mode.
5. Update only this screen's own `ServerStorage.Studkit.Manifest.<Screen>` module (`system`, `owner`, `status = "verified"`, `updatedAt`, `summary`, `paths`, `seams`), prepending `{ author, date, note, touched }` to `changes` (capped at the latest 5 entries).

## Output

Report **Results** with created/patched `StarterGui` and script paths, the side-by-side visual parity checklist (`PASS` / `FAIL` / `Unverified`), device viewport results, any missing custom `rbxassetid://` art slots, `Manifest.<Screen>` update, and ask before calling `save_place`.
