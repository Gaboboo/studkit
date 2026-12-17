# Studkit Lens: Roblox Studio Architecture, Security & Team Create Safety (v1.1)

Load this lens when creating or modifying gameplay systems, server/client modules, remotes, or persistence in Studio.

## DataModel Boundaries

Follow the place's `ServerStorage.Studkit.PlaceConfig` conventions first. When starting clean, keep responsibilities separated:

- `ReplicatedStorage`: Shared `ModuleScript`s (constants, types, pure math/state helpers, UI theme tokens), `RemoteEvent`s, `RemoteFunction`s, and `UnreliableRemoteEvent`s. Never store server-only secrets or authoritative reward tables here if clients should not read them.
- `ServerScriptService`: Server entrypoints (`Script`) and server-only `ModuleScript`s (economy, combat validation, `DataStoreService`, session management, enemy AI).
- `ServerStorage`: Server-only assets/templates and `ServerStorage.Studkit` (`PlaceConfig`, `Manifest` folder of per-system modules, and `Blueprints`) so internal specs and server templates never replicate to players.
- `StarterPlayer.StarterPlayerScripts` / `StarterCharacterScripts`: Client controllers (`LocalScript` + client `ModuleScript`s), Input Action System bindings, camera/VFX/audio feedback, UI controllers.
- `StarterGui`: `ScreenGui` trees (set `ResetOnSpawn = false` for persistent HUDs/menus; handle respawn cleanup explicitly for character-bound GUIs).
- `ReplicatedFirst`: Minimal preloading/loading screen only.

## Team Create & Multi-Developer Manifest Rules

When multiple developers (and their AIs) collaborate inside the same Studio place without Rojo:

- **One module per system under `ServerStorage.Studkit.Manifest`:** Store each feature or screen in its own `ModuleScript` (`ServerStorage.Studkit.Manifest.Inventory`, `ServerStorage.Studkit.Manifest.ShopUI`) instead of one monolithic `Manifest` file. That prevents teammates finishing different features from overwriting each other's manifest entries.
  - Standard fields per module: `system`, `owner`, `status` (`"in_progress" | "verified" | "needs-retest"`), `updatedAt`, `summary`, `paths`, `seams`, and `changes` (newest-first list capped at the latest **5** entries so files stay compact).
  - Canonical `Manifest.<System>` shape:
    ```lua
    return {
    	system = "Inventory",
    	owner = "DevName",
    	status = "verified",
    	updatedAt = "2026-12-17T14:10:00+08:00",
    	summary = "Server-authoritative item equip and stacking.",
    	paths = { "ServerScriptService.Systems.InventoryService", "ReplicatedStorage.Remotes.EquipItem" },
    	seams = { remotes = { "ReplicatedStorage.Remotes.EquipItem" } },
    	changes = {
    		{
    			author = "DevName",
    			date = "2026-12-17T14:10:00+08:00",
    			note = "Added stack limit validation and spoofed-remote test",
    			touched = { "ServerScriptService.Systems.InventoryService" },
    		},
    	},
    }
    ```
  - Author identification: Read the developer's handle from `PlaceConfig`, Studio context, or ask once per session; never invent a teammate's name.
  - Backward compatibility: If a place only has a legacy single `ModuleScript` at `ServerStorage.Studkit.Manifest`, read it cleanly and only split when migrating via `studkit-init`.
- **Conflict guard:** If another developer's manifest shows `status = "in_progress"` on a system or shared seam you need to touch, warn the user and confirm before editing.
- **Trust live `script_read` over summaries:** Teammates may edit scripts manually without `studkit`. Always call `script_read` on the live script right before `multi_edit`.
- **Team Create Script Drafts:** Remind developers that uncommitted Script Drafts stay local to their Studio client until committed, so other developers and AIs only see committed code.

## Security & Server Authority

- **Never trust client payloads:** Validate every argument arriving on a `RemoteEvent` or `RemoteFunction` on the server:
  - Check exact types (`typeof(x) == ...`), reject `NaN` (`x == x`) and `math.huge`, and clamp/validate ranges (never allow negative purchase amounts or arbitrary prices).
  - Verify ownership, cooldowns, state prerequisites, and distance/line-of-sight server-side before mutating currency, inventory, or world state.
  - Rate-limit per `Player` on the server to block remote spam.
- **Prefer modern Roblox systems:** Follow `get_best_practices` (e.g., Server Authority for movement/physics anti-cheat, Input Action System over legacy `ContextActionService` / raw `InputBegan` gameplay hooks, `TextService` filtering for player-authored text, `PolicyService` for paid random items).

## State, Persistence & Memory Hygiene

- **Deterministic cleanup:** Track every `RBXScriptConnection`, `Tween`, task handle, and temporary instance in a cleanup scope (`Trove`/`Janitor` if present in the place, or an explicit cleanup list) and tear down on `PlayerRemoving`, `CharacterRemoving`, `AncestryChanged`, or `Destroying`.
- **DataStore safety:**
  - Key records by `tostring(player.UserId)` (never username) for automated Right-to-Erasure compatibility.
  - Wrap `GetAsync` / `UpdateAsync` in `pcall` with bounded retries, session locking (or the place's profile loader), `PlayerRemoving` saves, and `game:BindToClose` shutdown flush.
  - If a load fails, mark the session as load-failed and block saving so empty defaults never overwrite real player data.

## Studio Undo & Edit Safety (No-Git Protection)

Because there is no `git checkout` in a Studio-only project:

- Read existing scripts in full with `script_read` before calling `multi_edit`.
- Inspect target hierarchies with `search_game_tree` before spawning or replacing instances so existing work is never overwritten silently.
- Wrap bulk `execute_luau` Edit-mode hierarchy edits in Studio's `ChangeHistoryService` recording (`TryBeginRecording` / `FinishRecording`) when available so `Ctrl+Z` in Studio rolls back the entire batch in one step.
- Chunk large loops with `task.wait()` per chunk and parent small subtrees to avoid freezing Studio or dropping the MCP connection.
