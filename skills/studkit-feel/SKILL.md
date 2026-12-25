---
name: studkit-feel
description: "Roblox VFX, animation, spatial audio, camera kick, and game-feel skill: extends existing Manifest handlers (including teammates' systems), builds client-side presentation with zero debris leaks, and verifies timing via Play-mode video_capture."
---

# `studkit-feel` — VFX, Animation, Audio & Game-Feel (v1.3)

Add responsive combat impact, movement juice, ability VFX (using a concept image as a blueprint to build real 3D Roblox parts and FX elements), spatial audio, and character animation polish cleanly on top of your or your teammates' systems without leaking instances.

## Mandatory Lens & Pre-flight

1. Read [../studkit/references/feel-vfx.md](../studkit/references/feel-vfx.md) once per session (never reload if already read in this chat).
2. Call `list_roblox_studios` and `get_studio_state`. Call `list_roblox_skills` and `get_best_practices` once per session, loading `rbx-generate-animation`, `rbx-scene-analysis`, or `rbx-perf-profiling` only when relevant.
3. Read `ServerStorage.Studkit.PlaceConfig` and list `ServerStorage.Studkit.Manifest` via `search_game_tree` (or read legacy single `ModuleScript`) once per session. Read relevant `Manifest.<System>` entries to find teammates' remotes/attributes/controllers without scanning the whole place.

## Workflow

### 1. Align on Timing, Visual Concept & Replication
- For **brand-new custom VFX** without an existing visual target, generate **1** concept image first (never multiple images) showing the core, shockwave layers, silhouette, and palette, and preview it with the user before building (skip image generation on small numeric, color, or timing tweaks to existing FX).
- Present **In My Own Words**: exact trigger seam (`Manifest` remote/attribute -> client handler), any teammate `in_progress` warning if applicable, 3D Roblox parts/FX elements planned to resemble the concept image, visual/audio/camera beats (anticipation, impact/hitstop, follow-through, decay), target `AnimationPriority` / markers, and motion-settings respect.
- Pause for approval unless already confirmed in the current turn or `gate=auto`.

### 2. Build Client-Side 3D FX & Polish (`Edit` Mode)
- Always call `script_read` on live target scripts before `multi_edit` so manual edits by teammates are preserved; patch controllers cleanly rather than rewriting working gameplay logic.
- **Build real Roblox 3D FX matching the concept image:** Construct layered `Part` / `MeshPart` / `SpecialMesh` geometry, `Beam`s, `Trail`s, `ParticleEmitter:Emit()` bursts, `Highlight`s, `PointLight` flashes, `TweenService` motion, camera recoil/FOV kicks, and Audio API (`AudioPlayer`, `AudioEmitter`, `AudioListener`, `Wire`) graphs on the `Client` (never replace 3D geometry with flat image decals alone). Keep authoritative logic on the server.
- Use `generate_animation` (`datamodel_type: "Edit"`) when creating new R15+ animations or upscaling R6 clips.
- Enforce deterministic cleanup for every spawned `Attachment`, emitter, highlight, tween, and `BindToRenderStep` callback so repeated triggers never leak memory or `Workspace` instances.

### 3. Timing, Leak & Motion Verification
1. Boot Play mode (`start_stop_play(is_start=true)`).
2. Trigger the ability/movement sequence repeatedly via `user_keyboard_input`, `user_mouse_input`, or `character_navigation`.
3. Record `video_capture` (`datamodel_type: "Client"`) to verify visual beat alignment, animation marker sync, camera reaction, and clean fade-out.
4. Run a single `execute_luau` (`Client`) check (or `rbx-scene-analysis`) after repeated triggers to verify zero orphaned VFX instances or `RenderStepped` bindings remain, and confirm clean `get_console_output`.
5. Stop Play mode (`is_start: false`), and update this feature's `ServerStorage.Studkit.Manifest.<System>` module (`owner`, `status = "verified"`, `updatedAt`, `summary`, `paths`, `seams`), prepending `{ author, date, note, touched }` to `changes` (capped at the latest 5 entries).

## Output

Report **Results** with modified scripts/assets, timing and leak verification (`PASS` / `FAIL`), `get_console_output` status, the `video_capture` artifact path for your subjective game-feel review, `Manifest.<System>` update, and ask before calling `save_place`.
