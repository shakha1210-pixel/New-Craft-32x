# GlassCraft UI — Visual Reference

> Reference: user-provided inventory concept image, reviewed 2026-12-31.
> Role: visual direction reference, not a claim that every depicted effect is supported by a vanilla resource pack.

## 1. Overall direction

The reference presents a Minecraft inventory interface built around translucent glass surfaces, fine luminous edges, clear item slots, and a tooltip that remains readable over a detailed world scene.

GlassCraft should interpret this as **Smooth Crystal Liquid Glass**:
- near-neutral pearl glass as the base;
- restrained ice-blue reflections;
- thin, clean borders;
- transparent centers that preserve the world and item artwork;
- clear hierarchy between inventory surface, slots, highlighted state, and tooltip.

Preserve vanilla GUI geometry, dimensions, alignment, slot hit areas, and nine-slice metadata. The reference is a visual guide, not a reason to change vanilla interaction geometry.

## 2. Reference observations

### Inventory panel
- Large translucent surface with a soft pearl edge.
- Background world remains visible through the panel.
- Corners are rounded and visually continuous.
- Internal inventory regions remain clearly separated without heavy opaque fills.

### Slot system
- Individual slots have fine, readable borders.
- Normal slots remain visually quiet.
- The active/highlighted slot is more prominent than normal slots.
- Item icons and stack counts remain the strongest content inside each slot.

### Tooltip
- Tooltip backing is denser than the main inventory panel.
- The edge is brighter and clearer than the surface.
- Item title, category, and technical identifier occupy distinct visual hierarchy levels.
- Tooltip text must remain readable over bright, dark, and visually busy scenes.

### Profile selector
The reference shows three named profiles:
- **Ultra** — most transparent and visually light.
- **Balanced** — intermediate surface and edge strength.
- **Subtle** — more visible surface and stronger separation.

These are separate selectable resource-pack variants in the vanilla implementation. A live opacity slider or in-game profile switcher is not provided by a standard resource pack alone.

## 3. Project palette

Use the approved low-chroma palette as the implementation baseline:

| Role | Color |
|---|---|
| Glass base | `#F2F8FA` |
| Cool pearl | `#EAF3F7` |
| Ice tint | `#D9EEF4` |
| Rim highlight | `#F8FDFF` |
| Shadow tint | `#718A9A` |
| Text primary | `#172B3A` |
| Text muted | `#526B7B` |

The reference contains brighter cyan highlights and saturated accent colors. Treat those as optional emphasis only; do not let them replace the restrained pearl/ice base palette or turn the interface into a neon design.

## 4. Vanilla resource-pack scope

The following can be approximated with static textures and supported GUI metadata:
- translucent inventory and tooltip surfaces;
- pearl/ice borders and static reflections;
- distinct normal and highlighted slot artwork where vanilla exposes the corresponding sprites;
- separate Ultra, Balanced, and Subtle pack variants.

The following effects are not fully delivered by a standard vanilla resource pack:
- live background blur;
- physically accurate refraction or dynamic glass distortion;
- animated liquid reflections;
- a live in-game opacity slider or profile switcher.

Do not imply that a static texture produces real blur, refraction, or animation. Reserve these effects for a separately scoped shader/mod implementation.

## 5. Implementation priorities

1. Keep the vanilla inventory layout and interaction geometry unchanged.
2. Finish the Ultra baseline first.
3. Validate item icon and stack-count legibility.
4. Validate tooltip contrast over bright, dark, and busy backgrounds.
5. Derive Balanced and Subtle from the same source artwork after Ultra passes.
6. Keep profile variants consistent in geometry and naming.
7. Test each Minecraft version independently before declaring compatibility.

## 6. Acceptance checklist

- [ ] Inventory panel remains translucent without losing its boundaries.
- [ ] Slot borders remain fine and readable at GUI scales 2, 3, and 4.
- [ ] Highlighted slots are distinguishable without overpowering item artwork.
- [ ] Tooltip text remains readable in bright, dark, and busy scenes.
- [ ] Pearl/ice accents remain restrained; no excessive neon glow.
- [ ] Vanilla geometry, padding, alignment, and hit areas are unchanged.
- [ ] Ultra, Balanced, and Subtle are packaged as selectable variants unless a mod provides runtime switching.
- [ ] Any shader/mod-only effect is documented separately and is not claimed as vanilla resource-pack functionality.
- [ ] Each supported Minecraft release has its own recorded compatibility and in-game validation.

## 7. Reference status

This document records design intent from the supplied concept image. It does not establish that the current textures match the reference or have passed in-game validation. Texture comparisons and client screenshots must be added after actual testing.
