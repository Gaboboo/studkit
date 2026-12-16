---
name: studkit-blueprint
description: "Turn a rough Roblox game or system idea into an architectural Blueprint and dependency-ordered vertical slices saved in ServerStorage.Studkit.Blueprints."
---

# `studkit-blueprint` — Game Architecture & Vertical-Slice Blueprints

Shape an idea into a concrete, Studio-ready Roblox architecture and vertical build slices before writing gameplay scripts.

## 1. Inspect Place & Current Guidance

1. Call `list_roblox_studios`, `get_studio_state`, `list_roblox_skills`, and `get_best_practices`. Load any Studio skills matching the system (such as `rbx-open-cloud-usage`, `rbx-instrument-analytics`, `rbx-permissions`, `rbx-configs-experimentation`), or read full Roblox guide pages via `http_get` (no query).
2. Read `ServerStorage.Studkit.PlaceConfig` (if present) and explore existing services with `search_game_tree` and `script_read` so the blueprint plugs into real place paths.

## 2. Resolve Material Design Decisions Only

Interview the user concisely only on unresolved gameplay, UX, economy, or persistence choices. Do not ask about details already visible in the Studio tree.

## 3. Slice Vertically (Playable End-to-End Slices)

Reject horizontal-only slices like "build all remotes" or "build all UI with fake buttons." Every slice cuts through data, server authority, client controller/UI, and verification so each slice is playable and testable in `start_stop_play`.

Structure the Blueprint cleanly:

- **Goal & Non-Goals**
- **DataModel & Authority Map:** Exact script/module paths in `ServerScriptService`, `ReplicatedStorage`, `StarterPlayerScripts`, `StarterGui`, plus what stays strictly server-authoritative.
- **Contracts & Persistence:** Remote names/payloads/validation rules, `DataStore` schema keyed by `UserId` (`BindToClose` + load-failure guard), and Roblox compliance (`PolicyService` odds for paid random items, `TextService` filtering for custom text).
- **UI & Feel Targets:** Screens needed (referencing `studkit-ui` / screenshots) and feedback pass targets (`studkit-feel`).
- **Ordered Vertical Slices:** Each slice lists `Blocked by`, `Acceptance Contract`, `Edge States`, and `Playtest Verification Hint`.

## 4. Approval Gate & Persist Blueprint

1. Present **In My Own Words** with the full draft Blueprint and slice table.
2. **Stop and wait for user approval** before creating or updating anything in Studio.
3. After approval, save the Blueprint as a `ModuleScript` (or structured comment/table module) at `ServerStorage.Studkit.Blueprints.<slug>` using `multi_edit` (`Edit` mode), read it back to verify, and report **Results** with the first ready slice to build with `studkit`.
