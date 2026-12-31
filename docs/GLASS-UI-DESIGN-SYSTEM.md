# Glass UI Design System

## Direction

A restrained glassmorphism treatment that complements Minecraft rather than replacing its identity.

## Visual principles

- **Surface:** translucent-looking, layered pixel-art panels.
- **Edge:** thin, high-contrast borders for clear boundaries.
- **Highlight:** small, controlled specular accents; avoid noisy glow.
- **Depth:** use value contrast and pixel clusters rather than blur.
- **Readability:** slots, item icons, labels, and tooltips must remain immediately legible.

## Initial palette (draft)

| Token | Draft value | Use |
|---|---|---|
| Deep surface | `#111923` | Dark panel base |
| Mid surface | `#263746` | Secondary panel tone |
| Glass highlight | `#DCEAF2` | Top edge / reflection |
| Cool accent | `#8FC8E8` | Focus and selection |
| Text primary | `#F2F6F8` | Main labels |
| Text muted | `#AABAC5` | Secondary labels |

These are starting tokens, not final locked colors. Contrast and pixel readability must be checked in-game.

## GUI implementation order

1. Inventory and container panels
2. Slot states and selection highlight
3. Tooltip
4. Pause menu and settings
5. Main menu polish

## Technical boundary

A vanilla resource pack can provide pixel-art transparency, gradients, highlights, and layered texture design. It cannot create true real-time background blur, refraction, or fluid motion by itself. Those effects would require shader or mod support and must remain optional.

## Quality checks

- Test at GUI scales 2, 3, and 4.
- Check light and dark in-game backgrounds.
- Verify text and slot contrast.
- Confirm no unintended texture seams.
- Test on Minecraft Java 1.21.10.
