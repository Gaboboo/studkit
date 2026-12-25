# studkit (`v1.3`)

A Studio-native Agent Skills suite for building, styling, testing, and auditing Roblox games directly inside Roblox Studio (no Rojo required), built for both solo developers and multi-developer Team Create places.

Works with **Codex**, **Antigravity**, and other `SKILL.md`-compatible coding agents connected to the **Roblox Studio MCP server**.

## Changelog

### v1.3 — In-Game UI Matching & Concept-to-3D-Parts FX
- **Match existing game UI when no screenshot is attached:** When adding a new button, panel, or modal without a reference screenshot, `studkit-ui`, `studkit-align`, and `ui-fidelity.md` capture **1** representative existing HUD button/modal in `StarterGui` and inspect its live properties (`UICorner`, `UIStroke`, `UIGradient`, `FontFace`, 9-slice/shadows) so new UI matches the rest of your game.
- **Concept-image-to-3D-parts VFX:** When designing new custom FX in `studkit-feel`, generates **1** visual concept image first (skipping image gen on small color/timing tweaks) and uses it as a blueprint to build real **3D Roblox parts and FX elements** (`Part`/`MeshPart`, `Beam`, `Trail`, `ParticleEmitter`, `PointLight`, `TweenService`) instead of replacing 3D FX with flat image decals alone.

### v1.2 — Targeted Patch Mode & Low-Overhead Verification
- **Targeted Patch fast path:** When swapping assets/icons, colors, or copy on an existing screen or script (or when specifying `"Edit mode only"` / `"keep layout"`), `studkit` and `studkit-ui` read only the affected script, skip multi-viewport Device Simulator sweeps, and run **one** focused Edit-mode verification pass plus **one** `screen_capture`.
- **Zero-reload & no-repeat guards:** Prevents reloading `references/*.md`, `PlaceConfig`, `Manifest`, `list_roblox_skills`, `get_best_practices`, or repeating identical checks within the same conversation.
- **Open Cloud upload folder reuse:** Saves generated images/assets inside an already-approved MCP Open Cloud upload folder (or confirms the path first) to avoid wasted permission-blocked retries.

### v1.1.1 — Capped Per-System Change History
- **Capped `changes` log inside `Manifest.<System>`:** Tracks the latest **5** edits per system (`author`, `date`, `note`, `touched`) newest-first so teammates and AIs see who changed what without bloating file size.

### v1.1 — Team Create Multi-Developer Manifest
- **Per-system `ServerStorage.Studkit.Manifest` folder:** Stores one small `ModuleScript` per feature or screen (`Manifest.Inventory`, `Manifest.ShopUI`) instead of one shared file, so multiple developers' AIs never overwrite each other's manifest entries in Team Create.
- **Cross-developer discovery & handoff:** Each module records `system`, `owner`, `status` (`"in_progress" | "verified" | "needs-retest"`), `updatedAt`, `summary`, `paths`, and `seams` so any teammate's AI reads what others already built in seconds.
- **Team collision guard & live script reads:** Warns before touching systems marked `in_progress` by another developer, always reads live scripts with `script_read` before `multi_edit` so manual edits by teammates are never clobbered, and reminds developers to commit Team Create Script Drafts.
- **Backward compatible:** Still reads a legacy single `ModuleScript` `ServerStorage.Studkit.Manifest` from v1 cleanly.

### v1.0 — Manifest Cache, Risk-Gated Testing & Batched Assertions
- **Cross-session build cache (`ServerStorage.Studkit.Manifest`):** Loads built system paths and blueprint slice status (`pending` / `in_progress` / `done`) instead of crawling the entire DataModel every session.
- **Patch-only incremental edits:** Verified scripts and `ScreenGui` trees are patched in place rather than rebuilt from scratch.
- **Risk-gated testing & audit:** Spoofed-remote checks, `DataStore` failure checks, and Critic audits run automatically when touching remotes, persistence, or economy seams, while skipping heavy sweeps on pure UI or client polish.
- **Batched Playtest assertions & session caching:** Combines `Server` assertions into one `execute_luau` call, `Client` assertions into one call, and caches `list_roblox_skills`, `get_best_practices`, and `PlaceConfig` once per session.
- **Preserved UI visual preview gate:** `studkit` and `studkit-ui` capture and present `screen_capture` UI previews before wiring gameplay logic or moving to additional screens.

## Why studkit

- **Direct Studio workflow:** Reads and edits scripts (`script_read`, `multi_edit`), builds instances (`execute_luau`), and stores persistent rules (`PlaceConfig`), plans (`Blueprints`), and per-system build state (`Manifest/<System>`) inside `ServerStorage.Studkit`.
- **Current Roblox APIs first:** Checks `list_roblox_skills` and `get_best_practices` so systems use Server Authority, the Input Action System, the Audio API, and `TextService` filtering instead of deprecated patterns.
- **Strict screenshot-to-UI replication:** Extracts a locked Visual Spec (proportions, hex colors, gradients, corner radii, strokes, typography, and edge states) before building in `StarterGui`, compares `screen_capture` output against your reference image, and checks viewports with `rbx-device-simulator-lua`.
- **Play-mode verification:** Runs `rbx-unit-test`, boots `start_stop_play`, drives mouse/keyboard/character inputs, checks batched `Server` and `Client` state, and gates on `get_console_output`.

