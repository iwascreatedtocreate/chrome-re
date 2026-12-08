# Dying Light (2015)

PC Steam build (The Following + all DLCs) plus the official Developer Tools.
Covers every file type the install ships: the rpacks, everything inside the
`.pak` archives, the level / editor files, sound, text and scripts. Every
parser was run over every file of its kind, the counts in each note are
from those runs.

The resource templates expect a single part that's already cut out of the
pack and inflated. 010 can't do zlib inside a template, so you do that step
yourself.

## Resources inside .rpack

| Folder | EResType | What |
|---|---|---|
| [rpack/](rpack/) | - | Container: header, sections, parts, files, names, zlib, aliases, type list |
| [texture/](texture/) | 0x20 0x21 0x22 | 151 byte header, mip table, streaming split, formats |
| [mesh/](mesh/) | 0x10 0x11 0x12 0xF0 0xF1 | Mesh tree, fixups, skins, vertex formats, vb/ib, `Pckd` / `MtgH` collision, plus the `.msh` source format |
| [animation/](animation/) | 0x40 | `ANM2`: both header layouts, metadata, chunks, keyframe codec |
| [animscr/](animscr/) | 0x42 0x43 | Anim scripts: clips, event keys, events |
| [fx/](fx/) | 0x50 | Effect scripts |
| [tinyobjects/](tinyobjects/) | 0xF8 | Foliage / small props geometry |
| [builderinfo/](builderinfo/) | 0xFF | Compiler resource lists |

## Everything else

| Folder | Files | What |
|---|---|---|
| [mesh/Msh_source.txt](mesh/Msh_source.txt) | `.msh` | Source mesh chunk tree (editor / exporter side) |
| [level/](level/) | `.map .exp .bak .ba1-3 .object .eds` | Editor level chunk files, object records, property blocks |
| [level/](level/) | `.sobj` | Static mesh instances of a level |
| [level/](level/) | `.light` | Baked environment probes (LMGR) |
| [level/](level/) | `.navmesh` | AI nav mesh (NAVM) |
| [level/](level/) | `.road` | Generated road geometry (RO01) |
| [level/](level/) | `.radargeom` | Minimap / radar geometry |
| [level/](level/) | `.to` | Tiny object density maps |
| [level/](level/) | `.locations` | Editor camera bookmarks (LCTN) |
| [level/](level/) | `.navtile .navgeom` | Nav mesh build cache (gzip, NAVT) |
| [sound/](sound/) | `.csb` | Sound bank container, FSB5 inside |
| [sound/](sound/) | `.spb` | Speech lip sync tracks |
| [material/](material/) | `.mp` | Compiled material / shader database (ABDM) |
| [text/](text/) | `*_texts_*.bin icons_*.bin` | Localized string tables |
| [character/](character/) | `.fed .chr` | Facial expressions, old rig dumps |
| [ai/](ai/) | `data/ai/**/*.dat` | Compiled AI scripts |
| [misc/](misc/) | `.fnt Curve.dat terrain.dat .shcache .dds2 ...` | Small and standard formats |
| [scripts/](scripts/) | `.scr .def .pre .loot .phx .fx ...` | The two text script syntaxes, which extension uses which |
| [scripts/OtherText.txt](scripts/OtherText.txt) | `.xml .xui .fdp .pxsl .mis ...` | XML variants, quest DSL, misc text |

Counts in the shipped rpacks: 25271 textures, 11423 meshes, 16775
animations, 5737 anim scripts, 54 fx, 49 tiny object sets, 309 builder lists.

Types the engine knows but no DL1 pack uses (material, shader, sound,
AnimationStream, ANM2Header/Payload/Fallback, GeometryData,
TinyObjectsFixups, DensityMap) are only listed in the container notes.

## Still open

Said plainly, each one is also a `todo:` in its note:

- `mesh/`: a few element flag bits and two root counters have no real name,
  only what they line up with.
- `animation/`: names for the 758 bone hashes no shipped mesh has.
- `level/LevelChunks.txt`: payload layout of the movie, terrain v.2, road,
  shape, lofter and decal chunks (IDs, parents, sizes are listed), and why
  0x1A / 0x1F carry the same bytes as 0x0C.
- `level/`: meaning of some sobj / navmesh / radargeom arrays (sizes and
  order are solid), what sobj `lodDistance[0]` controls, the 112 byte light
  probe record, field names in the `.locations` memento, the `.navtile`
  body after the settings block, what a `noData` cell of the tiny object
  placement means.
- `material/`: the string hash, `exp_fixups` and the expression operator
  kinds, what the overlay / decal / emissive passes do with their outputs.
- `sound/Speech_spb.txt`: the flags / a / b fields.
- `ai/`: field layout of the compiled .dat (the .scr source is readable).
- `character/`: the float block of the unused .chr files.
- `misc/`: terrain.dat table layout.
