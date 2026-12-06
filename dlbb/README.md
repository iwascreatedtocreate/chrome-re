# Dying Light Bad Blood

Same Chrome Engine 6 build family as DL1 and the rpacks are **the exact same
formats**: RP6L v1, same EResType IDs, same per-type versions everywhere
(mesh/fixups 15, skin 8, texture* 2, anim 2, animscr 2, fx 2, vb/ib 1,
tinyobjects 5, builder 1). Every check from the DL1 notes was rerun on the
Bad Blood packs (44 packs, 17.4 GiB).

The other file types Bad Blood ships (inside its `.pak` files and loose:
`.light`, `.csb`, `.spb`, `.mp`, `.fnt`, the text tables, scripts, levels
...) were checked together with DL1's and use the same layouts, with one
exception, see below.

Folders are a copy of [`../dl`](../dl) so this one works on its own:

| Folder | What |
|---|---|
| [rpack/](rpack/) | `RP6L` container |
| [texture/](texture/) | Textures |
| [mesh/](mesh/) | Meshes, skins, vertex formats, collision |
| [animation/](animation/) | `ANM2` animations |
| [animscr/](animscr/) | Anim scripts |
| [fx/](fx/) | Effect scripts |
| [tinyobjects/](tinyobjects/) | Foliage / small props |
| [builderinfo/](builderinfo/) | Compiler resource lists |
| [level/](level/) | Level / editor files |
| [sound/](sound/) | Sound banks, lip sync |
| [material/](material/) | Material / shader database |
| [text/](text/) | Localized string tables |
| [character/](character/) | Facial expressions, rig dumps |
| [ai/](ai/) | Compiled AI data |
| [misc/](misc/) | Small and standard formats |
| [scripts/](scripts/) | Text scripts, XML, quest DSL |

## What's different

One layout difference:

- `.radargeom`: Bad Blood's maps (bb_lobby, bb_lobby_squads, practice)
  store both index arrays as uint32, Dying Light uses uint16. The file
  doesn't say which, see `level/Radargeom.txt`.

The rest is content only:

- 44 packs: `DW/Data/*.rpack` plus language folders `DW/Data<Lang>/Data/`
  (Br, Cn, De, El, Es, Fr, It, Jp, Ko, Nl, Pl, Ru).
- Every language folder has a `textures_local_PC.rpack` with 6-7 localized
  UI textures. DL1 doesn't have these.
- `static_load_PC.rpack` has the Bad Blood loading screens. Its on-demand
  TextureMipBitmapData section starts at file offset 0 and covers the whole
  38797312 byte file (see `rpack/RP6L_container.txt`, sec. 9).
- `bb_lobby_PC`, `bb_lobby_squads_PC`, `practice_PC`, `slums_PC`,
  `menu_lvl_new_PC` are byte for byte the same as the ones in DL1's
  `DevTools/DW/Data`.
- Counts: 10711 textures, 3219 meshes, 10300 animations, 452 anim scripts,
  5 fx, 4 tiny object sets, 86 builder lists.

Open points are the same as DL1, see `../dl/README.md`.
