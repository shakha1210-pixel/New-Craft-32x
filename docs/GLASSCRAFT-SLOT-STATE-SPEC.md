# GlassCraft Slot State Specification

> Target: Minecraft Java Edition 1.21.10
> Resource pack format: 69
> Status: design and implementation specification; in-game state behavior is not yet verified.

## 1. Scope

This document defines the three slot-related texture assets used by the GlassCraft inventory UI. It deliberately distinguishes the vanilla asset identifiers from the exact interaction state that triggers them. Do not assume that a sprite named "highlight" is a dedicated mouse-hover asset without confirming the 1.21.10 client behavior.

The visual direction is **smooth Crystal Liquid Glass**, not intentionally pixel-art styled. Texture files remain raster assets, but their artwork should use gradual gradients, soft reflections, and clean contours rather than chunky pixel clusters.

## 2. Asset responsibilities

| Asset | Responsibility | Design direction |
|---|---|---|
| `sprites/container/slot.png` | Normal slot background | Very transparent glass, subtle smooth cyan/pearl edge, minimal interior tint |
| `sprites/container/slot_highlight_back.png` | Back layer of vanilla highlighted slot | Very restrained cool halo and barely tinted glass field; keep the center visually quiet |
| `sprites/container/slot_highlight_front.png` | Front layer of vanilla highlighted slot | Fine pearl-white contour with a subtle cool reflection; transparent center |

The highlight layers are separate from the normal slot sprite. Keep all three intentionally coordinated rather than baking the highlighted treatment into `slot.png`.

## 3. Visual hierarchy

### Normal slot

- Preserve the vanilla slot dimensions and alignment.
- Keep the center visually quiet so item artwork and stack counts remain clear.
- Use smooth, gradual edge reflections in ice blue, pearl, and restrained lavender.
- Avoid chunky pixel clusters, hard stepped gradients, noisy texture grain, and heavy opaque fills.
- Keep the border visually fine and controlled.

### Highlighted slot

- The back layer should provide the softest part of the effect: a smooth, restrained halo and barely tinted glass field, not a solid panel.
- The front layer should define the boundary with a thin, clean pearl contour and only a restrained cool reflection.
- Keep the center transparent.
- The highlighted state must be clearly distinguishable from the normal slot without overpowering item icons.
- Avoid sharp blocky glow shapes or excessive decorative sparkles.

### Hover versus selected/focused behavior

- Do not add a guessed third "hover" texture: the confirmed 1.21.10 asset map identifies the normal slot plus the two highlighted-slot layers.
- First inspect the client behavior to establish when the highlighted pair is rendered (mouse hover, keyboard focus, selected slot, or another slot state).
- If separate hover and selected states are required, identify the actual vanilla rendering hook or a supported mod integration before inventing resource paths.

## 4. Scaling and technical constraints

- Preserve the two highlighted sprites' 24 × 24 logical dimensions.
- Preserve their nine-slice metadata: border 4 px.
- Do not add nine-slice metadata to the normal slot unless the exact vanilla 1.21.10 asset defines it.
- Preserve transparent RGBA pixels and avoid unintended opaque pixels in the center.
- Preserve vanilla slot geometry and interaction hit areas.
- Smooth gradients must not introduce visible banding or seams after nine-slice scaling.

## 5. Prototype status (2026-12-31)\n\n- Normal slot prototype v0.3: 18 × 18 RGBA; near-transparent cool fill, restrained pearl contour, and subtle cool reflection.\n- Highlight back prototype: 24 × 24 RGBA; low-opacity cool halo and a very lightly tinted center.\n- Highlight front prototype: 24 × 24 RGBA; thin pearl contour and restrained cool reflection.\n- Both highlight sprites retain nine-slice metadata with a 24 × 24 logical size and border 4.\n- These are texture prototypes only. Their combined rendering, nine-slice scaling, and triggering client states have not been verified in Minecraft 1.21.10.\n\n## 6. Validation checklist

- [ ] Inspect normal slot at GUI scales 2, 3, and 4.
- [ ] Review gradients and contours at native size for smoothness and unwanted pixel-stepping.
- [ ] Confirm when the highlighted back/front pair appears in the 1.21.10 client.
- [ ] Check bright, dark, and visually busy backgrounds.
- [ ] Confirm item icons, stack counts, and slot boundaries remain legible.
- [ ] Confirm nine-slice corners remain clean with no seams.
- [ ] Record actual in-game screenshots before claiming visual validation.
- [ ] Only add a distinct hover treatment if the client behavior or a supported mod path is confirmed.

## 7. Acceptance criteria

- Normal and highlighted states are visually related but immediately distinguishable.
- The visual language feels smooth, translucent, and refined rather than deliberately pixel-art styled.
- Highlight layers do not obscure item artwork or stack counts.
- No slot geometry or click-area changes are introduced.
- No missing texture or resource-loading warnings occur.
- Any separate hover/selected distinction is based on verified client behavior, not naming assumptions.
