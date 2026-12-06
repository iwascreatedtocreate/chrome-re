# Chrome Engine 6 / Dying Light formats

Notes and 010 Editor templates for the file formats of Techland's Dying
Light games: the `.rpack` resource packs and everything else the installs
ship (levels, sound, materials, text tables, scripts ...).

```
dl/      Dying Light (2015), The Following + DLCs + Developer Tools
dlbb/    Dying Light Bad Blood (same formats as dl/)
dl2/     Dying Light 2 (not started)
```

Inside a game folder every format has its own folder:

```
rpack/        The RP6L container
texture/      Textures + bitmap data
mesh/         Meshes, fixups, skins, vb/ib, collision, .msh source
animation/    ANM2 animations
animscr/      Animation scripts
fx/           Effect scripts
tinyobjects/  Foliage / small props geometry
builderinfo/  Compiler resource lists
level/        Level / editor files: map, sobj, light, navmesh, road ...
sound/        Sound banks, lip sync
material/     Material / shader database
text/         Localized string tables
character/    Facial expressions, rig dumps
ai/           Compiled AI data
misc/         Small and standard formats
scripts/      Text script syntaxes, XML variants, quest DSL
```

Each one has a `.txt` with the notes and `.bt` templates where a binary
layout is involved.
