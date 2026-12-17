# studkit (`v1`)

A Studio-native Agent Skills suite for building, styling, testing, and auditing Roblox games directly inside Roblox Studio (no Rojo required).

Works with **Codex**, **Antigravity**, and other `SKILL.md`-compatible coding agents connected to the **Roblox Studio MCP server**.

## What changed in v1

- **Cross-session build cache (`ServerStorage.Studkit.Manifest`):** Records built systems, `StarterGui` screens, remotes/seams, and `verified` status inside the place so new sessions load a 1-call project map instead of scanning the entire DataModel.
- **Patch-only incremental edits:** Verified scripts and `ScreenGui` trees are patched in place rather than rebuilt from scratch.
- **Risk-gated testing & audit:** Spoofed-remote checks, `DataStore` failure checks, and Critic audits run automatically when touching remotes, persistence, or economy seams, while skipping heavy sweeps on pure UI or client polish.
- **Batched Playtest assertions & session caching:** Combines `Server` assertions into one `execute_luau` call, `Client` assertions into one call, and caches `list_roblox_skills`, `get_best_practices`, and `PlaceConfig` once per session to cut token usage and latency.
- **Preserved UI visual preview gate:** `studkit` and `studkit-ui` still capture and present `screen_capture` UI previews before wiring gameplay logic or moving to additional screens.

## Why studkit

- **Direct Studio workflow:** Reads and edits scripts (`script_read`, `multi_edit`), builds instances (`execute_luau`), and stores persistent rules (`PlaceConfig`), plans (`Blueprints`), and build state (`Manifest`) inside `ServerStorage.Studkit`.
- **Current Roblox APIs first:** Checks `list_roblox_skills` and `get_best_practices` so systems use Server Authority, the Input Action System, the Audio API, and `TextService` filtering instead of deprecated patterns.
- **Strict screenshot-to-UI replication:** Extracts a locked Visual Spec (proportions, hex colors, gradients, corner radii, strokes, typography, and edge states) before building in `StarterGui`, compares `screen_capture` output against your reference image, and checks viewports with `rbx-device-simulator-lua`.
- **Play-mode verification:** Runs `rbx-unit-test`, boots `start_stop_play`, drives mouse/keyboard/character inputs, checks batched `Server` and `Client` state, and gates on `get_console_output`.

## Workflow

```text
studkit-init         (once per place: PlaceConfig + initial Manifest cache)
     |
studkit-blueprint    (big idea -> vertical slices saved in ServerStorage.Studkit.Blueprints)
     |
     +--> studkit    (main orchestrator: reads Manifest first)
             |-- 1. studkit-align   (read-only Architecture Contract + Visual Spec)
             |-- 2. Build           (incremental Studio patches + studkit-ui / studkit-feel)
             |-- 3. studkit-test    (unit tests + batched Play-mode assertions)
             +-- 4. studkit-audit   (risk-gated exploit, leak & UI drift review -> updates Manifest)
```

## Included skills

| Skill | Role | Edits Studio? |
| --- | --- | --- |
| `studkit` | Main incremental loop (`Align -> Build -> Test -> Audit`) with `Manifest` caching | Yes |
| `studkit-init` | Onboards a place and creates `PlaceConfig` + initial `Manifest` | After approval |
| `studkit-blueprint` | Turns a game or system idea into vertical slices with status tracking | After approval |
| `studkit-align` | Pre-build read-only Architecture Contract and Visual Spec checkpoint | No |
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

Restart Codex after copying so it loads the latest `v1` skills.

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
   - Run `studkit-init` once to inspect your hierarchy and create `PlaceConfig` + `Manifest`.
2. For a large system (inventory, pet hatching, combat loop):
   - Run `studkit-blueprint` to slice it into end-to-end playable milestones.
3. For a UI screen from a screenshot:
   - Attach your reference screenshot and invoke `studkit-ui` to extract the Visual Spec, preview `screen_capture` first, wire interactions, and check Device Simulator.
4. For any feature end-to-end:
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
