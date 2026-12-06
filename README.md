# chrome engine 6 / dying light formats

notes and 010 editor templates for the file formats of techland's dying
light games: the `.rpack` resource packs and everything else the installs
ship (levels, sound, materials, text tables, scripts ...).

```
dl/      dying light (2015), the following + dlcs + developer tools
dlbb/    dying light bad blood (same formats as dl/)
dl2/     dying light 2 (not started)
```

inside a game folder every format has its own folder:

```
rpack/        the RP6L container
texture/      textures + bitmap data
mesh/         meshes, fixups, skins, vb/ib, collision, .msh source
animation/    ANM2 animations
animscr/      animation scripts
fx/           fx scripts
tinyobjects/  foliage / small props geometry
builderinfo/  compiler resource lists
level/        level / editor files: map, sobj, light, navmesh, road ...
sound/        sound banks, lip sync
material/     material / shader database
text/         localized string tables
character/    facial expressions, rig dumps
ai/           compiled ai data
misc/         small and standard formats
scripts/      text script syntaxes, xml variants, quest dsl
```

each one has a `.txt` with the notes and `.bt` templates where a binary
layout is involved.
