---
name: studkit-audit
description: "Strictly read-only Roblox Studio review scoped via ServerStorage.Studkit.Manifest for remote exploits, server authority gaps, DataStore data-loss bugs, memory/connection leaks, deprecated APIs, and UI drift."
---

# `studkit-audit` — Read-Only Security, Leak & Craft Audit (v1.1)

Evaluate Roblox systems and UI (including teammate integrations) skeptically like a senior Roblox engineer and exploit tester. Never soften findings or edit code unless explicitly asked after the review.

## 1. Posture & Independence

- **Read-only:** Never mutate scripts or instances during an audit.
- **Independent critic mode:** When invoked inside `studkit` Phase 4, run in a fresh subagent context (if supported by the host, otherwise an explicit adversarial self-audit) with only the Acceptance Contract, Visual Spec, changed paths, `script_read` contents, and observed Playtest evidence.

## 2. Scope via Manifest & Load Matching Lenses

1. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills` and `get_best_practices` once per session.
2. List `ServerStorage.Studkit.Manifest` via `search_game_tree` (or read legacy single `Manifest`) and read target `Manifest.<System>` modules so the audit targets modified systems and shared seams instead of scanning unrelated verified code.
3. Load only matching reference lenses from [../studkit/references/](../studkit/references/) (`architecture.md`, `ui-fidelity.md`, `feel-vfx.md`, `testing.md`).
4. Read live target scripts (`script_read`), inspect DataModel instances (`inspect_instance`), and review recent `get_console_output` / `screen_capture` evidence.

## 3. Audit Checklist & Severity Calibration

- **Blockers (always `NEEDS FIX`):**
  - **Security / authority holes:** Server trusts client-supplied price, damage, cooldown, target validity, or ownership; missing type/`NaN`/range checks; unthrottled remotes.
  - **Data loss / race bugs:** `DataStore` keyed by username instead of `UserId`, missing `pcall`/retries, missing `BindToClose`, or overwriting player data after failed loads.
  - **Leaks & lifecycle bugs:** Uncleaned `RBXScriptConnection`s, `RunService` loops, or VFX debris on `PlayerRemoving`/`CharacterRemoving`/`Destroying`; `ResetOnSpawn` duplicate listener traps; unchunked bulk loops freezing Studio.
  - **False-done verification:** Claiming runtime or visual pass without executed Playtest/console/capture proof.
  - **UI drift:** Significant layout, color, typography, stroke, or responsive mismatch against a user's reference screenshot or TopBar/mobile overlap.
  - **Deprecated APIs:** Using deprecated patterns flagged by `get_best_practices` when modern APIs apply.
- **Craft Polish (`PASS` allowed if zero Blockers):** Readability, module boundary cleanup, clearer error feedback, or minor tween/spacing polish.

## 4. Report Format

Start with **Findings**:
- Verdict: `PASS` or `NEEDS FIX`.
- List Blockers first by severity, then Polish items. Each item must cite an exact script path (`game.ServerScriptService...`), line/symbol or instance path, explain the concrete failure or exploit risk, and provide a specific fix.
- List any **Unverified** surfaces and summarize what was checked.