## Workflow

```text
studkit-init         (once per place: PlaceConfig + per-system Manifest folder)
     |
studkit-blueprint    (big idea -> vertical slices saved in ServerStorage.Studkit.Blueprints)
     |
     +--> studkit    (main orchestrator: reads teammates' Manifest.<System> entries first)
             |-- 1. studkit-align   (read-only Architecture Contract, team conflict check & Visual Spec)
             |-- 2. Build           (incremental Studio patches + studkit-ui / studkit-feel)
             |-- 3. studkit-test    (unit tests + batched Play-mode assertions)
             +-- 4. studkit-audit   (risk-gated exploit, leak & UI drift review -> updates Manifest.<System>)
```

## Included skills

| Skill | Role | Edits Studio? |
| --- | --- | --- |
| `studkit` | Main incremental loop (`Align -> Build -> Test -> Audit`) with Team Create `Manifest` | Yes |
| `studkit-init` | Onboards a place and creates `PlaceConfig` + `Manifest` folder | After approval |
| `studkit-blueprint` | Turns a game or system idea into vertical slices with status and owner tracking | After approval |
| `studkit-align` | Pre-build read-only alignment, teammate `in_progress` warning, and Visual Spec | No |
| `studkit-ui` | Screenshot-to-UI builder with UI imagery preview gate and shared theme tokens | Yes |
| `studkit-feel` | Client-side VFX, spatial audio, camera kick, and animation polish | Yes |
| `studkit-test` | Standalone `rbx-unit-test`, UI bounds, and batched Play-mode verifier | Playtest only |
| `studkit-audit` | Read-only review for remote exploits, `DataStore` races, leaks, and UI drift | No |

## Requirements

1. **Roblox Studio** open with your `.rbxl` or Team Create place.
2. **Roblox Studio MCP server** configured and enabled in Codex (or your agent client).

## Install or update in Codex

Because the `studkit-*` sub-skills load shared lenses from `../studkit/references/`, keep all 8 `studkit*` folders side by side inside the same `skills/` directory (`~/.agents/skills/` for global use, or `.agents/skills/` inside a project).

### Windows (PowerShell)

```powershell
git clone https://github.com/Gaboboo/studkit.git $env:TEMP\studkit-repo
New-Item -ItemType Directory -Path "$HOME\.agents\skills" -Force | Out-Null
Copy-Item "$env:TEMP\studkit-repo\skills\studkit*" "$HOME\.agents\skills\" -Recurse -Force
Remove-Item "$env:TEMP\studkit-repo" -Recurse -Force
```

### macOS / Linux

```bash
git clone https://github.com/Gaboboo/studkit.git /tmp/studkit-repo
mkdir -p ~/.agents/skills
cp -R /tmp/studkit-repo/skills/studkit* ~/.agents/skills/
rm -rf /tmp/studkit-repo
```

Restart Codex after copying so it loads `v1.3`.

### Using Codex `$skill-installer`

If installing through Codex directly, include `studkit` alongside whichever sub-skills you want so `../studkit/references/` resolves:

```text
$skill-installer install https://github.com/Gaboboo/studkit/tree/main/skills/studkit
$skill-installer install https://github.com/Gaboboo/studkit/tree/main/skills/studkit-ui
```

### Antigravity

Copy `skills/studkit*` into `~/.gemini/config/skills/` (global) or `.agents/skills/` (workspace).

## Quick start in Studio

1. Open your place in Roblox Studio and start a new Codex session:
   - Run `studkit-init` once to inspect your hierarchy and create `PlaceConfig` + the `Manifest` folder.
2. For a large system (inventory, pet hatching, combat loop):
   - Run `studkit-blueprint` to slice it into end-to-end playable milestones.
3. For a UI screen from a screenshot:
   - Attach your reference screenshot and invoke `studkit-ui` to extract the Visual Spec, preview `screen_capture` first, wire interactions, and check Device Simulator.
4. For any feature end-to-end (solo or Team Create):
   - Invoke `studkit` (add inline overrides like `gate=auto`, `rigor=fast`, `rigor=strict`, or `save=auto` when needed).

## Controls (inline overrides)

| Control | Default | Options | Purpose |
| --- | --- | --- | --- |
| `gate` | `align` | `align`, `checkpoint`, `auto` | Pause after Alignment, pause before handoff too, or run without pausing |
| `rigor` | `standard` | `fast`, `standard`, `strict` | `fast` = smoke + UI capture; `standard` = batched + risk-gated security audit; `strict` = full edge matrix + Critic |
| `save` | `prompt` | `never`, `prompt`, `auto` | Avoids creating unwanted cloud place versions on intermediate edits |

## Repository layout

```text
studkit/
├── README.md
└── skills/
    ├── studkit/
    │   ├── SKILL.md
    │   └── references/
    │       ├── architecture.md
    │       ├── feel-vfx.md
    │       ├── testing.md
    │       └── ui-fidelity.md
    ├── studkit-align/SKILL.md
    ├── studkit-audit/SKILL.md
    ├── studkit-blueprint/SKILL.md
    ├── studkit-feel/SKILL.md
    ├── studkit-init/SKILL.md
    ├── studkit-test/SKILL.md
    └── studkit-ui/SKILL.md
```
