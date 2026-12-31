# Minecraft 1.21.10 GUI Asset Map

> Verified target: Minecraft Java Edition 1.21.10, resource pack format 69.
> Purpose: map the vanilla GUI assets before replacing them with GlassCraft artwork.

## Confirmed inventory assets

| Purpose | Resource path under `assets/minecraft/textures/gui/` |
|---|---|
| Player inventory screen background | `container/inventory.png` |
| Generic slot background | `sprites/container/slot.png` |
| Selected/highlighted slot behind layer | `sprites/container/slot_highlight_back.png` |
| Selected/highlighted slot front layer | `sprites/container/slot_highlight_front.png` |

The two highlighted-slot sprites use GUI nine-slice metadata in 1.21.10:
- scaling type: `nine_slice`
- logical width/height: 24 × 24
- border: 4 px

Keep the corresponding `.png.mcmeta` files beside replacement highlight textures so the vanilla scaling behavior is preserved.

## Tooltip assets

Minecraft introduced replaceable tooltip background and frame GUI sprites in the 1.21.2 line. Their identifiers are:
- `tooltip/background`
- `tooltip/frame`

Expected resource-pack paths:
- `sprites/tooltip/background.png`
- `sprites/tooltip/frame.png`

Before adding final replacements, compare the 1.21.10 vanilla files and their `.mcmeta` scaling definitions directly. Do not copy metadata from a different game version without checking it.

## Important correction

A standalone file named `sprites/container/slot.png` is the normal slot background. The selected-state treatment is not that file: it is rendered through the separate `slot_highlight_back` and `slot_highlight_front` sprites. GlassCraft should style all three deliberately.

## Implementation order

1. Preserve the existing vanilla geometry and nine-slice metadata.
2. Finalize the normal slot background.
3. Finalize the two selected-slot layers.
4. Finalize tooltip background and frame.
5. Validate inventory and tooltip together in Minecraft 1.21.10 at GUI scales 2, 3, and 4.

## Sources

- Mojang 1.21.2 release notes: tooltip background/frame and selected-slot sprite identifiers.
- MC Assets Explorer, Minecraft 1.21.10: `slot_highlight_front.png.mcmeta` and `slot_highlight_back.png.mcmeta`, both specifying 24 × 24 nine-slice scaling with a 4 px border.

This map is an implementation guide. It does not claim that the replacement textures have passed an in-game test.
