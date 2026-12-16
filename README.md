# studkit

A Studio-native Agent Skills suite for building, styling, testing, and auditing Roblox games directly inside Roblox Studio (no Rojo required).

Works with **Codex**, **Antigravity**, and other `SKILL.md`-compatible coding agents connected to the **Roblox Studio MCP server**.

## Why studkit

- **Direct Studio workflow:** Reads and edits scripts (`script_read`, `multi_edit`), builds instances (`execute_luau`), and stores persistent place rules and blueprints inside `ServerStorage.Studkit` so sessions stay consistent without Rojo or git worktrees.
- **Current Roblox APIs first:** Requires checking `list_roblox_skills` and `get_best_practices` before planning so systems use Server Authority, the Input Action System, the Audio API, and `TextService` filtering instead of deprecated patterns.
- **Strict screenshot-to-UI replication:** Extracts a locked Visual Spec (proportions, hex colors, gradients, corner radii, strokes, typography, and edge states) before building in `StarterGui`, then compares `screen_capture` output against your reference image and checks viewports with `rbx-device-simulator-lua`.
- **Play-mode verification:** Runs `rbx-unit-test`, boots `start_stop_play`, drives mouse/keyboard/character inputs, tests spoofed `Client -> Server` remote payloads, and gates on `get_console_output` before claiming done.

## Workflow

```text
studkit-init         (once per place: folder conventions + ServerStorage.Studkit.PlaceConfig)
     |
studkit-blueprint    (big idea -> vertical slices saved in ServerStorage.Studkit.Blueprints)
     |
     +--> studkit    (main orchestrator)
             |-- 1. studkit-align   (read-only Architecture Contract + Visual Spec)
             |-- 2. Build           (sequential Studio edits + studkit-ui / studkit-feel)
             |-- 3. studkit-test    (unit tests + Play-mode Server/Client assertions)
             +-- 4. studkit-audit   (read-only exploit, leak & UI drift review)
```

## Included skills

| Skill | Role | Edits Studio? |
| --- | --- | --- |
| `studkit` | Main `Align -> Build -> Test -> Audit` loop for Studio tasks | Yes |
| `studkit-init` | Onboards a place and creates `ServerStorage.Studkit.PlaceConfig` | After approval |
| `studkit-blueprint` | Turns a game or system idea into playable vertical slices | After approval |
| `studkit-align` | Pre-build read-only Architecture Contract and Visual Spec checkpoint | No |
| `studkit-ui` | Screenshot-to-UI builder with shared `ReplicatedStorage` theme tokens | Yes |
| `studkit-feel` | Client-side VFX, spatial audio, camera kick, and animation polish | Yes |
| `studkit-test` | Standalone `rbx-unit-test`, UI bounds, and Play-mode verifier | Playtest only |
| `studkit-audit` | Read-only review for remote exploits, `DataStore` races, leaks, and UI drift | No |

## Requirements

1. **Roblox Studio** open with your `.rbxl` or Team Create place.
2. **Roblox Studio MCP server** configured and enabled in Codex (or your agent client).

## Install in Codex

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

Restart Codex after copying so it picks up all 8 skills.

### Using Codex `$skill-installer`

If you prefer installing through Codex directly, install `studkit` alongside whichever sub-skills you want from this repository (make sure `studkit` itself is installed so `../studkit/references/` resolves):

```text
$skill-installer install https://github.com/Gaboboo/studkit/tree/main/skills/studkit
$skill-installer install https://github.com/Gaboboo/studkit/tree/main/skills/studkit-ui
```

### Antigravity

Copy `skills/studkit*` into `~/.gemini/config/skills/` (global) or `.agents/skills/` (workspace).

## Quick start in Studio

1. Open your place in Roblox Studio and start a new Codex session:
   - Run `studkit-init` once to inspect your hierarchy and create `ServerStorage.Studkit.PlaceConfig`.
2. For a large system (inventory, pet hatching, combat loop):
   - Run `studkit-blueprint` to slice it into end-to-end playable milestones.
3. For a UI screen from a screenshot:
   - Attach your reference screenshot and invoke `studkit-ui` to extract the Visual Spec, sync theme tokens, build in `StarterGui`, and verify with `screen_capture` and Device Simulator.
4. For any feature end-to-end:
   - Invoke `studkit` (add inline overrides like `gate=auto`, `rigor=strict`, or `save=auto` when needed).

## Controls (inline overrides)

| Control | Default | Options | Purpose |
| --- | --- | --- | --- |
| `gate` | `align` | `align`, `checkpoint`, `auto` | Pause after Alignment, pause before handoff too, or run without pausing |
| `rigor` | `standard` | `fast`, `standard`, `strict` | Controls test depth and whether an independent Critic audit runs |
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
