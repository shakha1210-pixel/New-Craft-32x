# GlassCraft Validation Plan

> Milestone: Glass Inventory v0.1
> Target: Minecraft Java Edition 1.21.10
> Resource pack format: 69
> Status: validation plan — in-game checks have not yet been performed.

## 1. Current baseline

The main branch contains the first GlassCraft foundation and prototype assets:

- Inventory container texture: `assets/minecraft/textures/gui/container/inventory.png`
- Slot sprite: `assets/minecraft/textures/gui/sprites/container/slot.png`
- Selected-slot layers are mapped in the asset guide but are not yet present in the repository: `slot_highlight_back.png` and `slot_highlight_front.png` (plus their nine-slice metadata). This is a known implementation gap, not a completed feature.
- Tooltip background and frame sprites, including their nine-slice metadata.

These files are an implementation starting point, not a verified release. A successful GitHub merge confirms repository integration only; it does not confirm that Minecraft loads every override or that the visuals pass gameplay checks.

## 2. Pre-launch technical checks

- [ ] Confirm the client is Minecraft Java Edition 1.21.10.
- [ ] Confirm `pack.mcmeta` declares format 69.
- [ ] Compare every overridden path with the exact 1.21.10 client JAR asset paths.
- [ ] Check PNG dimensions, color mode, alpha channel, and file integrity.
- [ ] Check each `.png.mcmeta` file against the matching vanilla sprite's nine-slice rules.
- [ ] Add and verify the selected-slot back/front sprites and their nine-slice metadata, or explicitly defer selected-state restyling for this milestone.
- [ ] Check that no unrelated vanilla GUI assets are unintentionally overridden.
- [ ] Verify the pack appears in the resource-pack selection screen without a warning.

## 3. Visual test matrix

Run each test with Ultra first, then repeat with Balanced and Subtle once those variants exist.

| Test scene | What to inspect | Pass condition |
|---|---|---|
| Bright sky / snow | Panel and slot visibility | Glass remains visible without becoming opaque |
| Dark cave | Item icons and panel edge | Items and boundaries remain distinguishable |
| Busy terrain | Tooltip contrast | Tooltip text remains readable |
| Inventory open | Panel geometry and alignment | No shifted slots, clipped edges, or broken layout |
| Hovered slot | Hover/selection treatment | State is clear without a heavy solid fill |
| Long item name | Tooltip sizing | No clipping or overlap |
| Enchanted / damaged item | Metadata lines | All tooltip lines remain readable |
| GUI scale 2 | Nine-slice edges | No seams or distorted corners |
| GUI scale 3 | Nine-slice edges | No seams or distorted corners |
| GUI scale 4 | Nine-slice edges | No seams or distorted corners |

## 4. Acceptance criteria

- [ ] Vanilla inventory layout and interaction coordinates are preserved.
- [ ] Item icons, stack counts, and tooltip text are immediately legible.
- [ ] Main panel is substantially more transparent than a conventional opaque panel.
- [ ] Tooltip is denser than the inventory panel, but still translucent.
- [ ] Cyan, ice-blue, pearl, and lavender accents remain restrained.
- [ ] Nine-slice corners and borders scale cleanly.
- [ ] No missing-texture or resource-loading errors appear in the client log.
- [ ] Results are recorded with screenshots from the actual 1.21.10 client.

## 5. Transparency profiles

The alpha values in the design specifications are targets, not measured final values. Tune them after the first in-game pass.

| Profile | Intended use |
|---|---|
| Ultra | Default direction; maximum world visibility |
| Balanced | More contrast while retaining the glass look |
| Subtle | Stronger panel definition for readability |

A vanilla resource pack cannot provide a live opacity slider. Package the profiles as separate selectable variants unless a future mod integration is explicitly developed.

## 6. Evidence and release gate

For each test pass, record:

- Minecraft version and client environment.
- Resource-pack profile and GUI scale.
- Scene/background used.
- Pass/fail result and any issue found.
- Screenshot evidence.

Do not label the milestone release-ready until the technical checks and visual acceptance criteria have passed in-game.
