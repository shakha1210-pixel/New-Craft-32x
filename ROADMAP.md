# GlassCraft Project Roadmap

> **Project:** New-Craft 32x / GlassCraft  
> **Minimum target:** Minecraft Java Edition 1.21.10+  
> **Current baseline format:** 69  
> **Roadmap baseline:** 2026-12-31  
> **Target release deadline:** 2027-01-21  
> **Status:** In progress

## 1. Project goal

Build a polished Crystal Liquid Glass interface for Minecraft Java Edition 1.21.10 and later, preserving vanilla GUI geometry, slot hit areas, text readability, and nine-slice behavior.

Minecraft 1.21.10 is the minimum implementation and validation baseline, not the maximum supported version. Every later release must be checked for resource-pack format changes, asset path changes, metadata behavior, and rendering differences before it is marked compatible. Use version-specific overlays or maintained compatibility branches when a later release changes assets.

The first release focuses on inventory panels, item slots, highlighted-slot layers, and tooltips. The resource pack must not claim runtime features that vanilla resource packs cannot provide.

## 2. Compatibility policy

- Minimum supported game version: Java Edition 1.21.10.
- Current verified format baseline: resource pack format 69.
- Do not claim later versions as supported until their client JAR paths, relevant metadata, and in-game rendering have been checked.
- Expand `pack.mcmeta`'s `max_format` only to a range that the project has actually validated. A broad metadata range alone does not guarantee asset compatibility.
- If a later version changes GUI asset paths or behavior, keep shared assets in the common pack and place version-specific files in supported overlays, or maintain a separate compatibility branch if overlays are unsuitable.
- Record each tested game version, resource-pack format (including minor version where applicable), commit, and result in the validation matrix.

| Minecraft Java | Resource pack format | Project status |
|---|---:|---|
| 1.21.10 | 69 | Baseline target; validation pending |
| 1.21.11 | 75 | Compatibility validation required |
| 26.x and later | Version-dependent | Not claimed until individually checked |

## 3. Milestones and schedule

| ID | Milestone | Planned dates | Deliverable |
|---|---|---|---|
| M1 | Repository and asset audit | Dec 31, 2026 – Jan 2, 2027 | Verified baseline and asset inventory |
| M2 | Slot states | Jan 3 – Jan 5, 2027 | Refined normal, highlight-back, and highlight-front textures |
| M3 | Inventory UI | Jan 6 – Jan 9, 2027 | Inventory panel prototype |
| M4 | Tooltip UI | Jan 10 – Jan 12, 2027 | Tooltip background and frame prototype |
| M5 | Transparency variants | Jan 13 – Jan 15, 2027 | Ultra, Balanced, and Subtle variants or documented implementation decision |
| M6 | Validation | Jan 16 – Jan 19, 2027 | Baseline and later-version compatibility results with screenshots |
| M7 | Release preparation | Jan 20 – Jan 21, 2027 | Final documentation, audit, and release candidate |

Dates are planning targets. If a blocker or failed validation appears, update the schedule rather than marking incomplete work as done.

## 4. Work breakdown

### M1 — Repository and asset audit
- [x] Review current main branch and active feature branch.
- [ ] Inventory all GUI texture files and metadata.
- [ ] Verify image dimensions, color mode, and alpha channels.
- [ ] Check nine-slice metadata against the target version.
- [ ] Record known gaps and avoid assumptions about unverified in-game behavior.

**Initial audit findings (2026-12-31):**
- Confirmed dimensions: normal slot 18×18; highlight back/front 24×24; inventory 176×166; tooltip background/frame 100×100.
- Tooltip background metadata: nine-slice 100×100, border 9.
- Tooltip frame metadata: nine-slice 100×100, border 10, inner stretch enabled.
- Both highlight metadata files: nine-slice 24×24, border 4.
- Pixel-level alpha/color review is partial. The normal slot and highlight-front were visually inspected; highlight-back still needs an independent integrity/visual check.
- No in-game behavior or scaling has been validated yet.

**Acceptance criteria:** The current asset baseline is documented, and every planned texture change has a known target path and expected dimensions.

