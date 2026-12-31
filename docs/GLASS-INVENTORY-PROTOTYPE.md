# Glass Inventory Prototype

> Status: Design specification; game-ready textures are not yet implemented.
> Target: Minecraft Java Edition 1.21.10 (resource pack format 69)
> Visual direction: Crystal Liquid Glass

## Goal

Restyle the vanilla inventory as an ultra-clear, pearlescent glass interface while preserving the familiar Minecraft layout, item positions, and interaction areas.

## Visual treatment

- Main inventory surface: very low-opacity icy glass with a broad, clear center.
- Panel perimeter: thin cool-white rim with restrained cyan and lavender edge reflections.
- Inner edge: a subtle second line to suggest glass thickness.
- Slot wells: nearly transparent, slightly darker than the panel only where needed for item separation.
- Selected slot: crisp cyan-white rim and restrained glow; never a solid opaque fill.
- Tooltip: a denser frosted-glass surface than the main panel to preserve text contrast.
- Text: dark blue-grey for light glass surfaces, with clear hierarchy between primary and secondary labels.

## Draft palette

| Token | Hex | Purpose |
|---|---|---|
| glass-base | #DDF5FA | Light glass tint |
| ice-blue | #A9DDF2 | Main cool reflection |
| cyan-highlight | #B8FFF5 | Edge glints |
| pearl | #F3F7FF | Specular highlights |
| lavender-shift | #DCCEFF | Subtle iridescence |
| text-primary | #172B3A | Main labels on light glass |
| text-muted | #526B7B | Secondary labels |

## Transparency profiles

The default pack target is **Ultra**. The three planned profiles keep the same geometry and differ only in surface alpha and edge intensity.

| Profile | Main panel alpha target | Tooltip alpha target | Intent |
|---|---:|---:|---|
| Ultra | 10–16% | 22–30% | Maximum world visibility |
| Balanced | 18–26% | 30–38% | More reliable contrast |
| Subtle | 30–40% | 42–52% | Stronger panel definition |

These are starting targets, not measured final values. Validate them in-game against bright skies, dark caves, and visually busy scenes.

### Opacity control limitation

A vanilla resource pack cannot add a live in-game opacity slider or rewrite its own textures dynamically. The three profiles will be separate selectable pack variants where packaging permits. A real 0–100% slider is an optional future mod integration and must not be presented as vanilla functionality.

## Inventory composition

1. Preserve vanilla layout, slot coordinates, and hit areas.
2. Apply the glass surface to the inventory panel.
3. Keep slot wells more transparent than the panel.
4. Use a clear edge highlight for hovered and selected slots.
5. Give tooltips a denser translucent backing for legibility.
6. Avoid large opaque gradients, heavy shadows, or decoration behind item icons.

## Technical implementation notes

- Minecraft 1.20.2+ uses individual GUI sprites for many GUI elements; override only the necessary assets.
- Container screen backgrounds remain under the GUI container texture directory.
- Verify the exact 1.21.10 asset identifiers and dimensions from the target version before exporting replacement textures.
- Preserve vanilla texture geometry and scaling metadata.
- Create Ultra first, then derive Balanced and Subtle from the same editable source artwork.
- True real-time blur, physical refraction, and fluid motion require shader/mod support; a vanilla pack can only approximate these with static pixel-art transparency and highlights.

## Acceptance checks

- Item icons and stack counts remain easy to distinguish.
- Slot boundaries remain visible over light and dark scenes.
- The main panel feels transparent rather than like an opaque slab.
- Iridescence is concentrated at edges and small reflection areas.
- Tooltip text remains readable without relying on background blur.
- Test at GUI scales 2, 3, and 4 in Minecraft Java 1.21.10.

## Milestone: Glass Inventory v0.1

Deliverables:
- Main inventory panel treatment.
- Slot background and selected-state treatment.
- Tooltip background treatment.
- Ultra, Balanced, and Subtle variants, or a documented packaging limitation.

This document is a design and implementation specification, not a claim that the in-game texture prototype is complete.
