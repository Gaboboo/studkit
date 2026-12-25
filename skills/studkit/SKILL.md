---
name: studkit
description: "Studio-native Roblox game development orchestrator (no Rojo): caches built systems per feature in ServerStorage.Studkit.Manifest for Team Create collaboration, aligns with UI previews, patches incrementally, and runs risk-gated Playtests."
---

# `studkit` — Studio-Native Roblox Architecture & Testing Loop (v1.3)

Build, polish, test, and audit Roblox games directly inside Roblox Studio, solo or in Team Create with multiple developers, using per-system manifests, incremental patching, strict UI previews, and risk-gated verification.

## Route by intent

- **Inquiry** — Inspect Studio read-only (`ServerStorage.Studkit.Manifest`, targeted `script_read`, `search_game_tree`, `inspect_instance`), answer with exact paths or observed outputs, and stop.
- **Change** — Run the incremental loop below.
- **Standalone phase** — Honor explicit calls to `studkit-init`, `studkit-blueprint`, `studkit-align`, `studkit-ui`, `studkit-feel`, `studkit-test`, or `studkit-audit` within their own scope.

## Reply format

Use the matching bold lead-in. State the essential point first and omit empty fields.

| Reply | What to include |
| --- | --- |
| **In My Own Words** | Goal, affected `Manifest` systems/seams, teammate conflict warnings (if any), material assumptions, **Acceptance Contract**, and **Visual Spec** when UI or a screenshot is provided. |
| **Answer** | Direct answer citing script paths, instance paths, or observed console/runtime output. |
| **Results** | What changed in Studio, verification **Evidence Report** (`PASS` / `FAIL` / `Unverified` per criterion), audit findings (if triggered), `Manifest.<System>` update, and save status. |
| **Findings** | Audit verdict (`PASS` or `NEEDS FIX`) and defects ordered by impact with script/instance paths and fixes. |

## 1. Studio Pre-flight, Team Cache & Controls

1. **Select Studio instance & mode:** Call `list_roblox_studios` and `get_studio_state`. Persistent script and instance edits require `Edit` mode; changes made in `Client` or `Server` Play mode revert when stopped.
2. **Once-per-session docs & zero reloads:** Call `list_roblox_skills` and `get_best_practices` at most once per conversation. Never reload `references/*.md`, `PlaceConfig`, `Manifest.<System>`, or `get_roblox_skill` docs that are already in your current session context.
3. **Read Team-Aware Cache (`ServerStorage.Studkit.Manifest`):**
   - On a fresh session, call `script_read` on `ServerStorage.Studkit.PlaceConfig` and `search_game_tree(path="ServerStorage.Studkit.Manifest", datamodel_type="Edit")` to list per-system manifests (falling back cleanly if `Manifest` is a legacy single `ModuleScript`).
   - Read only the relevant `ServerStorage.Studkit.Manifest.<System>` modules (in parallel) plus `ServerStorage.Studkit.Blueprints` when executing a blueprint slice.
   - **Never crawl the whole DataModel** when `Manifest` already maps existing systems. Inspect or `script_read` only the specific scripts, remotes, and GUIs this task touches or integrates with.
   - Never re-run `script_read` on a script unchanged since you last read it in this session, **unless** a teammate in Team Create may have edited it manually.
4. **Controls** (defaults, overridable inline such as `rigor=strict`, `gate=auto`, `save=auto`):
   - `gate: align` (`align` | `checkpoint` | `auto`)
   - `rigor: standard` (`fast` | `standard` | `strict`)
   - `save: prompt` (`never` | `prompt` | `auto`) — Never call `save_place` after intermediate edits.
5. **Fast paths (avoid heavy loops on small edits):**
   - **Trivial fast path:** For tiny unambiguous tweaks (copy change, single constant like walkspeed or cooldown), skip Alignment and Audit. Read the live target script, edit via `multi_edit`, run one quick smoke check + `get_console_output`, and report brief **Results**.
   - **Targeted Patch fast path:** When swapping assets/icons, colors, or small behavior on an already-verified `Manifest.<System>` target (or when the user specifies `"Edit mode only"` / `"keep layout"`), read only the affected script/UI, reuse guidance already in context, apply the minimal patch, run **one** focused verification pass (1 `screen_capture` or 1 Edit-mode check; skip Play mode if `"Edit mode only"` and skip multi-viewport sweeps if layout did not change), update `Manifest.<System>`, and report **Results**.
   - **Asset upload folder reuse:** Before generating multiple images/assets for Roblox upload, save them inside an already-approved MCP Open Cloud upload directory (or ask before creating a new folder) to avoid permission-blocked retries.

## 2. Phase 1: Align (With Team Collision Check)

