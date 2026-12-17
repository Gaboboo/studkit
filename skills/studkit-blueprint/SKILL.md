---
name: studkit-blueprint
description: "Turn a rough Roblox game or system idea into an architectural Blueprint with slice status tracking saved in ServerStorage.Studkit.Blueprints."
---

# `studkit-blueprint` — Game Architecture & Vertical-Slice Blueprints (v1.1)

Shape an idea into a concrete, Studio-ready Roblox architecture and vertical build slices with persistent progress tracking before writing gameplay scripts.

## 1. Inspect Place & Team Create Manifest

1. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills` and `get_best_practices` once per session, loading matching Studio skills (`rbx-open-cloud-usage`, `rbx-instrument-analytics`, `rbx-permissions`, `rbx-configs-experimentation`) or full guide pages via `http_get` (no query).
2. Read `ServerStorage.Studkit.PlaceConfig` via `script_read` and list `ServerStorage.Studkit.Manifest` via `search_game_tree(path="ServerStorage.Studkit.Manifest", datamodel_type="Edit")` (falling back cleanly if `Manifest` is a single legacy `ModuleScript`). Read relevant `Manifest.<System>` modules in parallel so you see what teammates already built without broad DataModel scans.

## 2. Resolve Material Design Decisions Only

Interview the user concisely only on unresolved gameplay, UX, economy, or persistence choices. Never ask about facts already visible in `Manifest` or `PlaceConfig`.

## 3. Slice Vertically (Playable End-to-End Slices)

Reject horizontal-only layers like "build all remotes" or "build all UI with fake buttons." Every slice cuts through data, server authority, client controller/UI, and Playtest verification so each slice is demoable end-to-end (and cleanly assignable to different developers in Team Create).

Structure the Blueprint cleanly:

- **Goal & Non-Goals**
- **DataModel & Authority Map:** Exact script/module paths in `ServerScriptService`, `ReplicatedStorage`, `StarterPlayerScripts`, `StarterGui`, plus what stays strictly server-authoritative.
- **Contracts & Persistence:** Remote names/payloads/validation rules, `DataStore` schema keyed by `UserId` (`BindToClose` + load-failure guard), and Roblox compliance (`PolicyService` odds for paid random items, `TextService` filtering for custom text).
- **UI & Feel Targets:** Screens needed (`studkit-ui` / reference screenshots) and feedback pass targets (`studkit-feel`).
- **Ordered Vertical Slices:** Each slice tracks `id`, `status` (`"pending" | "in_progress" | "done"`), `owner`, `blockedBy`, `paths`, `Acceptance Contract`, `Edge States`, and `Verification Hint`.

## 4. Approval Gate & Persist Blueprint

1. Present **In My Own Words** with the draft Blueprint and slice table.
2. **Stop and wait for user approval** before creating or updating anything in Studio.
3. After approval, save the Blueprint as a `ModuleScript` at `ServerStorage.Studkit.Blueprints.<slug>` using `multi_edit` (`Edit` mode), read it back to verify, and report **Results** with the first `pending` slice ready to build via `studkit`.
