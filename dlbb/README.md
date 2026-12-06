# dying light bad blood

same chrome engine 6 build family as dl1 and the rpacks are **the exact same
formats**: RP6L v1, same EResType ids, same per-type versions everywhere
(mesh/fixups 15, skin 8, texture* 2, anim 2, animscr 2, fx 2, vb/ib 1,
tinyobjects 5, builder 1). every check from the dl1 notes was rerun on the
bad blood packs (44 packs, 17.4 GiB).

the other file types bad blood ships (inside its `.pak` files and loose:
`.light`, `.csb`, `.spb`, `.mp`, `.fnt`, the text tables, scripts, levels
...) were checked together with dl1's and use the same layouts, with one
exception, see below.

folders are a copy of [`../dl`](../dl) so this one works on its own:

| folder | what |
|---|---|
| [rpack/](rpack/) | `RP6L` container |
| [texture/](texture/) | textures |
| [mesh/](mesh/) | meshes, skins, vertex formats, collision |
| [animation/](animation/) | `ANM2` animations |
| [animscr/](animscr/) | anim scripts |
| [fx/](fx/) | effect scripts |
| [tinyobjects/](tinyobjects/) | foliage / small props |
| [builderinfo/](builderinfo/) | compiler resource lists |
| [level/](level/) | level / editor files |
| [sound/](sound/) | sound banks, lip sync |
| [material/](material/) | material / shader database |
| [text/](text/) | localized string tables |
| [character/](character/) | facial expressions, rig dumps |
| [ai/](ai/) | compiled ai data |
| [misc/](misc/) | small and standard formats |
| [scripts/](scripts/) | text scripts, xml, quest dsl |

## what's different

one layout difference:

- `.radargeom`: bad blood's maps (bb_lobby, bb_lobby_squads, practice)
  store both index arrays as uint32, dying light uses uint16. the file
  doesn't say which, see `level/Radargeom.txt`.

the rest is content only:

- 44 packs: `DW/Data/*.rpack` plus language folders `DW/Data<Lang>/Data/`
  (Br, Cn, De, El, Es, Fr, It, Jp, Ko, Nl, Pl, Ru).
- every language folder has a `textures_local_PC.rpack` with 6-7 localized
  ui textures. dl1 doesn't have these.
- `static_load_PC.rpack` has the bb loading screens. its on-demand
  TextureMipBitmapData section starts at file offset 0 and covers the whole
  38797312 byte file (see `rpack/RP6L_container.txt`, sec. 9).
- `bb_lobby_PC`, `bb_lobby_squads_PC`, `practice_PC`, `slums_PC`,
  `menu_lvl_new_PC` are byte for byte the same as the ones in dl1's
  `DevTools/DW/Data`.
- counts: 10711 textures, 3219 meshes, 10300 animations, 452 anim scripts,
  5 fx, 4 tiny object sets, 86 builder lists.

open points are the same as dl1, see `../dl/README.md`.
