---
name: studkit-align
description: "Strictly read-only pre-build alignment checkpoint for Roblox Studio: inspects the open place, applies Roblox best practices, and locks an Architecture Contract and Visual Spec before editing."
---

# `studkit-align` — Read-Only Architecture & Visual Alignment

Verify you and the user share the exact same architectural and visual plan before modifying a single script or instance in Roblox Studio.

## Strict Constraints

- **Read-only:** Never call `multi_edit`, `execute_luau` mutations, `save_place`, or `start_stop_play` edits.
- **No parroting:** Synthesize the user's goal in clear prose rather than repeating their prompt word for word.
- **Verify Studio reality first:** Call `list_roblox_studios`, `get_studio_state`, `list_roblox_skills`, and `get_best_practices`. Read `ServerStorage.Studkit.PlaceConfig` if present and inspect affected DataModel paths with `search_game_tree`, `script_read`, `script_grep`, and `inspect_instance`.
- **If a UI screenshot or layout mockup is provided:** Load [../studkit/references/ui-fidelity.md](../studkit/references/ui-fidelity.md) and extract a complete **Visual Spec Table** (regions, proportions, hex palette, gradients, corner radii, strokes, typography, icon slots, and states).

## Reply Format

**In My Own Words** — State the desired gameplay or UI outcome and why it matters in 1–2 sentences. List only material assumptions, non-goals, and questions that would change the design.

**Architecture Contract** — Include exact Studio paths to create or touch, Server vs Client authority boundaries, remote/data contracts, cleanup strategy, observable acceptance outcomes, and key edge cases.

**Visual Spec** — Include the locked Visual Spec Table whenever UI or a reference screenshot is part of the request.

Omit empty sections, invite confirmation or corrections, and stop without editing.
