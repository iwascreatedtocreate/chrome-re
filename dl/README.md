# dying light (2015)

pc steam build (the following + all dlcs) plus the official developer tools.
covers every file type the install ships: the rpacks, everything inside the
`.pak` archives, the level / editor files, sound, text and scripts. every
parser was run over every file of its kind, the counts in each note are
from those runs.

the resource templates expect a single part that's already cut out of the
pack and inflated. 010 can't do zlib inside a template, so you do that step
yourself.

## rpack resources

| folder | EResType | what |
|---|---|---|
| [rpack/](rpack/) | - | container: header, sections, parts, files, names, zlib, aliases, type list |
| [texture/](texture/) | 0x20 0x21 0x22 | 151 byte header, mip table, streaming split, formats |
| [mesh/](mesh/) | 0x10 0x11 0x12 0xF0 0xF1 | mesh tree, fixups, skins, vertex formats, vb/ib, `Pckd` / `MtgH` collision, plus the `.msh` source format |
| [animation/](animation/) | 0x40 | `ANM2`: both header layouts, metadata, chunks, keyframe codec |
| [animscr/](animscr/) | 0x42 0x43 | anim scripts: clips, event keys, events |
| [fx/](fx/) | 0x50 | effect scripts |
| [tinyobjects/](tinyobjects/) | 0xF8 | foliage / small props geometry |
| [builderinfo/](builderinfo/) | 0xFF | compiler resource lists |

## everything else

| folder | files | what |
|---|---|---|
| [mesh/Msh_source.txt](mesh/Msh_source.txt) | `.msh` | source mesh chunk tree (editor / exporter side) |
| [level/](level/) | `.map .exp .bak .ba1-3 .object .eds` | editor level chunk files, object records, property blocks |
| [level/](level/) | `.sobj` | static mesh instances of a level |
| [level/](level/) | `.light` | baked environment probes (LMGR) |
| [level/](level/) | `.navmesh` | ai nav mesh (NAVM) |
| [level/](level/) | `.road` | generated road geometry (RO01) |
| [level/](level/) | `.radargeom` | minimap / radar geometry |
| [level/](level/) | `.to` | tiny object density maps |
| [level/](level/) | `.locations` | editor camera bookmarks (LCTN) |
| [level/](level/) | `.navtile .navgeom` | nav mesh build cache (gzip, NAVT) |
| [sound/](sound/) | `.csb` | sound bank container, FSB5 inside |
| [sound/](sound/) | `.spb` | speech lip sync tracks |
| [material/](material/) | `.mp` | compiled material / shader database (ABDM) |
| [text/](text/) | `*_texts_*.bin icons_*.bin` | localized string tables |
| [character/](character/) | `.fed .chr` | facial expressions, old rig dumps |
| [ai/](ai/) | `data/ai/**/*.dat` | compiled ai scripts |
| [misc/](misc/) | `.fnt Curve.dat terrain.dat .shcache .dds2 ...` | small and standard formats |
| [scripts/](scripts/) | `.scr .def .pre .loot .phx .fx ...` | the two text script syntaxes, which extension uses which |
| [scripts/OtherText.txt](scripts/OtherText.txt) | `.xml .xui .fdp .pxsl .mis ...` | xml variants, quest dsl, misc text |

rpack counts in the shipped game: 25271 textures, 11423 meshes, 16775
animations, 5737 anim scripts, 54 fx, 49 tiny object sets, 309 builder lists.

types the engine knows but no dl1 pack uses (material, shader, sound,
AnimationStream, ANM2Header/Payload/Fallback, GeometryData,
TinyObjectsFixups, DensityMap) are only listed in the container notes.

## still open

said plainly, each one is also a `todo:` in its note:

- `mesh/`: a few element flag bits and two root counters have no real name,
  only what they line up with.
- `animation/`: the 32-bit bone name hash function.
- `level/LevelChunks.txt`: payload layout of the movie, terrain v.2, road,
  shape, lofter and decal chunks (ids, parents, sizes are listed).
- `level/`: meaning of some sobj / navmesh / radargeom arrays (sizes and
  order are solid), the 112 byte light probe record.
- `material/`: record layouts of the material database tables.
- `ai/`: field layout of the compiled .dat (the .scr source is readable).
- `character/`: the float block of the unused .chr files.
- `misc/`: terrain.dat table layout.
