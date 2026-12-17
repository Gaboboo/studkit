---
name: studkit-init
description: "Onboard a new or existing Roblox Studio place with clean service structure, shared conventions, ServerStorage.Studkit.PlaceConfig rules, and a ServerStorage.Studkit.Manifest build cache (no Rojo required)."
---

# `studkit-init` — Place Onboarding, Conventions & Build Cache (v1)

Set up clean Studio architecture, persistent place rules, and an initial build cache once per game so every future `studkit` session knows what already exists without scanning the entire DataModel.

## 1. Inspect the Open Place (Read-Only)

1. Call `list_roblox_studios` (confirm target place if multiple are open) and `get_studio_state` (must be `Edit` mode before applying changes).
2. Call `list_roblox_skills` and `get_best_practices`.
3. Explore `ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, `StarterPlayer.StarterPlayerScripts`, `StarterGui`, and `ReplicatedFirst` using `search_game_tree` and targeted `script_read`.
4. Detect existing patterns rather than overriding them:
   - Existing service folders, loaders, or remote wrappers.
   - Existing systems/UI already built in the place (to pre-populate `Manifest`).
   - Existing `ServerStorage.Studkit.PlaceConfig` or `Manifest` (upgrade without clobbering user entries).

## 2. Propose Setup Plan (Mandatory Approval Gate)

Present **In My Own Words** with the proposed setup table and wait for explicit approval before editing Studio:

- **Service folder layout:** Clean folders only where missing (for example `ReplicatedStorage.Shared`, `ReplicatedStorage.Remotes`, `ServerScriptService.Systems`, `StarterPlayer.StarterPlayerScripts.Controllers`). Preserve all existing scripts and folders.
- **Persistent place manifest (`ServerStorage.Studkit.PlaceConfig`):** Non-executing `ModuleScript` storing control defaults (`gate`, `rigor`, `save`), path conventions, cleanup pattern, and UI theme token path.
- **Initial build cache (`ServerStorage.Studkit.Manifest`):** Non-executing `ModuleScript` indexing already-existing systems/screens (`paths`, `seams`, `status = "existing" | "verified"`) so new sessions start with a 1-call map instead of re-scanning the place.
- **Optional starter seams:** Only if requested or missing, propose a lightweight shared `CleanupScope` `ModuleScript` and `UITheme` placeholder in `ReplicatedStorage`.

## 3. Apply Approved Setup & Verify

1. Create approved folders and `ModuleScript`s using `multi_edit` / `execute_luau` (`Edit` mode, wrapped in `ChangeHistoryService` recording when supported).
2. Read back `ServerStorage.Studkit.PlaceConfig` and `ServerStorage.Studkit.Manifest` with `script_read` to verify syntax and accuracy.
3. Report **Results** with created paths, pre-indexed existing systems, and whether the user wants to `save_place`.
