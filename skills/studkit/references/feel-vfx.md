# Studkit Lens: Roblox VFX, Animation & Game-Feel (v1.3)

Load this lens when building combat feedback, movement feel, abilities, UI/world juice, camera reactions, spatial audio, or character animations.

## 1. Concept-Image-to-3D-Parts Workflow (New Custom FX)

When creating brand-new custom VFX (signature abilities, explosions, weather events, auras) without an existing visual reference:

1. **Generate 1 visual concept image first (quota guard):** Generate **1** concept image (not a multi-image batch) showing the desired 3D silhouette, core, shockwave layers, energy arcs, and color palette. Skip concept image generation for small numeric, color, or timing tweaks on existing FX.
2. **Build real 3D Roblox elements from that image:** Use the generated image as your visual blueprint and construct actual **Roblox 3D parts and FX instances** (`Part` / `MeshPart` / `SpecialMesh` shockwave rings, layered glowing cores, `Beam`s, `Trail`s, `ParticleEmitter`s, `PointLight`s, `Highlight`s, `TweenService` motion) that resemble the concept in 3D space. Do **not** replace 3D FX geometry with flat 2D image decals/billboards alone (use custom textures only as secondary sprites inside emitters or beams when needed).
3. **Preview & compare:** Compare Studio `screen_capture` / `video_capture` output against the concept image and verify clean scaling, silhouettes, and readability from gameplay camera angles.

## 2. Client-Side Presentation Architecture

- **Never simulate cosmetic VFX on the server:** The server owns authoritative hit detection, cooldowns, and state transitions, then notifies nearby clients via compact `RemoteEvent` / `UnreliableRemoteEvent` payloads or replicated attributes.
- **Clients render presentation locally:** Spawn `ParticleEmitter:Emit()` bursts, `Beam`s, `Trail`s, `Highlight`s, `PointLight` flashes, `TweenService` shockwaves, camera FOV/shake kicks, hitstop, and audio on the `Client` so server FPS and network bandwidth stay clean.
- **Honor user settings:** Keep camera shake and screen flashes routed through a single client settings check (intensity multiplier / disable toggle) so accessibility or motion-sensitivity options work globally.

## 3. Engine-Native Audio & Animation

Per `get_best_practices`:

- **Audio API:** Use `AudioPlayer`, `AudioEmitter`, `AudioListener`, and `Wire` for new spatial and UI audio graphs instead of legacy `Sound` / `SoundGroup` setups unless matching an existing legacy audio module in the place.
- **Animation:**
  - Set intentional `AnimationPriority` (`Core`, `Idle`, `Movement`, `Action`, `Action2`–`Action4`) and blend fade times cleanly; use `AnimationTrack:GetMarkerReachedSignal` for syncing VFX/SFX bursts to exact strike/step frames.
  - Prefer `AnimationGraph` / `AnimationTrack:SetParameter` for blended locomotion/combat trees when building modern rigs.
  - Use `generate_animation` (`datamodel_type: "Edit"`) when creating new R15+ character animations from a prompt or upscaling R6 clips to R15.

## 4. Zero-Leak Cleanup & Budgets

- **Deterministic debris teardown:** Every spawned `Attachment`, `ParticleEmitter`, `Highlight`, `AudioPlayer`, `Tween`, or temporary `Part` must clean up deterministically after its longest emitter lifetime (`ParticleEmitter.Lifetime.Max` + trail/tween duration) or on character/target `Destroying` — never leave orphaned `Attachment`s in `Workspace` or `Terrain`.
- **Pool or throttle rapid effects:** Cap rapid-fire emitters and hit highlights per second so spammy multi-hit abilities do not tank mobile FPS.
- **No `wait` inside `RenderStepped`:** Drive camera recoil/shake and spring interpolation with `dt`-normalized math inside `RunService:BindToRenderStep` / `RenderStepped` and unbind cleanly when inactive.

## 5. Verification & Honest Feel Sign-Off

- In `Play` mode, trigger the action/ability via `user_mouse_input` / `user_keyboard_input` / `character_navigation`, check `get_console_output` for zero errors, and run `video_capture` (`datamodel_type: "Client"`) to verify sync between animation markers, VFX burst, camera kick, and cleanup.
- Inspect `Workspace` / `Terrain` instance counts after repeated triggers (or use `rbx-scene-analysis` / `rbx-perf-profiling`) to prove zero leftover debris or frame spikes.
- **Explicit feel boundary:** State technical timing, sync, frame rate, and cleanup results from observed captures, and share the `video_capture` artifact path so the user makes the final subjective call on game feel.
