# Minecraft GUI Asset Map — 1.21.10 Baseline

> Baseline reference: Minecraft Java Edition 1.21.10, resource pack format 69.
> Compatibility target: 1.21.10 and later releases, subject to per-version validation.
> Purpose: map the vanilla GUI assets before replacing them with GlassCraft artwork.

## Confirmed baseline inventory assets

The paths below are the 1.21.10 baseline. Re-check each path against the client JAR of every later release before claiming compatibility.

| Purpose | Resource path under `assets/minecraft/textures/gui/` |
|---|---|
| Player inventory screen background | `container/inventory.png` |
| Generic slot background | `sprites/container/slot.png` |
| Selected/highlighted slot behind layer | `sprites/container/slot_highlight_back.png` |
| Selected/highlighted slot front layer | `sprites/container/slot_highlight_front.png` |

The two highlighted-slot sprites use GUI nine-slice metadata in the 1.21.10 baseline:
- scaling type: `nine_slice`
- logical width/height: 24 × 24
- border: 4 px

Keep the corresponding `.png.mcmeta` files beside replacement highlight textures so the baseline vanilla scaling behavior is preserved. Verify the schema and behavior again for each later target release.

## Tooltip assets

Minecraft introduced replaceable tooltip background and frame GUI sprites in the 1.21.2 line. The 1.21.10 baseline identifiers are:
- `tooltip/background`
- `tooltip/frame`

Expected baseline resource-pack paths:
- `sprites/tooltip/background.png`
- `sprites/tooltip/frame.png`

Before adding or updating replacements for a release, compare that release's vanilla files and their `.mcmeta` scaling definitions directly. Do not copy metadata from another game version without checking it.

## Important correction

A standalone file named `sprites/container/slot.png` is the normal slot background. The selected-state treatment is not that file: it is rendered through the separate `slot_highlight_back` and `slot_highlight_front` sprites. GlassCraft should style all three deliberately.

## Version compatibility policy

- Minecraft Java Edition 1.21.10 (format 69) is the current implementation baseline.
- Later releases are compatibility targets, not verified support, until their client JAR paths, metadata, and in-game rendering have been checked.
- Do not widen `max_format` merely because a later pack format exists.
- If paths or rendering behavior diverge, use a version-specific overlay or a maintained compatibility branch.
- Record exact release, resource pack format, inspected paths, metadata differences, test results, and commit in the validation plan.

## Implementation order

1. Preserve the baseline vanilla geometry and nine-slice metadata.
2. Finalize the normal slot background.
3. Finalize the two selected-slot layers.
4. Finalize tooltip background and frame.
5. Validate inventory and tooltip together in Minecraft 1.21.10 at GUI scales 2, 3, and 4.
6. Repeat asset-path, metadata, and in-game checks for each later release before listing it as supported.

## Sources

- Mojang 1.21.2 release notes: tooltip background/frame and selected-slot sprite identifiers.
- MC Assets Explorer, Minecraft 1.21.10: `slot_highlight_front.png.mcmeta` and `slot_highlight_back.png.mcmeta`, both specifying 24 × 24 nine-slice scaling with a 4 px border.

This map is an implementation guide for the 1.21.10 baseline. It does not claim that replacement textures have passed an in-game test or that later releases are already compatible.
