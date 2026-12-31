# Glass UI Design System

## Direction

**Crystal Liquid Glass** — a smooth, premium, translucent glass treatment guided by the supplied visual references. The interface should feel airy, polished, softly reflective, and layered while preserving Minecraft's recognizable UI structure.

The first reference is the primary material reference: very transparent, pale glass with a thin luminous rim and soft edge shading. The second reference is a secondary reference for layered panes and subtle depth only. Its saturated purple/cyan background colors must not be copied into the resource-pack UI.

The intended look is **not deliberately pixel-art styled**. Although Minecraft resource-pack textures are raster images, their visual treatment should favor smooth gradients, soft reflections, clean contours, and refined edges rather than chunky pixel clusters or blocky highlights.

## Reference-derived visual rules

- **Transparency first:** the world and underlying interface should remain clearly visible through panels. The glass fill must be restrained, not a milky opaque overlay.
- **Low chroma:** use near-neutral pearl, cool white, and a faint ice-blue tint. Saturated cyan, violet, and blue are accents only, never broad panel fills.
- **Thin luminous rim:** use a narrow soft-white edge highlight with a restrained cool tint. Avoid thick neon outlines.
- **Soft edge depth:** a delicate inner edge shade and very subtle outer shadow may suggest glass thickness. Avoid heavy drop shadows.
- **Quiet reflections:** use one or two broad, low-opacity reflection gradients. Avoid strong colorful streaks, sparkle noise, and excessive bloom.
- **No background imitation:** do not reproduce the references' colorful full-bleed gradients as texture backgrounds. The game world provides the background.
- **Minecraft geometry remains authoritative:** reference shapes are material inspiration only. Do not copy their rounded pill, circle, or card geometry into slots or panels where it conflicts with vanilla GUI dimensions.

## Visual principles

- **Transparency:** prioritize clear, translucent-looking surfaces; avoid opaque dark panels as the default.
- **Smoothness:** use gradual tonal transitions and soft light falloff. Avoid visible stepped bands, harsh pixel clusters, and jagged decorative contours.
- **Iridescence:** use restrained cyan, ice-blue, and pearlescent reflections. Violet should be nearly imperceptible and used only as a tiny environmental color shift when needed.
- **Edge:** use thin, clean borders with subtle chromatic highlights and softly rounded visual transitions only where compatible with vanilla geometry.
- **Highlight:** use broad, delicate specular accents and controlled glow; avoid noisy sparkles or excessive bloom.
- **Depth:** suggest layered glass through subtle gradients, edge reflections, and restrained inner shadows rather than pixel-art shading.
- **Readability:** slots, item icons, labels, and tooltips must remain immediately legible over varied backgrounds.
- **Vanilla geometry:** smooth the artwork, not the layout. Preserve vanilla GUI dimensions, alignment, slot hit areas, and required nine-slice behavior.

## Initial palette (revised draft)

| Token | Draft value | Use |
|---|---|---|
| Glass base | `#F2F8FA` | Near-neutral, lightly tinted glass surface |
| Cool pearl | `#EAF3F7` | Very soft cool reflection |
| Ice tint | `#D9EEF4` | Restrained blue-cyan shift |
| Rim highlight | `#F8FDFF` | Thin soft-white edge highlight |
| Shadow tint | `#718A9A` | Low-opacity cool edge depth |
| Text primary | `#172B3A` | Main labels on light glass |
| Text muted | `#526B7B` | Secondary labels |

These are starting color tokens, not final locked colors. The reference's saturated violet/cyan hues are intentionally excluded from the main palette. Alpha values and contrast must be checked at native resolution and in-game; hex colors alone do not define transparency.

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
- Confirm the glass remains visibly transparent rather than becoming a pale opaque fill.
- Check that broad areas remain low-saturation; no large cyan/violet color wash.
- Test at GUI scales 2, 3, and 4.
- Check light and dark in-game backgrounds.
- Verify text and slot contrast at all three transparency variants.
- Confirm no unintended texture seams.
- Test on Minecraft Java 1.21.10.
