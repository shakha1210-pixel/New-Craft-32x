# New-Craft 32x — World Assets and Luminous Ores Plan

> Project direction: Minecraft Java Edition 1.21.10 minimum, with later releases validated individually.
> Status: planning specification. No emissive implementation or in-game validation is claimed by this document.

## 1. Expanded project scope

New-Craft 32x is planned as a cohesive Vanilla+ resource pack with three coordinated workstreams:

1. **GlassCraft UI** — inventory, slots, tooltip, and related interface textures.
2. **Luminous Ores** — ore textures with carefully controlled emissive accents for improved visibility in caves and at night when a compatible emissive-texture implementation is installed.
3. **Smooth 32x Assets** — blocks, items, tools, and resource textures redesigned with a consistent, polished 32x visual language.

The three workstreams share palette discipline, edge treatment, texture quality standards, and version-compatibility rules.

## 2. Luminous Ores design goals

Ore blocks should remain recognizable as Minecraft ores while gaining a restrained luminous signature.

- Keep the stone/deepslate host block readable; do not turn the whole block into a glowing tile.
- Concentrate emissive detail on the ore mineral pixels, veins, or selected highlights.
- Use a controlled glow mask rather than making every pixel emissive.
- Preserve clear differences between ore types and between stone and deepslate variants.
- Avoid excessive bloom, neon outlines, or brightness that hides nearby blocks.
- Check readability in both dark caves and bright daylight.
- Keep normal (non-emissive) texture artwork attractive when emissive support is unavailable.

## 3. Initial ore coverage

| Ore family | Planned visual accent | Required variants |
|---|---|---|
| Coal | restrained cool pearl / graphite highlight | stone, deepslate |
| Iron | warm pearl / pale silver | stone, deepslate |
| Copper | muted copper / amber | stone, deepslate |
| Gold | warm golden highlight | stone, deepslate |
| Redstone | controlled deep red | stone, deepslate |
| Lapis Lazuli | rich but restrained blue | stone, deepslate |
| Diamond | ice-blue / cyan pearl | stone, deepslate |
| Emerald | clean emerald green | stone, deepslate |
| Nether Quartz | soft quartz-white | Nether |
| Ancient Debris | muted warm bronze | Nether |

Ore textures, raw blocks, storage blocks, and ore-related items should be inventoried separately; an ore block's glow treatment must not automatically be copied to every related item.

## 4. Emissive implementation and compatibility

A standard vanilla resource pack can replace textures but does not, by itself, make arbitrary block pixels emit dynamic light or produce shader bloom.

Implementation must be split into explicit compatibility profiles:

### Vanilla baseline
- Provide polished base textures that work without optional mods.
- Do not claim dynamic emission, bloom, or light spill.
- Keep all ore identities clear without emissive support.

### Optional emissive profile
- Investigate supported emissive-texture conventions and the exact client/mod versions before choosing a file naming scheme or configuration format.
- Evaluate OptiFine emissive support and compatible alternatives separately; do not assume their formats or behavior are interchangeable.
- Document required loader, mod, and version combinations.
- Test whether emissive pixels render correctly with the chosen shader pipeline.
- Keep shader bloom as an optional visual enhancement, not a hard dependency for texture recognition.

No emissive metadata, suffix, or configuration should be committed as final until the chosen implementation is verified against the exact 1.21.10+ client/mod stack.

## 5. Smooth 32x asset art direction

### Texture quality
- Use a consistent 32x target where appropriate; preserve vanilla logical dimensions and UV/layout requirements.
- Favor clean pixel clusters, controlled gradients, and intentional material highlights.
- Remove accidental noise, inconsistent pixel sizes, and jagged or muddy transitions.
- Keep silhouettes readable at normal gameplay distance.
- Do not apply smoothing that blurs pixel-art edges or destroys Minecraft's block identity.

### Materials
- Stone: clear value structure and restrained grain.
- Metals: directional highlights with consistent material response.
- Gems: distinct facets and controlled inner highlights.
- Wood: coherent grain direction and low-noise texture.
- Tools: consistent handle, material, outline, and icon readability.

### Asset families to inventory
- Ores and mineral blocks.
- Stone, deepslate, and Nether host blocks.
- Raw ores, ingots, gems, and mineral items.
- Pickaxes and other tools.
- Common building blocks and utility blocks.
- Resource-related GUI icons and item sprites.

## 6. Production workflow

1. Inventory existing repository assets and identify missing vanilla paths.
2. Record vanilla dimensions, animation data, metadata, and model references before editing.
3. Create a small pilot set: coal, iron, and diamond ore, each with stone/deepslate variants.
4. Design base textures first, then create emissive masks for the selected optional implementation.
5. Review textures at native size and in-world distance.
6. Validate caves, night, daylight, and visually busy scenes.
7. Test with vanilla/no-emissive setup and each explicitly supported emissive setup.
8. Expand to the remaining ore families after the pilot passes.
9. Apply the approved material language to tools, items, and other block families.
10. Record screenshots, client logs, exact versions, and commits for every compatibility claim.

## 7. Pilot acceptance criteria

- [ ] Coal, iron, and diamond are distinguishable at a glance.
- [ ] Stone and deepslate variants are both present and visually consistent.
- [ ] Base textures remain attractive and readable without emissive support.
- [ ] Emissive masks affect ore details rather than the full host block.
- [ ] No ore becomes an over-bright flat patch in a dark cave.
- [ ] Ore detail remains recognizable in daylight.
- [ ] Texture dimensions, model references, and metadata are preserved where required.
- [ ] Optional emissive behavior is verified on a documented client/mod/shader combination.
- [ ] No claim of dynamic light emission is made for the vanilla-only profile.
- [ ] The tested Minecraft version and pack format are recorded.

## 8. Open technical decisions

These decisions must be resolved through asset inspection and compatibility testing, not assumption:

- Which emissive-texture convention provides the best supported 1.21.10+ coverage?
- Which loader/mod combinations will be officially documented?
- Will shader bloom be recommended, optional, or omitted from the first release?
- Which 32x texture families should follow the ore pilot?
- Should emissive variants be delivered as a separate optional pack or a clearly documented add-on?

## 9. Current status

This is a planning document only. The repository has not yet completed an ore asset audit, generated emissive masks, or performed in-game emissive testing. The next implementation milestone is a vanilla texture inventory followed by a coal/iron/diamond pilot.
