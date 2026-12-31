# Glass Tooltip — Ultra v0.1

> Status: Ultra v0.1 texture prototype implemented; in-game behavior and readability are not yet validated.
> Minimum target: Minecraft Java Edition 1.21.10 and later, subject to per-version validation.
> Current baseline resource pack format: 69.
> Parent milestone: Glass Inventory v0.1.

## Design goal

Create a compact tooltip backing that feels like a thin, ultra-clear glass sheet while keeping item names and metadata readable over both bright and dark world backgrounds.

## Visual specification

- Background: near-neutral cool pearl (`#F2F8FA`) with alpha 72/255 (approximately 28%); preserve the original 100×100 rounded silhouette.
- Frame: retain the original 100×100 contour geometry and alpha profile; recolor the former violet/cyan accents into a restrained pearl/ice family.
- Maximum frame alpha is 130/255 (approximately 51%), within the Ultra edge target.
- Avoid a large glow, heavy drop shadow, or opaque gradient.
- Preserve the vanilla tooltip padding, corner treatment, and text layout.
- Tooltip backing must be denser than the main inventory panel, but remain visibly translucent.

## Alpha targets

| Profile | Tooltip surface alpha target | Edge alpha target |
|---|---:|---:|
| Ultra | 22–30% | 45–65% |
| Balanced | 30–38% | 55–72% |
| Subtle | 42–52% | 65–82% |

These are design targets, not guaranteed perceived opacity. Validate against light sky, dark terrain, and busy scenes in-game.

## Contrast and readability

- Do not recolor vanilla tooltip text as part of this asset unless the target version exposes a dedicated text style.
- Prefer a slightly darker neutral glass tint behind light text if the vanilla tooltip text remains light.
- Verify item name, enchantment lines, durability information, and long modded item names.
- Reject any variant where the backing makes text hard to read.

## Version compatibility

The current texture implementation uses the baseline asset paths and metadata for resource pack format 69. Do not assume that a later Minecraft release uses identical paths or rendering behavior. For every later release claimed as supported:

1. Compare the tooltip background/frame paths with that release's client JAR.
2. Verify the matching nine-slice metadata schema and behavior.
3. Confirm the background and frame render in-game.
4. Recheck tooltip text contrast and GUI scales 2, 3, and 4.
5. Record the exact version, format, commit, and screenshots in the GlassCraft validation plan.

If a later release changes the relevant assets, use a version-specific overlay or compatibility branch as appropriate.

## Implementation gate

Prototype v0.1 replaces the existing repository files at `assets/minecraft/textures/gui/sprites/tooltip/background.png` and `assets/minecraft/textures/gui/sprites/tooltip/frame.png`. Both remain 100×100 RGBA. Their existing `.png.mcmeta` files were preserved unchanged (background border 9; frame border 10 with `stretch_inner: true`). The exact paths and rendering behavior still require confirmation against the target client JAR and in-game testing.

## Acceptance checks

1. Tooltip geometry and padding remain vanilla-compatible.
2. Background alpha is visibly lower than a conventional opaque tooltip.
3. Item name and all metadata remain readable over bright and dark scenes.
4. Edge reflections are subtle and do not compete with item icons.
5. GUI scales 2, 3, and 4 are checked in-game.
6. Each Minecraft version listed as supported passes its own asset-path and rendering checks.

## Prototype status (2026-12-31)

- [x] Replace the dark purple-black background fill with a translucent cool-pearl surface.
- [x] Recolor the frame accents to a low-chroma pearl/ice palette while preserving the existing contour geometry.
- [x] Preserve both nine-slice metadata files unchanged.
- [ ] Confirm exact asset loading and tooltip behavior in Minecraft Java Edition 1.21.10.
- [ ] Review text contrast over bright, dark, and busy backgrounds at GUI scales 2, 3, and 4.
- [ ] Verify the same implementation on later Minecraft versions before declaring them compatible.

## Next step

Validate Ultra v0.1 in Minecraft Java Edition 1.21.10. Then check the next intended Minecraft release for asset-path, metadata, and rendering changes. Only after the Ultra texture passes readability checks should Balanced and Subtle variants be derived from the same source artwork.
