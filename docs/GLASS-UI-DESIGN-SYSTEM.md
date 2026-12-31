# Glass UI Design System

## Direction

**Crystal Liquid Glass** — an ultra-transparent, bright glass treatment inspired by the supplied visual reference. The interface should feel light, airy, and layered while preserving Minecraft's recognizable UI structure.

## Visual principles

- **Transparency:** prioritize very clear, translucent-looking surfaces; avoid opaque dark panels as the default.
- **Iridescence:** use restrained cyan, ice-blue, violet, and pearlescent reflections.
- **Edge:** thin, crisp borders with subtle chromatic highlights.
- **Highlight:** soft specular accents and controlled glow; avoid visual noise.
- **Depth:** create a layered glass impression with pixel-art value shifts and edge treatment.
- **Readability:** slots, item icons, labels, and tooltips must remain immediately legible over varied backgrounds.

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

These are starting tokens, not final locked colors. Contrast and pixel readability must be checked in-game.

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

A vanilla resource pack can provide pixel-art alpha transparency, gradients, highlights, and layered texture design. It cannot create true real-time background blur, physically accurate refraction, fluid motion, or a live opacity slider by itself. Those effects would require shader or mod support and must remain optional.

## Quality checks

- Test at GUI scales 2, 3, and 4.
- Check light and dark in-game backgrounds.
- Verify text and slot contrast at all three transparency variants.
- Confirm no unintended texture seams.
- Test on Minecraft Java 1.21.10.
