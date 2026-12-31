# New-Craft 32x

A Minecraft Java Edition Vanilla+ resource pack focused on refined 32x textures and a modern, glass-inspired interface.

## Project direction

**GlassCraft UI** is the first development milestone:
- Glassmorphism-inspired GUI surfaces
- Subtle highlights, borders, and depth
- Clear, readable inventory and menu layouts
- Vanilla-compatible visual language

The pack keeps Minecraft's familiar atmosphere while introducing a cohesive visual system.

## Target compatibility

**Minimum target: Minecraft Java Edition 1.21.10.** The project aims to support 1.21.10 and later Java Edition releases.

| Minecraft Java | Resource pack format | Compatibility status |
|---|---:|---|
| 1.21.10 | 69 | Baseline target; validation pending |
| 1.21.11 | 75 | Compatibility validation required |
| 26.x and later | Version-dependent | Validate each format and asset change before claiming support |

The pack metadata currently declares format 69 only. This is intentional until newer releases have been checked: widening the declared format range does not make changed asset paths or rendering behavior compatible. The compatibility range will be expanded as versions are tested, and version-specific assets will use overlays or maintained branches when necessary. Minecraft 1.21.9 introduced `min_format` and `max_format` for modern resource packs; the old `supported_formats` field is not used for packs targeting format 69 and newer. See the [Minecraft 1.21.9 technical changes](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-9).

## Development principles

1. Build and validate the GUI design system first.
2. Preserve Minecraft's visual identity and usability.
3. Keep textures crisp at the intended 32x scale.
4. Prefer lightweight, vanilla resource-pack features.
5. Document any feature that requires shaders or mods.
6. Treat 1.21.10 as the minimum baseline and verify later releases before declaring them supported.

## Current milestone

**Foundation:** metadata, project structure, and GUI design specifications.

Screenshots and in-game previews will be added after the first GUI assets are implemented.
