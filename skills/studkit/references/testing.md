# Studkit Lens: Studio-Native Testing & Verification

Load this lens during `studkit` Phase 3 (`Test`) or standalone `studkit-test`. Syntax checks or saving without error are never proof of working gameplay or UI.

## Verification Ladder (Fastest Deterministic Proof First)

Run checks in order so issues surface cheaply before booting full Playtests:

### 1. Pure Logic Unit Tests (`rbx-unit-test`)
- Load `rbx-unit-test` via `get_roblox_skill`.
- Test all new or modified `ModuleScript`s (economy math, inventory rules, damage formulas, cooldowns, validation helpers, serialization).
- Cover edge inputs: `0`, negative values, `math.huge`, `NaN`, empty tables, duplicate IDs, and max bounds.

### 2. Edit-Mode Hierarchy & Visual UI Parity
- Confirm DataModel structure and properties with `search_game_tree` and `inspect_instance`.
- For UI changes: check `AbsoluteSize` / `AbsolutePosition` via `execute_luau` (`Edit`), inspect `screen_capture` side-by-side against any reference screenshot, and run `rbx-device-simulator-lua` across desktop and mobile viewports.

### 3. Live Playtest Assertions (`start_stop_play`)
- Boot Play mode (`start_stop_play(is_start=true)`) and confirm `Client` and `Server` availability via `get_studio_state`.
- **Drive real controls:** Exercise UI via `user_mouse_input` (using `instance_path` such as `"LocalPlayer.PlayerGui..."`) and gameplay via `user_keyboard_input` and `character_navigation`.
- **Assert both sides via `execute_luau`:**
  - `Server`: Assert authoritative state changes (currency, inventory, attributes, cooldowns, spawned world objects) **and** fire invalid/spoofed remote payloads from `Client` to confirm server rejection without errors or corrupt state.
  - `Client`: Assert `PlayerGui` visibility/text updates, replicated attributes, active listeners, and respawn resilience (`player:LoadCharacter()` without duplicate callbacks or stuck UI).
- **Console gate (`get_console_output`):** Inspect full Output logs. Any unhandled script error, `Infinite yield possible on WaitForChild`, or unexpected warning from touched systems is a `FAIL`.
- **Motion capture (`video_capture`):** Record `video_capture` (`datamodel_type: "Client"`) only when verifying animation timing, tween smoothness, VFX burst sync, or camera behavior.
- **Return to `Edit`:** Always call `start_stop_play(is_start=false)` and verify `get_studio_state` is back in `Edit` mode.

### 4. Specialized Studio Diagnostics (When Applicable)
Load via `get_roblox_skill` when relevant to the change:
- **Lag / replication / desync:** `rbx-network-simulator`
- **Frame drops / CPU or GPU spikes:** `rbx-perf-profiling`
- **Memory or instance leaks:** `rbx-scene-analysis`
- **Stuck threads / runtime state inspection:** `rbx-debug`

## Evidence Report Honesty Rules

- Mark every Acceptance Contract item and Visual Spec requirement `PASS`, `FAIL`, or `Unverified`.
- Cite concrete proof observed in this session: unit test results, `execute_luau` assertion returns, `get_console_output` summary, `screen_capture` comparison notes, `rbx-device-simulator-lua` results, or `video_capture` path.
- Never extrapolate unit tests into live UI/Play-mode pass claims, and mark unrun checks (such as multi-player Team Test sync or subjective feel tuning) **Unverified** with the reason.