### M2 — Slot states
- [ ] Inspect the normal slot texture.
- [ ] Refine its glass center and subtle edge treatment using smooth gradients and clean contours (not chunky pixel-art styling).
- [ ] Refine the highlighted-slot back layer.
- [ ] Refine the highlighted-slot front contour.
- [ ] Compare all three layers together at intended GUI scales, checking for banding, jagged edges, and seams.
- [ ] Preserve the existing vanilla geometry and nine-slice requirements.
- [ ] Record any behavior that still requires in-game confirmation.

**Prototype v0.3 (2026-12-31):**
- Added an initial 18×18 RGBA normal-slot texture at `assets/minecraft/textures/gui/sprites/container/slot.png`.
- The prototype uses a near-transparent cool glass fill, a restrained pearl contour, and a very subtle cool edge reflection.
- It is a visual starting point only. Layer composition, scaling, and in-game appearance have not been validated.
- The 24×24 highlight layers remain unchanged pending their independent audit.

**Acceptance criteria:** Slot layers form a consistent visual family, preserve readability, and do not introduce seams or geometry changes.

### M3 — Inventory UI
- [ ] Review the inventory prototype and target vanilla GUI assets.
- [x] Create the first ultra-clear panel texture prototype at the existing 176×166 dimensions.
- [ ] Review panel transparency and edge highlights at native size and in-game.
- [ ] Keep item icons, counts, labels, and controls readable.
- [ ] Check that panel artwork does not interfere with slot alignment.
- [ ] Document the final texture dimensions and intended rendering behavior.

**Acceptance criteria:** Inventory panel styling is visually consistent with the slot system and retains vanilla layout geometry.

### M4 — Tooltip UI
- [ ] Review tooltip background and frame assets.
- [x] Create the Ultra v0.1 translucent background and pearl/ice frame prototypes.
- [ ] Tune background opacity and border treatment after in-game review.
- [ ] Preserve nine-slice scaling behavior.
- [ ] Check text contrast and readability.
- [ ] Review tooltip appearance alongside the inventory panel.

**Acceptance criteria:** Tooltip styling matches the GlassCraft visual language and remains readable across supported scaling.

### M5 — Transparency variants
- [ ] Define Ultra opacity targets.
- [ ] Define Balanced opacity targets.
- [ ] Define Subtle opacity targets.
- [ ] Choose a maintainable packaging structure for the variants.
- [ ] Document installation and switching instructions.

**Acceptance criteria:** Each variant has a clear, documented visual distinction. Do not describe these as a live in-game slider: vanilla resource packs cannot add a runtime opacity control.

### M6 — Validation
- [ ] Install the pack in Minecraft Java Edition 1.21.10 (minimum baseline).
- [ ] Confirm the pack loads without relevant warnings.
- [ ] Inspect inventory and tooltip at GUI scales 2, 3, and 4 where available.
- [ ] Check bright, dark, and visually busy backgrounds.
- [ ] Check item icons, stack counts, and text readability.
- [ ] Check highlighted-slot behavior in the actual client.
- [ ] Capture screenshots and record defects.
- [ ] Repeat compatibility checks on each later Minecraft release selected for support.
- [ ] Expand the declared `max_format` only after the corresponding version range passes compatibility checks.
- [ ] Fix release-blocking defects and repeat affected checks.

**Acceptance criteria:** Validation results are recorded with evidence. No in-game test is considered passed until it has actually been performed.

### M7 — Release preparation
- [ ] Review README and all design/technical documentation.
- [ ] Verify pack metadata and declared compatibility range.
- [ ] Check repository for temporary or duplicate assets.
- [ ] Confirm variant packaging and installation instructions.
- [ ] Prepare release notes and a release candidate.
- [ ] Complete final repository and visual review.

**Acceptance criteria:** The release candidate is documented, version-targeted, and has no known unresolved release-blocking issues.

## 5. Visual finish and transparency design targets

