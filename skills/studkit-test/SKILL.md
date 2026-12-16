---
name: studkit-test
description: "Standalone Roblox Studio verification and Playtest runner: runs rbx-unit-test, UI layout/device checks, Play-mode Server/Client assertions, spoofed remote checks, and console gates to produce an Evidence Report."
---

# `studkit-test` — Studio Playtest & Verification Runner

Prove Roblox scripts, gameplay systems, and UI actually work inside Studio without modifying game architecture unless asked to fix discovered failures.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/testing.md](../studkit/references/testing.md) in full.
2. Call `list_roblox_studios`, `get_studio_state`, `list_roblox_skills`, and `get_best_practices`. Load `rbx-unit-test`, `rbx-device-simulator-lua`, and diagnostic Studio skills (`rbx-network-simulator`, `rbx-perf-profiling`, `rbx-scene-analysis`, `rbx-debug`) as needed.
3. Inspect the scripts, remotes, and UI under test (`search_game_tree`, `script_read`, `inspect_instance`) and list explicit criteria to verify.

## Execution Ladder

Run in order from fastest deterministic checks to full Playtests:

1. **Unit tests (`rbx-unit-test`):** Run unit tests for touched `ModuleScript`s covering boundary inputs (`0`, negative, `NaN`, `math.huge`, empty tables, max bounds).
2. **Edit-mode UI & structure checks:** Verify hierarchy/properties, UI `AbsoluteSize`/`AbsolutePosition` via `execute_luau`, `screen_capture` visual comparison against any reference image, and `rbx-device-simulator-lua` across desktop and mobile viewports.
3. **Live Playtest (`start_stop_play`):**
   - Start Play mode (`is_start: true`) and confirm `Client` + `Server` availability via `get_studio_state`.
   - Drive real inputs (`user_mouse_input`, `user_keyboard_input`, `character_navigation`).
   - Run `execute_luau` assertions on `Server` (verify state mutations + fire invalid/spoofed client payloads to confirm rejection) and `Client` (verify `PlayerGui`, replicated state, and `player:LoadCharacter()` respawn safety).
   - Inspect `get_console_output` (zero runtime errors or `Infinite yield possible` warnings).
   - Capture `video_capture` (`datamodel_type: "Client"`) only when animation/tween motion must be inspected.
   - Stop Play mode (`is_start: false`) and verify Studio returns to `Edit` mode.

## Output

Emit an honest **Evidence Report** under **Results**:
- Table or bullets marking every criterion `PASS`, `FAIL`, or `Unverified` with exact observed proof (test output, `execute_luau` values, `get_console_output` summary, `screen_capture` / `video_capture` notes).
- Never report untested items or multi-player conditions as `PASS`.
