# Studkit Lens: Studio-Native Testing & Verification (v1.2)

Load this lens once per session during `studkit` Phase 3 (`Test`) or standalone `studkit-test`. Syntax checks or saving without error are never proof of working gameplay or UI.

## Verification Ladder (Risk-Gated, Single-Pass & Batched)

Run checks from cheapest/deterministic to full Playtests, skipping steps unrelated to the change and never repeating identical checks in the same turn:

### 0. Edit-Mode-Only & Asset-Swap Fast Check
- If the user explicitly requests `"Edit mode only"` or the change only swaps assets/copy on an existing layout, run **1** focused Edit-mode verification pass (`execute_luau` check + `screen_capture`), skip `start_stop_play` and multi-viewport sweeps, and mark runtime Playtest behavior `Unverified (Edit-mode only requested)`.

### 1. Pure Logic Unit Tests (`rbx-unit-test`)
- Load `rbx-unit-test` via `get_roblox_skill` once per session.
- Run unit tests only on new or modified `ModuleScript`s (cover `0`, negative values, `math.huge`, `NaN`, empty tables, and max bounds).

### 2. Edit-Mode UI Visual & Device Checks (UI Changes Only)
- Inspect affected `StarterGui` bounds (`AbsoluteSize` / `AbsolutePosition`) in one `execute_luau` (`Edit`) call.
- Run `screen_capture` and compare against the Visual Spec / reference screenshot **before** wiring full logic or moving to subsequent screens.
- Run `rbx-device-simulator-lua` across desktop and mobile viewports only when layout geometry or sizing changed.

### 3. Batched Live Playtest (`start_stop_play`)
- Boot Play mode (`start_stop_play(is_start=true)`) and confirm `Client` + `Server` availability via `get_studio_state`.
- **Drive real controls:** Exercise UI via `user_mouse_input` (using `instance_path` such as `"LocalPlayer.PlayerGui..."`) and gameplay via `user_keyboard_input` and `character_navigation`.
- **Batch `execute_luau` assertions to save turns and tokens:**
  - **1 `Server` assertion batch:** Assert all authoritative state outcomes (currency, inventory, attributes, cooldowns, spawned instances) in a single `execute_luau(datamodel_type="Server")` script. When the change touches remotes or economy, include invalid/spoofed payload assertions in that same batch.
  - **1 `Client` assertion batch:** Assert `PlayerGui` visibility/text updates, replicated attributes, active listeners, and respawn resilience (`player:LoadCharacter()` without duplicate callbacks when relevant) in a single `execute_luau(datamodel_type="Client")` script.
- **Console gate (`get_console_output`):** Inspect Output logs. Any unhandled runtime error, `Infinite yield possible on WaitForChild`, or unexpected warning from modified systems is a `FAIL`.
- **Motion capture (`video_capture`):** Record `video_capture` (`datamodel_type: "Client"`) only when verifying animation timing, tween smoothness, VFX burst sync, or camera motion.
- **Return to `Edit`:** Always call `start_stop_play(is_start=false)` and confirm `Edit` mode.

### 4. Incremental Skip Rule
- Do **not** re-test unrelated systems already marked `verified` in `ServerStorage.Studkit.Manifest.<System>` (or legacy single `Manifest`) unless your edit modified a shared seam (player data schema, shared UI theme tokens, or core remotes).

### 5. Specialized Studio Diagnostics (Only When Triggered)
- **Lag / replication / desync:** `rbx-network-simulator`
- **Frame drops / spikes:** `rbx-perf-profiling`
- **Memory or instance leaks:** `rbx-scene-analysis`
- **Stuck threads / runtime breakpoints:** `rbx-debug`

## Evidence Report Honesty Rules

- Mark every Acceptance Contract item and Visual Spec requirement `PASS`, `FAIL`, or `Unverified`.
- Cite concrete proof observed in this session: unit test output, batched `execute_luau` results, `get_console_output` summary, `screen_capture` comparison notes, `rbx-device-simulator-lua` results, or `video_capture` path.
- Never extrapolate unit tests into live UI/Play-mode pass claims, and mark unrun checks **Unverified** with the reason.
