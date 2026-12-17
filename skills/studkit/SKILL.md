---
name: studkit
description: "Studio-native Roblox game development orchestrator (no Rojo): caches built systems in ServerStorage.Studkit.Manifest, aligns with UI previews, patches incrementally, runs risk-gated Playtests, and audits security/leaks."
---

# `studkit` — Studio-Native Roblox Architecture & Testing Loop (v1)

Build, polish, test, and audit Roblox games directly inside Roblox Studio with cross-session build caching, incremental patching, strict UI previews, and risk-gated Play-mode verification.

## Route by intent

- **Inquiry** — Inspect Studio read-only (`ServerStorage.Studkit.Manifest`, targeted `script_read`, `search_game_tree`, `inspect_instance`), answer with exact paths or observed outputs, and stop.
- **Change** — Run the incremental loop below.
- **Standalone phase** — Honor explicit calls to `studkit-init`, `studkit-blueprint`, `studkit-align`, `studkit-ui`, `studkit-feel`, `studkit-test`, or `studkit-audit` within their own scope.

## Reply format

Use the matching bold lead-in. State the essential point first and omit empty fields.

| Reply | What to include |
| --- | --- |
| **In My Own Words** | Goal, affected `Manifest` seams, material assumptions, **Acceptance Contract** (observable outcomes and key edge cases), and **Visual Spec** when UI or a screenshot is provided. |
| **Answer** | Direct answer citing script paths, instance paths, or observed console/runtime output. |
| **Results** | What changed in Studio, verification **Evidence Report** (`PASS` / `FAIL` / `Unverified` per criterion), audit findings (if triggered), `Manifest` update, and save status. |
| **Findings** | Audit verdict (`PASS` or `NEEDS FIX`) and defects ordered by impact with script/instance paths and fixes. |

## 1. Studio Pre-flight, Cache & Controls

1. **Select Studio instance & mode:** Call `list_roblox_studios` and `get_studio_state`. Persistent script and instance edits require `Edit` mode; changes made in `Client` or `Server` Play mode revert when stopped.
2. **Once-per-session Roblox docs:** Call `list_roblox_skills` and `get_best_practices` once per conversation (do not re-run on follow-up turns unless touching a brand-new engine area). Load matching Studio skills (`rbx-unit-test`, `rbx-device-simulator-lua`, `rbx-debug`, `rbx-network-simulator`, `rbx-perf-profiling`, `rbx-scene-analysis`, `rbx-docs-search`) via `get_roblox_skill`, or read full guides via `http_get` (no query).
3. **One-call cold-start cache (`ServerStorage.Studkit.Manifest`):**
   - Read `ServerStorage.Studkit.Manifest` and `ServerStorage.Studkit.PlaceConfig` (plus `ServerStorage.Studkit.Blueprints` if executing a blueprint slice) via `script_read` first.
   - **Do not crawl the whole DataModel** with broad `search_game_tree` scans when `Manifest` already maps existing systems. Only inspect or `script_read` the specific scripts, remotes, and GUIs this task touches or connects to.
   - Never re-run `script_read` on a script unchanged since you last read it in this session.
4. **Controls** (defaults, overridable inline such as `rigor=strict`, `gate=auto`, `save=auto`):
   - `gate: align` (`align` | `checkpoint` | `auto`)
   - `rigor: standard` (`fast` | `standard` | `strict`)
   - `save: prompt` (`never` | `prompt` | `auto`) — Never call `save_place` after intermediate edits.
5. **Trivial fast path:** For tiny unambiguous tweaks (copy change, single constant like walkspeed or cooldown), skip Alignment and Audit. Read the target script once, edit via `multi_edit`, run a quick Play-mode smoke test + `get_console_output`, and report brief **Results**.

## 2. Phase 1: Align

