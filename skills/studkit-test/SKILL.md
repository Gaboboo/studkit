---
name: studkit-test
description: "Standalone Roblox Studio verification and Playtest runner: uses Manifest.<System> targets, runs rbx-unit-test, UI layout/device checks, batched Server/Client Play-mode assertions, and console gates to produce an Evidence Report."
---

# `studkit-test` — Studio Playtest & Verification Runner (v1.2)

Prove Roblox scripts, gameplay systems, and UI (built by you or teammates) work inside Studio using single-pass batched assertions without modifying game architecture unless asked to fix discovered failures.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/testing.md](../studkit/references/testing.md) once per session (never reload if already read in this chat).
2. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills`, `get_best_practices`, and load `rbx-unit-test` / `rbx-device-simulator-lua` at most once per session (skip tools unrelated to the test scope).
3. List `ServerStorage.Studkit.Manifest` via `search_game_tree` (or read legacy single `Manifest`) once per session and read only target `Manifest.<System>` modules to scope tests without re-testing unrelated verified systems.

## Execution Ladder

Run only relevant tiers in order from fastest deterministic checks to full Playtests (skip `start_stop_play` if the user specifies `"Edit mode only"`, and never repeat identical checks in the same pass):

1. **Unit tests (`rbx-unit-test`):** Run unit tests for touched `ModuleScript`s covering boundary inputs (`0`, negative, `NaN`, `math.huge`, empty tables, max bounds).
2. **Edit-mode UI & structure checks (when UI is in scope):** Verify hierarchy/properties, UI `AbsoluteSize`/`AbsolutePosition` in one `execute_luau` call, `screen_capture` visual comparison against any reference image, and `rbx-device-simulator-lua` across desktop and mobile viewports.
3. **Batched Live Playtest (`start_stop_play`):**
   - Start Play mode (`is_start: true`) and confirm `Client` + `Server` availability via `get_studio_state`.
   - Drive real inputs (`user_mouse_input`, `user_keyboard_input`, `character_navigation`).
   - Run **1 batched `Server` `execute_luau` script** (asserting authoritative state + invalid/spoofed client payloads when remotes/economy are in scope) and **1 batched `Client` `execute_luau` script** (asserting `PlayerGui`, replicated state, and `player:LoadCharacter()` respawn safety when lifecycle-sensitive).
   - Inspect `get_console_output` (zero runtime errors or `Infinite yield possible` warnings).
   - Capture `video_capture` (`datamodel_type: "Client"`) only when animation/tween motion must be inspected.
   - Stop Play mode (`is_start: false`) and confirm `Edit` mode.

## Output

Emit an honest **Evidence Report** under **Results**:
- Table or bullets marking every criterion `PASS`, `FAIL`, or `Unverified` with exact observed proof (test output, batched `execute_luau` results, `get_console_output` summary, `screen_capture` / `video_capture` notes).
- Never report untested items or multi-player conditions as `PASS`.
