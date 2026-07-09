# SNES graphics gallery

CHR sheets and composed scenes from the European SNES cartridge — decoded via
`tools/export_snes_gfx.py` (RAW 4bpp tiles + BGR555 palettes, no on-cartridge
decompressor).

Format reference: [SNES graphics](SNES-Graphics).

| Gallery | Description |
|---------|-------------|
| [Atlases](SNES-Atlases) | Contact-sheet previews |
| [Wall faces](SNES-Walls) | Indoor/outdoor sheets + panel crops |
| [Monsters](SNES-Monsters) | 77 combat portraits + frame strips |
| [Titles](SNES-Titles) | Title and boot screens |
| [Explore UI](SNES-Explore) | Field exploration overlays |

## Output layout

- **walls/panels_native/** — per-depth face crops @ 8 px/tile (rewrite-ready)
- **walls/sheets_x2/** — full 20×16 face sheets @ 16 px/tile
- **monsters/sprites/** — assembled portrait per table index
- **monsters/frames/** — horizontal animation strip per monster
- **atlases/** — labeled montages from `make_snes_atlases.py`