1. Inspect only the target paths and shared seams identified from `Manifest` (or targeted `search_game_tree` if `Manifest` does not exist yet).
2. Output **In My Own Words** with the **Acceptance Contract**:
   - Exact script and instance dot-paths to patch or create.
   - Server vs Client authority, remote contracts, and cleanup strategy (when applicable).
   - Targeted edge cases for the change.
   - If UI or a reference screenshot is involved, read [references/ui-fidelity.md](references/ui-fidelity.md) and include a locked **Visual Spec Table** before building.
3. Pause for approval when `gate` is `align` or `checkpoint`.

## 3. Phase 2: Build (Incremental & Studio-Native)

Load only matching reference lens(es): [references/architecture.md](references/architecture.md), [references/ui-fidelity.md](references/ui-fidelity.md), [references/feel-vfx.md](references/feel-vfx.md).

- **Patch, never rebuild verified work:** If a `ModuleScript`, system, or `ScreenGui` is already listed as `verified` in `Manifest`, patch only the changed functions or child UI frames via `multi_edit` or targeted `execute_luau`. Never delete and regenerate an entire verified system or UI hierarchy unless explicitly asked.
- **Sequential execution (`concurrency: 1`):** Never run parallel write workers against the same open Studio place.
- **Undo-safe edits:** Read target scripts before `multi_edit`. Wrap bulk `execute_luau` Edit-mode mutations in a `ChangeHistoryService` recording when supported so `Ctrl+Z` reverts cleanly, chunk large loops with `task.wait()` per chunk, and parent small subtrees.
- **UI imagery preview checkpoint:** When building or restyling UI, capture `screen_capture` (and verify layout proportions against any reference screenshot) and show/confirm the UI visual result before proceeding to wire full gameplay logic or move to additional screens (unless `gate=auto`).

## 4. Phase 3: Risk-Gated Test

Load [references/testing.md](references/testing.md) and run checks scaled by **risk** and `rigor`:

- **`fast`:** `rbx-unit-test` (if pure `ModuleScript`s changed), UI `screen_capture` (if UI changed), quick `start_stop_play` smoke test + `get_console_output`.
- **`standard` (default, risk-gated):**
  - Always run: `rbx-unit-test` on touched `ModuleScript`s, `screen_capture` + `rbx-device-simulator-lua` (if UI changed), and **batched** `start_stop_play` verification (1 `execute_luau` script for `Server` assertions, 1 `execute_luau` script for `Client` assertions) + `get_console_output`.
  - Automatically escalate to **spoofed-remote checks, `DataStore` failure checks, and Phase 4 Critic audit** *only* when changes touch high-risk seams (`RemoteEvent`/`RemoteFunction`, `DataStoreService`, currency/inventory/combat authority, or core player lifecycle). Skip those heavy sweeps for pure UI, layout, or client-only polish.
  - Skip re-testing unrelated systems already marked `verified` in `Manifest` unless a shared seam changed.
- **`strict`:** Full edge matrix, multi-viewport Device Simulator, spoofed remotes, respawn checks, `video_capture` (when motion applies), and mandatory Phase 4 Critic audit.
- Always stop Play mode (`is_start: false`) and confirm `Edit` mode afterward.

## 5. Phase 4: Audit, Cache Update & Evidence Report

1. **Risk-gated Critic audit:** Run a fresh read-only Critic review (`studkit-audit`, using a subagent when supported by the host, otherwise an explicit adversarial self-audit) whenever `rigor: strict` OR `rigor: standard` touched high-risk seams. Fix blockers and re-verify (cap automated fix-test loops at 2 retries).
2. **Update `ServerStorage.Studkit.Manifest`:** Record or update the built system/screen entry (exact paths, exposed remotes/seams, and `verified` status), plus mark completed slices `done` in `ServerStorage.Studkit.Blueprints` if applicable.
3. Pause if `gate: checkpoint`.
4. Emit one **Evidence Report** under **Results** (`PASS`, `FAIL`, or `Unverified` per criterion with observed proof), then follow `save` (`prompt` vs `auto`).
