# Glass UI Design System

## Direction

**Crystal Liquid Glass** — a smooth, premium, translucent glass treatment inspired by the supplied visual reference. The interface should feel airy, polished, softly reflective, and layered while preserving Minecraft's recognizable UI structure.

The intended look is **not deliberately pixel-art styled**. Although Minecraft resource-pack textures are raster images, their visual treatment should favor smooth gradients, soft reflections, clean curves, and refined anti-aliased-looking edges rather than chunky pixel clusters or blocky highlights.

## Visual principles

- **Transparency:** prioritize clear, translucent-looking surfaces; avoid opaque dark panels as the default.
- **Smoothness:** use gradual tonal transitions and soft light falloff. Avoid visible stepped bands, harsh pixel clusters, and jagged decorative contours.
- **Iridescence:** use restrained cyan, ice-blue, violet, and pearlescent reflections.
- **Edge:** use thin, clean borders with subtle chromatic highlights and softly rounded visual transitions where compatible with vanilla geometry.
- **Highlight:** use broad, delicate specular accents and controlled glow; avoid noisy sparkles or excessive bloom.
- **Depth:** suggest layered glass through subtle gradients, edge reflections, and restrained inner shadows rather than pixel-art shading.
- **Readability:** slots, item icons, labels, and tooltips must remain immediately legible over varied backgrounds.
- **Vanilla geometry:** smooth the artwork, not the layout. Preserve vanilla GUI dimensions, alignment, slot hit areas, and required nine-slice behavior.

## Initial palette (draft)

| Token | Draft value | Use |
|---|---|---|
| Glass base | `#DDF5FA` | Very light translucent-looking panel base |
| Ice blue | `#A9DDF2` | Main cool reflection |
| Cyan highlight | `#B8FFF5` | Bright edge glints |
| Pearl | `#F3F7FF` | Soft specular highlights |
| Lavender shift | `#DCCEFF` | Subtle iridescent reflection |
| Text primary | `#172B3A` | Main labels on light glass |
| Text muted | `#526B7B` | Secondary labels |

These are starting tokens, not final locked colors. Contrast and visual smoothness must be checked at native resolution and in-game.

## Transparency configuration

- The default visual target is **Ultra** transparency.
- Plan three resource-pack variants: **Ultra**, **Balanced**, and **Subtle**.
- A true in-game opacity slider (0–100%) is a separate optional mod integration; a vanilla resource pack cannot expose a live adjustable setting or dynamically rewrite its textures.
- Keep text, item slots, selection states, and interactive boundaries readable at every supported transparency level.

## GUI implementation order

1. Inventory and container panels
2. Slot states and selection highlight
3. Tooltip
4. Pause menu and settings
5. Main menu polish

## Technical boundary

A vanilla resource pack can provide alpha transparency, smooth-looking gradients, highlights, and layered texture design within raster textures. It cannot create true real-time background blur, physically accurate refraction, fluid motion, or a live opacity slider by itself. Those effects would require shader or mod support and must remain optional.

## Quality checks

- Inspect native-size artwork for jagged edges, visible banding, and abrupt color transitions.
- Test at GUI scales 2, 3, and 4.
- Check light and dark in-game backgrounds.
- Verify text and slot contrast at all three transparency variants.
- Confirm no unintended texture seams.
- Test on Minecraft Java 1.21.10.
