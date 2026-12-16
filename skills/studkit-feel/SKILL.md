---
name: studkit-feel
description: "Roblox VFX, animation, spatial audio, camera kick, and game-feel skill: builds client-side presentation with zero debris leaks and verifies timing via Play-mode video_capture."
---

# `studkit-feel` — VFX, Animation, Audio & Game-Feel

Add responsive combat impact, movement juice, ability VFX, spatial audio, and character animation polish without hurting server performance or leaking instances.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/feel-vfx.md](../studkit/references/feel-vfx.md) in full.
2. Call `list_roblox_studios`, `get_studio_state`, `list_roblox_skills`, and `get_best_practices`. Load `rbx-generate-animation`, `rbx-scene-analysis`, or `rbx-perf-profiling` via `get_roblox_skill` when relevant.
3. Inspect existing client controllers, VFX folders, remotes, and `ServerStorage.Studkit.PlaceConfig` via `search_game_tree` and `script_read`.

## Workflow

### 1. Align on Timing & Replication
- Present **In My Own Words**: exact trigger seam (server event/attribute -> client handler), visual/audio/camera beats (anticipation, impact/hitstop, follow-through, decay), target `AnimationPriority` / markers, and motion-settings respect (camera shake toggle/scale).
- Pause for approval unless already confirmed in the current turn or `gate=auto`.

### 2. Build Client-Side Polish (`Edit` Mode)
- Keep authoritative logic on the server; execute all `ParticleEmitter:Emit()`, `Beam`, `Trail`, `Highlight`, `TweenService`, `Lighting` pulses, camera recoil/FOV kicks, and Audio API (`AudioPlayer`, `AudioEmitter`, `AudioListener`, `Wire`) graphs on the `Client`.
- Use `generate_animation` (`datamodel_type: "Edit"`) when creating new R15+ animations or upscaling R6 clips.
- Enforce deterministic cleanup for every spawned `Attachment`, emitter, highlight, tween, and `BindToRenderStep` callback so repeated triggers never leak memory or `Workspace` instances.

### 3. Timing, Leak & Motion Verification
1. Boot Play mode (`start_stop_play(is_start=true)`).
2. Trigger the ability/movement sequence repeatedly via `user_keyboard_input`, `user_mouse_input`, or `character_navigation`.
3. Record `video_capture` (`datamodel_type: "Client"`) to verify visual beat alignment, animation marker sync, camera reaction, and clean fade-out.
4. Run `execute_luau` (`Client`) and/or `rbx-scene-analysis` after repeated triggers to verify zero orphaned VFX instances or `RenderStepped` bindings remain, and confirm clean `get_console_output`.
5. Stop Play mode (`is_start: false`).

## Output

Report **Results** with modified scripts/assets, timing and leak verification (`PASS` / `FAIL`), `get_console_output` status, the `video_capture` artifact path for your subjective game-feel review, and ask before calling `save_place`.
