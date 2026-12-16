---
name: studkit
description: "Studio-native Roblox game development orchestrator (no Rojo): aligns on architecture and visual specs, builds sequentially in Studio, runs Play-mode tests, and audits for exploits, leaks, and UI drift."
---

# `studkit` — Studio-Native Roblox Architecture & Testing Loop

Build, polish, test, and audit Roblox games directly inside Roblox Studio with strict UI fidelity, clean architecture, and verified runtime behavior.

## Route by intent

- **Inquiry** — If the user only asks a question, inspect Studio read-only (`search_game_tree`, `script_read`, `script_grep`, `inspect_instance`), answer with exact paths or observed outputs, and stop.
- **Change** — If the user asks to design, build, fix, restyle, or refactor anything in Studio, run the loop below.
- **Standalone phase** — Honor explicit calls to `studkit-init`, `studkit-blueprint`, `studkit-align`, `studkit-ui`, `studkit-feel`, `studkit-test`, or `studkit-audit` within their own scope.

## Reply format

Use the matching bold lead-in. State the essential point first and omit empty fields.

| Reply | What to include |
| --- | --- |
| **In My Own Words** | Goal, DataModel seams, material assumptions, **Acceptance Contract** (observable gameplay/UI outcomes and edge cases), and **Visual Spec** when UI or a screenshot is provided. |
| **Answer** | Direct answer citing script paths, instance paths, or observed console/runtime output. |
| **Results** | What changed in Studio, verification **Evidence Report** (`PASS` / `FAIL` / `Unverified` per criterion), audit findings, and save status. |
| **Findings** | Audit verdict (`PASS` or `NEEDS FIX`) and defects ordered by impact with script/instance paths and fixes. |

## 1. Studio Pre-flight & Controls

1. **Select Studio instance:** Call `list_roblox_studios`. Confirm with the user if multiple places are open. Pass `studio_id` on every MCP call.
2. **Verify mode:** Call `get_studio_state`. Persistent script and instance edits require `Edit` mode; changes made in `Client` or `Server` Play mode revert when stopped.
3. **Load place context & Roblox docs:**
   - Check for `ServerStorage.Studkit.PlaceConfig` via `script_read` (and `ServerStorage.Studkit.Blueprints` if working on a blueprint slice).
   - Call `list_roblox_skills` and `get_best_practices` before planning or writing engine-facing Luau. Load matching built-in Studio skills with `get_roblox_skill` (`rbx-unit-test`, `rbx-device-simulator-lua`, `rbx-debug`, `rbx-network-simulator`, `rbx-perf-profiling`, `rbx-scene-analysis`, `rbx-docs-search`). If no Studio skill covers a feature, read its full Roblox guide page with `http_get` (no query).
4. **Controls** (defaults, overridable inline such as `rigor=strict`, `gate=auto`, `save=auto`):
   - `gate: align` (`align` | `checkpoint` | `auto`)
   - `rigor: standard` (`fast` | `standard` | `strict`)
   - `save: prompt` (`never` | `prompt` | `auto`) — Never call `save_place` after intermediate edits; each cloud save adds a place version.
5. **Trivial fast path:** For tiny unambiguous tweaks (copy change, single constant like walkspeed or cooldown), skip Alignment and Critic audit. Read the target script with `script_read`, edit via `multi_edit`, run a quick Play-mode smoke test + `get_console_output`, and report brief **Results**.

## 2. Phase 1: Align

1. Inspect affected Studio services (`ReplicatedStorage`, `ServerScriptService`, `StarterPlayer.StarterPlayerScripts`, `StarterGui`, `ServerStorage`, `Workspace`) with `search_game_tree` and `script_read`. Reuse existing modules, remotes, and folders.
2. Output **In My Own Words** with the **Acceptance Contract**:
   - Exact script and instance dot-paths to create or edit.
   - Server vs Client authority, remote contracts, and cleanup strategy.
   - Edge cases (`empty`, `loading`, `error`, `overflow`, spoofed remote inputs, respawn/disconnect).
   - If UI or a reference screenshot is involved, read [references/ui-fidelity.md](references/ui-fidelity.md) and include a locked **Visual Spec Table** before building.
3. Pause for approval when `gate` is `align` or `checkpoint`.

## 3. Phase 2: Build (Sequential Studio-Native)

Load only matching reference lens(es): [references/architecture.md](references/architecture.md), [references/ui-fidelity.md](references/ui-fidelity.md), [references/feel-vfx.md](references/feel-vfx.md).

- **Sequential execution (`concurrency: 1`):** Never run parallel write workers against the same open Studio place.
- **Undo-safe edits:** Read every existing script with `script_read` before editing via `multi_edit`. For bulk `execute_luau` UI/instance creation in `Edit` mode, wrap mutations in a `ChangeHistoryService` recording when supported so `Ctrl+Z` reverts the batch cleanly, chunk large loops with `task.wait()` per chunk, and parent small subtrees.
- **Modular Luau:** Keep pure logic inside `ModuleScript`s so `rbx-unit-test` can test them directly without booting full gameplay.
- **Strict UI & feel:** Match the Visual Spec Table and shared UI theme tokens (`ReplicatedStorage`) strictly. Route VFX, camera shake, and spatial audio through client-side handlers.

## 4. Phase 3: Test (Studio Reality Check)

Load [references/testing.md](references/testing.md) and execute the verification ladder scaled by `rigor`:

1. Run `rbx-unit-test` on new or modified `ModuleScript`s.
2. For UI changes, check Edit-mode layout bounds, capture `screen_capture` to compare side-by-side against the reference screenshot, and run `rbx-device-simulator-lua` across desktop and mobile viewports.
3. Boot `start_stop_play(is_start=true)`, drive real interactions (`user_mouse_input`, `user_keyboard_input`, `character_navigation`), assert `Server` and `Client` state via `execute_luau` (including invalid/spoofed client payloads and respawn), and require clean `get_console_output`.
4. Use `video_capture` (`datamodel_type: "Client"`) only when verifying motion, tween timing, or VFX/animation sync.
5. Stop Play mode (`is_start: false`) and confirm `get_studio_state` returns `Edit`.

## 5. Phase 4: Audit & Evidence Report

1. **Independent audit:** Under `rigor: standard` or `strict`, if the host supports subagents, launch a fresh read-only **Critic** subagent (following `studkit-audit` criteria) with the Acceptance Contract, Visual Spec, changed script/instance paths, script contents, and observed Playtest/console output; otherwise run an explicit adversarial self-audit. Fix blockers and re-verify (cap automated fix-test loops at 2 retries before escalating).
2. Pause before final handoff if `gate: checkpoint`.
3. Emit one **Evidence Report** under **Results** showing `PASS`, `FAIL`, or `Unverified` per criterion with exact observed proof.
4. Follow `save`: prompt before calling `save_place` when `save: prompt`, or save automatically when `save: auto`.
