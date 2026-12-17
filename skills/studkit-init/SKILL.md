---
name: studkit-init
description: "Onboard a new or existing Roblox Studio place (solo or Team Create) with clean service structure, ServerStorage.Studkit.PlaceConfig rules, and a per-system ServerStorage.Studkit.Manifest folder."
---

# `studkit-init` — Place Onboarding, Conventions & Team Create Manifest (v1.1)

Set up clean Studio architecture, persistent place rules, and a per-system `Manifest` folder so solo or Team Create developers (and their AIs) share clear context without overwriting each other.

## 1. Inspect the Open Place (Read-Only)

1. Call `list_roblox_studios` (confirm target place if multiple are open) and `get_studio_state` (must be `Edit` mode before applying changes).
2. Call `list_roblox_skills` and `get_best_practices`.
3. Explore `ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, `StarterPlayer.StarterPlayerScripts`, `StarterGui`, and `ReplicatedFirst` using `search_game_tree` and targeted `script_read`.
4. Detect existing patterns rather than overriding them:
   - Existing service folders, loaders, or remote wrappers.
   - Existing systems/UI already built in the place (to pre-index into `Manifest`).
   - Existing `ServerStorage.Studkit.PlaceConfig` or `Manifest` (upgrade without clobbering user entries; offer to split a legacy single `Manifest` `ModuleScript` into a `Manifest` folder of per-system `ModuleScript`s if desired).

## 2. Propose Setup Plan (Mandatory Approval Gate)

Present **In My Own Words** with the proposed setup table and wait for explicit approval before editing Studio:

- **Service folder layout:** Clean folders only where missing (for example `ReplicatedStorage.Shared`, `ReplicatedStorage.Remotes`, `ServerScriptService.Systems`, `StarterPlayer.StarterPlayerScripts.Controllers`). Preserve all existing scripts and folders.
- **Persistent place manifest (`ServerStorage.Studkit.PlaceConfig`):** Non-executing `ModuleScript` storing control defaults (`gate`, `rigor`, `save`), path conventions, cleanup pattern, UI theme token path, and optional Team Create reminder (commit Script Drafts so collaborators/AI see changes).
- **Per-system build cache folder (`ServerStorage.Studkit.Manifest`):** A `Folder` containing one small `ModuleScript` per existing system or screen (`Manifest.<System>`), recording `system`, `owner`, `status` (`"existing" | "verified"`), `updatedAt`, `summary`, `paths`, `seams`, and `changes` (capped at the latest 5 `{ author, date, note, touched }` entries) so teammates never overwrite one shared manifest file.
- **Optional starter seams:** Only if requested or missing, propose a lightweight shared `CleanupScope` `ModuleScript` and `UITheme` placeholder in `ReplicatedStorage`.

## 3. Apply Approved Setup & Verify

1. Create approved folders and `ModuleScript`s using `multi_edit` / `execute_luau` (`Edit` mode, wrapped in `ChangeHistoryService` recording when supported).
2. Read back `ServerStorage.Studkit.PlaceConfig` and list `ServerStorage.Studkit.Manifest` with `search_game_tree` to verify structure.
3. Report **Results** with created paths, pre-indexed systems, Team Create notes if applicable, and whether the user wants to `save_place`.
