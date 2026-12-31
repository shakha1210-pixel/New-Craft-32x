# GlassCraft Validation Plan

> Minimum target: Minecraft Java Edition 1.21.10 and later
> Current baseline resource pack format: 69
> Status: ready for user-side in-game validation; no in-game test results have been recorded.

## 1. Validation scope

This checklist covers the current GlassCraft prototypes on `feature/glasscraft-tooltip-ui`:

- Inventory panel: `assets/minecraft/textures/gui/container/inventory.png`
- Slot sprite: `assets/minecraft/textures/gui/sprites/container/slot.png`
- Selected-slot layers: `assets/minecraft/textures/gui/sprites/container/slot_highlight_back.png` and `slot_highlight_front.png`
- Tooltip backing: `assets/minecraft/textures/gui/sprites/tooltip/background.png`
- Tooltip frame: `assets/minecraft/textures/gui/sprites/tooltip/frame.png`

This is a validation plan, not evidence that the assets have passed. GitHub integration does not prove that Minecraft loads an override or renders it correctly.

## 2. Compatibility test matrix

Minecraft 1.21.10 is the minimum baseline. Every later version selected for support must pass the same asset and rendering checks before it is listed as compatible.

| Minecraft Java | Resource pack format | Status |
|---|---:|---|
| 1.21.10 | 69 | Baseline; in-game validation pending |
| 1.21.11 | 75 | Compatibility test required |
| 26.x and later | Version-dependent | Test the exact release and format before claiming support |

For each tested release:
- [ ] Record the exact Minecraft version and resource-pack format (including minor format version if present).
- [ ] Compare every overridden path and metadata file with that release's client JAR.
- [ ] Check whether GUI sprites, nine-slice metadata, or rendering behavior changed.
- [ ] Confirm the pack loads and each override is actually applied.
- [ ] Run the visual matrix below.
- [ ] Record screenshots, client-log findings, and the tested commit.
- [ ] Expand `pack.mcmeta`'s `max_format` only after the intended continuous version range is validated.
- [ ] If paths differ, implement version-specific overlays or a compatibility branch rather than assuming the old path still works.

## 3. Before launching Minecraft

- [ ] Use a Minecraft Java Edition version listed in the compatibility test matrix.
- [ ] Confirm the pack metadata's declared minimum and maximum formats match the versions actually supported.
- [ ] Install the branch snapshot as a resource pack, keeping the normal folder structure (the folder containing `pack.mcmeta` is the pack root).
- [ ] Enable the pack and check that it appears without a compatibility warning.
- [ ] Compare every overridden asset path and its metadata with the exact client JAR for the version being tested.
- [ ] Check PNG dimensions, RGBA mode, alpha channel, and file integrity.
- [ ] Check each `.png.mcmeta` file against the matching vanilla sprite's nine-slice behavior.
- [ ] Keep a clean vanilla pack available for visual comparison.

## 4. Test sequence

Start with the Ultra v0.1 textures. Do not create or judge Balanced/Subtle variants until Ultra has passed.

1. Open a world and inspect the inventory against the vanilla baseline.
2. Check the panel and slots against a bright background (snow or bright sky).
3. Repeat against a dark background (cave or shaded terrain).
4. Inspect item icons, stack counts, slot boundaries, and selected/hovered states.
5. Hover an item with a long name and multiple metadata lines (for example enchantments and durability).
6. Repeat the tooltip checks over bright, dark, and visually busy backgrounds.
7. Repeat the relevant checks at GUI scales 2, 3, and 4.
8. Review the client log for missing texture, invalid metadata, or resource-loading errors.

## 5. Visual test matrix

| Test scene | Inspect | Pass condition |
|---|---|---|
| Bright sky / snow | Panel, slot and tooltip boundaries | Glass remains visible without obscuring the scene |
| Dark cave | Item icons, counts and edges | Icons and boundaries remain distinguishable |
| Busy terrain | Tooltip text and frame | All text remains readable |
| Inventory open | Panel geometry and alignment | No shifted slots, clipping or broken layout |
| Hovered / selected slot | State treatment | State is clear without a heavy solid fill |
| Long item name | Tooltip sizing | No clipping or overlap |
| Enchanted / damaged item | Metadata lines | Every line remains readable |
| GUI scale 2 | Nine-slice edges | Corners and borders remain clean |
| GUI scale 3 | Nine-slice edges | Corners and borders remain clean |
| GUI scale 4 | Nine-slice edges | Corners and borders remain clean |

## 6. Acceptance criteria

- [ ] Vanilla inventory layout, slot positions and interaction areas are preserved.
- [ ] Item icons, stack counts and tooltip text are immediately legible.
- [ ] Inventory panel remains substantially more transparent than a conventional opaque panel.
- [ ] Tooltip is denser than the inventory panel but still visibly translucent.
- [ ] Pearl and ice-blue accents remain restrained; no strong neon or distracting glow.
- [ ] Nine-slice corners and borders scale without seams or distortion.
- [ ] No missing-texture or resource-loading errors appear in the client log.
- [ ] Results are recorded with screenshots from the actual client version being tested.

## 7. Evidence log template

For each test run, record:

| Field | Record |
|---|---|
| Minecraft version | [exact version] |
| Resource pack format | [major.minor if applicable] |
| Pack revision / commit | [branch commit SHA] |
| Profile | Ultra v0.1 |
| GUI scale | 2 / 3 / 4 |
| Scene | Bright / dark / busy |
| Result | Pass / Fail |
| Notes | [issue or observation] |
| Screenshot | [file name or link] |

Do not mark a check as passed without testing it in the actual client. If a check fails, record the scene, GUI scale, and a screenshot before changing the texture.

## 8. Transparency profiles and release gate

The alpha values in the design specifications are targets, not final measured results. Tune them only after the first in-game pass. A vanilla resource pack cannot provide a live opacity slider; package separate selectable profiles if Ultra, Balanced and Subtle are all retained.

Do not label this milestone release-ready until the baseline checks and every version claimed as supported have passed asset-path checks, visual acceptance criteria, and client-log review.