The approved visual direction is Smooth Crystal Liquid Glass: very transparent, nearly neutral glass with fine pearl-white edges and restrained reflections. The reference images guide material and lighting only; Minecraft's vanilla square slot geometry must remain intact.

Use color sparingly. Avoid strong purple/cyan gradients, saturated fills, thick neon outlines, heavy outer glow, chunky pixel clusters, harsh stepped shading, and noisy highlights. Preserve readability and the transparency of the game scene behind the UI.

These are starting design tokens, not measured final values. Tune them through visual review and in-game validation.

| Element | Starting target |
|---|---|
| Glass fill | Near-transparent cool pearl, approximately 5–10% alpha |
| Edge contour | Fine pearl-white, approximately 30–50% alpha |
| Edge reflection | Restrained cool tint, approximately 20–35% alpha |
| Outer glow | None or barely perceptible |

Palette reference:
- Glass base: `#F2F8FA`
- Pearl reflection: `#EAF3F7`
- Ice tint: `#D9EEF4`
- Contour: `#F8FDFF`
- Muted shadow: `#718A9A`

## 6. Git workflow

- Keep each milestone or coherent task on a focused feature branch.
- Use small, descriptive commits.
- Update this roadmap when a task changes state or a date moves.
- Review branch diffs before opening a pull request.
- Merge only after the relevant review and checks are complete.
- Do not mark in-game validation complete based solely on texture inspection or metadata checks.

Suggested branch sequence:
- `feature/glasscraft-slot-states` — current slot-state work
- `feature/glasscraft-inventory-ui`
- `feature/glasscraft-tooltip-ui`
- `feature/glasscraft-variants`
- `docs/glasscraft-release-prep`

## 7. Known limitations and risks

- Vanilla resource packs cannot add a live opacity slider. Separate pack variants are the planned resource-pack-only approach.
- True dynamic blur, refraction, and fluid animation require shader or mod support; static textures can only approximate these effects.
- The exact runtime meaning of highlighted-slot layers must be confirmed in Minecraft 1.21.10 before describing them as hover or selected states.
- Visual inspection of PNG files does not replace in-game validation.
- Later Minecraft releases may change resource-pack formats, asset paths, metadata, or rendering. A format-range declaration is not proof of functional compatibility.

## 8. Progress log

| Date | Update | Result |
|---|---|---|
| 2026-12-31 | Roadmap approved; initial asset dimensions and metadata inspected; smooth Crystal Liquid Glass direction clarified and documented. | M1 in progress; remaining asset audit items open |
| 2026-12-31 | Created the first 18×18 normal-slot glass prototype (v0.3) with a restrained pearl contour and near-transparent fill. | Initial M2 artwork started; highlight layers and in-game validation remain open |
| 2026-12-31 | Aligned the inventory prototype specification with the approved low-chroma, high-transparency Crystal Liquid Glass direction. | Inventory design spec updated; panel texture implementation and in-game validation remain open |
| 2026-12-31 | Replaced the inventory panel artwork with the first 176×166 RGBA ultra-clear glass prototype. The original bright cyan opaque-looking fill was reduced to a near-neutral translucent surface with a restrained pearl rim. | Inventory texture v0.1 committed; visual review at native size and in-game validation remain open |
| 2026-12-31 | Created tooltip Ultra v0.1: 100×100 cool-pearl background at alpha 72/255 and a recolored pearl/ice frame with maximum alpha 130/255. Existing nine-slice metadata was preserved. | Tooltip texture prototypes committed; client-JAR path confirmation and in-game readability/scaling checks remain open |
| 2026-12-31 | Clarified the project target as Minecraft Java Edition 1.21.10 and later. Added a compatibility policy: validate each later format and asset change before expanding the declared format range. | Forward-compatibility policy documented; newer-version checks remain pending |

## 9. Current next action

Validate tooltip Ultra v0.1 in Minecraft Java Edition 1.21.10, checking text readability over bright, dark, and busy backgrounds at GUI scales 2, 3, and 4. Then run the same asset-path and rendering audit on the next supported game release before widening `max_format`. Do not create Balanced/Subtle variants until Ultra passes.