1. Inspect target paths and shared seams listed in teammates' `Manifest.<System>` modules.
2. **Team Create collision guard:** If any touched or dependency `Manifest.<System>` entry shows `status = "in_progress"` owned by another developer, warn the user explicitly before touching those shared scripts or UIs.
3. Output **In My Own Words** with the **Acceptance Contract**:
   - Exact script and instance dot-paths to patch or create.
   - Server vs Client authority, remote contracts, and cleanup strategy (when applicable).
   - Targeted edge cases for the change.
   - If UI is involved, read [references/ui-fidelity.md](references/ui-fidelity.md) once per session and include a locked **Visual Spec Table** (derived from the user's screenshot, or from 1 `screen_capture` + live property read of a representative existing button/modal in `StarterGui` when no screenshot was attached).
   - If designing brand-new custom VFX, read [references/feel-vfx.md](references/feel-vfx.md) once per session and plan **1** visual concept image first before building real 3D Roblox parts/FX elements that resemble it.
4. Pause for approval when `gate` is `align` or `checkpoint`.

## 3. Phase 2: Build (Incremental & Studio-Native)

Load only matching reference lens(es): [references/architecture.md](references/architecture.md), [references/ui-fidelity.md](references/ui-fidelity.md), [references/feel-vfx.md](references/feel-vfx.md).

- **Patch, never rebuild verified work:** If a `ModuleScript`, system, or `ScreenGui` is marked `verified` in `Manifest.<System>`, patch only the changed functions or child UI frames via `multi_edit` or targeted `execute_luau`. Never wipe and regenerate an entire verified system or UI tree unless explicitly asked.
- **Read live before editing:** Always run `script_read` on existing scripts right before `multi_edit` so manual edits by teammates in Studio are never overwritten. In Team Create, remind developers to commit Script Drafts so collaborators and AI see changes.
- **Sequential execution (`concurrency: 1`):** Never run parallel write workers against the same open Studio place.
- **Undo-safe edits:** Wrap bulk `execute_luau` Edit-mode mutations in a `ChangeHistoryService` recording when supported so `Ctrl+Z` reverts cleanly, chunk large loops with `task.wait()` per chunk, and parent small subtrees.
- **UI imagery preview checkpoint:** When building or restyling UI, capture `screen_capture` and present/confirm the UI visual result against any reference screenshot before proceeding to wire full gameplay logic or move to additional screens (unless `gate=auto`).

## 4. Phase 3: Risk-Gated Test

Load [references/testing.md](references/testing.md) and run checks scaled by **risk** and `rigor`:

- **`fast`:** `rbx-unit-test` (if pure `ModuleScript`s changed), UI `screen_capture` (if UI changed), quick `start_stop_play` smoke test + `get_console_output`.
- **`standard` (default, risk-gated):**
  - Always run: `rbx-unit-test` on touched `ModuleScript`s, `screen_capture` + `rbx-device-simulator-lua` (if UI changed), and **batched** `start_stop_play` verification (1 `execute_luau` script for `Server` assertions, 1 `execute_luau` script for `Client` assertions) + `get_console_output`.
  - Automatically escalate to **spoofed-remote checks, `DataStore` failure checks, and Phase 4 Critic audit** *only* when changes touch high-risk seams (`RemoteEvent`/`RemoteFunction`, `DataStoreService`, currency/inventory/combat authority, or core player lifecycle). Skip those heavy sweeps for pure UI, layout, or client-only polish.
  - Skip re-testing unrelated systems already marked `verified` in `Manifest.<System>` unless a shared seam changed.
- **`strict`:** Full edge matrix, multi-viewport Device Simulator, spoofed remotes, respawn checks, `video_capture` (when motion applies), and mandatory Phase 4 Critic audit.
- Always stop Play mode (`is_start: false`) and confirm `Edit` mode afterward.

## 5. Phase 4: Audit, Manifest Update & Evidence Report

1. **Risk-gated Critic audit:** Run a fresh read-only Critic review (`studkit-audit`, using a subagent when supported by the host, otherwise an explicit adversarial self-audit) whenever `rigor: strict` OR `rigor: standard` touched high-risk seams. Fix blockers and re-verify (cap automated fix-test loops at 2 retries).
2. **Update `ServerStorage.Studkit.Manifest.<System>`:** Create or update only this system's own `ModuleScript` inside the `ServerStorage.Studkit.Manifest` folder (`system`, `owner`, `status = "verified"`, `updatedAt`, `summary`, `paths`, `seams`) so teammates' manifests are never overwritten. Prepend `{ author, date, note, touched }` to `changes` and cap `changes` to the latest **5** entries (read the author handle from `PlaceConfig` or ask once per session if unknown). Update slice status in `ServerStorage.Studkit.Blueprints` if applicable.
3. Pause if `gate: checkpoint`.
4. Emit one **Evidence Report** under **Results** (`PASS`, `FAIL`, or `Unverified` per criterion with observed proof), then follow `save` (`prompt` vs `auto`).
