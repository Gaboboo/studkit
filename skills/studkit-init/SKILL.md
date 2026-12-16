---
name: studkit-init
description: "Onboard a new or existing Roblox Studio place with clean service structure, shared conventions, and persistent ServerStorage.Studkit.PlaceConfig rules (no Rojo required)."
---

# `studkit-init` — Place Onboarding & Conventions

Set up clean Studio architecture and persistent place conventions once per game so every `studkit` session respects the same layout, theme tokens, and safety rules.

## 1. Inspect the Open Place (Read-Only)

1. Call `list_roblox_studios` (confirm target place if multiple are open) and `get_studio_state` (must be `Edit` mode before applying changes).
2. Call `list_roblox_skills` and `get_best_practices`.
3. Explore `ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, `StarterPlayer.StarterPlayerScripts`, `StarterGui`, and `ReplicatedFirst` using `search_game_tree` and `script_read`.
4. Detect existing patterns rather than overriding them:
   - Existing service folders, Knit/custom module loaders, or remote wrappers.
   - Existing `ServerStorage.Studkit.PlaceConfig` (upgrade cleanly without clobbering user choices).
   - Existing UI theme/constants modules or `ScreenGui` conventions.

## 2. Propose Setup Plan (Mandatory Approval Gate)

Present **In My Own Words** with the proposed setup table and wait for explicit approval before editing Studio:

- **Service folder layout:** Clean folders only where missing (for example `ReplicatedStorage.Shared`, `ReplicatedStorage.Remotes`, `ServerScriptService.Systems`, `StarterPlayer.StarterPlayerScripts.Controllers`). Preserve all existing scripts and folders.
- **Persistent place manifest (`ServerStorage.Studkit.PlaceConfig`):** A non-executing `ModuleScript` in `ServerStorage` (never replicated to players) storing:
  - Controls defaults (`gate`, `rigor`, `save`)
  - Place architecture paths and module/remote conventions
  - Cleanup library/pattern choice (existing `Trove`/`Janitor` or lightweight `CleanupScope`)
  - Shared UI theme token path (once created by `studkit-ui`)
- **Optional starter seams:** Only if requested or missing, propose a lightweight shared `CleanupScope` `ModuleScript` and `UITheme` placeholder in `ReplicatedStorage`.

## 3. Apply Approved Setup & Verify

1. Create approved folders and `ModuleScript`s using `multi_edit` / `execute_luau` (`Edit` mode, wrapped in `ChangeHistoryService` recording when supported).
2. Read back `ServerStorage.Studkit.PlaceConfig` with `script_read` and verify DataModel structure with `search_game_tree`.
3. Report **Results** with exact created paths, preserved existing systems, and whether the user wants to `save_place`.
