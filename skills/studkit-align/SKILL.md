---
name: studkit-align
description: "Strictly read-only pre-build alignment checkpoint for Roblox Studio: reads teammates' ServerStorage.Studkit.Manifest entries first, flags active teammate conflicts, applies Roblox best practices, and locks an Architecture Contract and Visual Spec."
---

# `studkit-align` — Read-Only Architecture, Team Conflict & Visual Alignment (v1.3)

Verify you and the user share the exact same architectural and visual plan before modifying a single script or instance in Roblox Studio, using `Manifest` to see what teammates built and avoid stepping on active work.

## Strict Constraints

- **Read-only:** Never call `multi_edit`, `execute_luau` mutations, `save_place`, or `start_stop_play` edits.
- **No parroting:** Synthesize the user's goal in clear prose rather than repeating their prompt word for word.
- **Team-aware cache-first inspection:**
  1. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills` and `get_best_practices` once per session.
  2. Read `ServerStorage.Studkit.PlaceConfig` via `script_read` and list `ServerStorage.Studkit.Manifest` via `search_game_tree(path="ServerStorage.Studkit.Manifest", datamodel_type="Edit")` (falling back cleanly if `Manifest` is a legacy single `ModuleScript`). Read relevant `Manifest.<System>` modules in parallel.
  3. Inspect or `script_read` only the specific target paths and shared seams relevant to this request.
  4. **Collision check:** Flag any target or shared dependency marked `status = "in_progress"` by another developer in `Manifest`.
- **If UI work is requested:** Load [../studkit/references/ui-fidelity.md](../studkit/references/ui-fidelity.md) once per session. Extract a complete **Visual Spec Table** from the user's screenshot, or (when no screenshot is provided) from **1** `screen_capture` + property read of a representative existing button/modal in `StarterGui`.

## Reply Format

**In My Own Words** — State the desired gameplay or UI outcome and why it matters in 1–2 sentences. Note any teammate `in_progress` conflicts, material assumptions, non-goals, and questions that would change the design.

**Architecture Contract** — Include exact Studio paths to patch or create, Server vs Client authority boundaries, remote/data contracts, cleanup strategy, observable acceptance outcomes, and key edge cases.

**Visual Spec** — Include the locked Visual Spec Table whenever UI or a reference screenshot is part of the request.

Omit empty sections, invite confirmation or corrections, and stop without editing.
