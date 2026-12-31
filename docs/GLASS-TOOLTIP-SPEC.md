# Glass Tooltip — Ultra v0.1

> Status: implementation specification; not a game-ready texture.
> Target: Minecraft Java Edition 1.21.10.
> Parent milestone: Glass Inventory v0.1.

## Design goal

Create a compact tooltip backing that feels like a thin, ultra-clear glass sheet while keeping item names and metadata readable over both bright and dark world backgrounds.

## Visual specification

- Use a cool, near-neutral glass tint rather than a saturated blue fill.
- Keep the center substantially more transparent than the perimeter.
- Use a restrained pearl-white outer rim and a very thin cyan/lavender reflection on selected edge pixels.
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

## Implementation gate

Before exporting a replacement PNG, inspect the exact Minecraft 1.21.10 client JAR assets and identify the tooltip background sprite identifier, dimensions, and any nine-slice metadata. Do not assume a guessed path such as `textures/gui/sprites/tooltip/background.png` is valid.

## Acceptance checks

1. Tooltip geometry and padding remain vanilla-compatible.
2. Background alpha is visibly lower than a conventional opaque tooltip.
3. Item name and all metadata remain readable over bright and dark scenes.
4. Edge reflections are subtle and do not compete with item icons.
5. GUI scales 2, 3, and 4 are checked in-game.

## Next step

Confirm the exact 1.21.10 tooltip sprite identifiers and dimensions, then export the Ultra texture and derive Balanced and Subtle from the same source artwork.
