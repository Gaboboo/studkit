# Studkit Lens: Strict UI/UX Replication & Roblox UI Craft (v1.3)

Load this lens whenever building, restyling, or reviewing UI/UX, and **always** when a reference screenshot is provided or when adding new UI into an existing game.

## 1. Strict Screenshot-to-UI & In-Game Style Matching Protocol

Never guess generic Roblox styling when you have either a user-supplied screenshot **or** existing UI in `StarterGui`.

### Step A0 — When No Screenshot Is Provided (Match Existing Game UI)
If the user asks to add a new button, panel, or modal without attaching a reference screenshot:
1. Check `Manifest` / `StarterGui` and `ReplicatedStorage` (`UITheme`) for existing UI already in the place.
2. Pick **1** representative existing HUD button and/or **1** existing modal/panel already in `StarterGui`, ensure it is temporarily visible in `Edit` mode, capture **1** `screen_capture` of the live in-game UI, and inspect its properties (`UICorner`, `UIStroke`, `UIGradient`, `FontFace`, `TextStroke`, layered bevels/shadows, `ScaleType`/`SliceCenter`, and button tween behavior).
   - *Quota guard:* Cap reference captures at **1** representative existing screen/widget, and skip re-capturing if that style is already in your current session context.
3. Use that live capture + property read as your reference target in Step A below so the new button/modal looks native to the game.

### Step A — Extract a locked Visual Spec Table first
Inspect the screenshot carefully and document every layer before writing code or creating `GuiObject`s:

1. **Layout & Anchor Zones:** Major screen regions (top bar, side rail, modal frame, footer dock), exact `ZIndexBehavior.Sibling` hierarchy, `AnchorPoint`, and `Position` ratios.
2. **Proportions & Sizing:** Width/height percentages relative to parent or viewport, card/tile aspect ratios, icon-to-label ratios, and padding/gap rhythm.
3. **Color Palette & Gradients:** Exact hex/RGB values for backdrop dimmers, card fills, secondary containers, primary/secondary/danger buttons, dividers, text primary/muted, and `BackgroundTransparency`. For gradients, record `UIGradient` color stops, transparency stops, and `Rotation`.
4. **Borders, Corners & Depth:** `UICorner` radius, `UIStroke` thickness, color, transparency, `ApplyStrokeMode`, and layered bevels/shadows (or 9-slice `ImageLabel` parameters if used).
5. **Typography:** Closest Roblox `Font` / `FontFace` (`BuilderSans`, `Montserrat`, `FredokaOne`, `GothamSSm`, `RobotoMono`, etc.), weight (`Bold`, `ExtraBold`, `SemiBold`, `Medium`, `Regular`), alignment (`TextXAlignment`/`TextYAlignment`), casing, text stroke/outline, and size hierarchy.
6. **Icons & Imagery:** Distinguish geometric/text badges from custom icons or 9-slice textures. If custom artwork needs an uploaded asset ID that does not exist in the place yet, use a clearly named placeholder slot and tell the user which `rbxassetid://` slots need artwork instead of inventing crude placeholder shapes.
7. **Interactive & Edge States:** Hover, pressed, selected, disabled, empty (`0` items), loading, error, and text/list overflow.

### Step B — Sync Shared UI Theme Tokens
- Check `ReplicatedStorage` (or `ServerStorage.Studkit.PlaceConfig`) for an existing UI theme/tokens `ModuleScript`.
- When building the first screens from a reference screenshot, offer/save extracted palette, typography, corner radii, stroke, and button tween tokens into a shared `ReplicatedStorage` UI Theme `ModuleScript` so later screens match automatically unless a new screenshot overrides them.

### Step C — Build Responsive Roblox UI Deterministically
Construct or update `StarterGui` hierarchies in `Edit` mode via `execute_luau` (using `ChangeHistoryService` recording when supported):

- Set `ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling` and configure `ScreenInsets` / `IgnoreGuiInset` intentionally so headers never collide with Roblox's TopBar or device safe areas.
- Size and position major regions with `Scale` (`UDim2.fromScale`), locked with `UIAspectRatioConstraint` on cards, icons, and modals so proportions stay faithful across ultrawide, 16:9, and mobile screens.
- Add `UISizeConstraint` (`MinSize` / `MaxSize`) on interactive buttons and HUDs so controls stay readable on phones and do not blow up on 4K displays.
- Use `UIListLayout` / `UIGridLayout` + `UIPadding` rather than manual sibling pixel math. Watch `AutomaticSize` + `UIPadding` behavior on containers so edges do not clip.
- Protect labels with `UITextSizeConstraint`, `TextWrapped = true`, or `TextTruncate = Enum.TextTruncate.AtEnd`.
- Use `CanvasGroup` when group opacity fades or rounded clipping on complex children is needed (keep `CanvasGroup` scope tight to avoid excess texture memory).

### Step D — Mandatory Visual Parity Loop
1. Enable UI preview in `Edit` mode (`StarterGui.ShowDevelopmentGui = true` when appropriate) and capture `screen_capture`.
2. Compare the Studio screenshot directly against the user's reference screenshot across **every** Visual Spec row (proportions, alignment, spacing, hex colors, gradients, corner radius, stroke weight, typography weight/contrast).
3. Fix any mismatch and re-capture until faithful. Never call a rough approximation `PASS`.

## 2. Multi-Device & Input Polish

- Run `rbx-device-simulator-lua` (via `get_roblox_skill`, loaded once per session) across desktop (16:9) and mobile/phone viewports whenever layout geometry, sizing, or constraints are created or modified. Skip redundant multi-viewport sweeps on asset-only, color-only, or copy-only swaps where layout did not change.
- Support mouse/keyboard, touch, and gamepad cleanly (`UserInputService.PreferredInput`, `Selectable` / `GuiService.SelectedObject`, Input Action System).
- Keep button hover/press tweens crisp and interruptible (`TweenService` canceling prior state tweens cleanly on pointer exit or rapid clicks).
- Verify all data-driven lists/grids for `empty` (`0` items), `populated`, and `overflow` (`ScrollingFrame` with `AutomaticCanvasSize`, long item names, large formatted numbers).
