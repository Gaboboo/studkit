---
name: studkit-feel
description: "Roblox VFX, animation, spatial audio, camera kick, and game-feel skill: extends existing Manifest handlers, builds client-side presentation with zero debris leaks, and verifies timing via Play-mode video_capture."
---

# `studkit-feel` — VFX, Animation, Audio & Game-Feel (v1)

Add responsive combat impact, movement juice, ability VFX, spatial audio, and character animation polish without hurting server performance or leaking instances.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/feel-vfx.md](../studkit/references/feel-vfx.md) once per session.
2. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills` and `get_best_practices` once per session, loading `rbx-generate-animation`, `rbx-scene-analysis`, or `rbx-perf-profiling` when relevant.
3. Read `ServerStorage.Studkit.Manifest` and `ServerStorage.Studkit.PlaceConfig` via `script_read` first to locate existing client controllers, remotes, and VFX modules without full-place scans.

## Workflow

### 1. Align on Timing & Replication
- Present **In My Own Words**: exact trigger seam (existing `Manifest` remote/attribute -> client handler), visual/audio/camera beats (anticipation, impact/hitstop, follow-through, decay), target `AnimationPriority` / markers, and motion-settings respect (camera shake toggle/scale).
- Pause for approval unless already confirmed in the current turn or `gate=auto`.

### 2. Build Client-Side Polish (`Edit` Mode)
- Patch existing controllers cleanly rather than rewriting working combat/movement logic.
- Keep authoritative logic on the server; execute all `ParticleEmitter:Emit()`, `Beam`, `Trail`, `Highlight`, `TweenService`, `Lighting` pulses, camera recoil/FOV kicks, and Audio API (`AudioPlayer`, `AudioEmitter`, `AudioListener`, `Wire`) graphs on the `Client`.
- Use `generate_animation` (`datamodel_type: "Edit"`) when creating new R15+ animations or upscaling R6 clips.
- Enforce deterministic cleanup for every spawned `Attachment`, emitter, highlight, tween, and `BindToRenderStep` callback so repeated triggers never leak memory or `Workspace` instances.

### 3. Timing, Leak & Motion Verification
1. Boot Play mode (`start_stop_play(is_start=true)`).
2. Trigger the ability/movement sequence repeatedly via `user_keyboard_input`, `user_mouse_input`, or `character_navigation`.
3. Record `video_capture` (`datamodel_type: "Client"`) to verify visual beat alignment, animation marker sync, camera reaction, and clean fade-out.
4. Run a single `execute_luau` (`Client`) check (or `rbx-scene-analysis`) after repeated triggers to verify zero orphaned VFX instances or `RenderStepped` bindings remain, and confirm clean `get_console_output`.
5. Stop Play mode (`is_start: false`), and update `ServerStorage.Studkit.Manifest` with modified polish paths and `verified` status.

## Output

Report **Results** with modified scripts/assets, timing and leak verification (`PASS` / `FAIL`), `get_console_output` status, the `video_capture` artifact path for your subjective game-feel review, `Manifest` update, and ask before calling `save_place`.
