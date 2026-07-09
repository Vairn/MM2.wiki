---
title: SNES graphics
---

# SNES graphics gallery

CHR sheets and composed scenes from the European SNES cartridge — decoded via
`tools/export_snes_gfx.py` (RAW 4bpp tiles + BGR555 palettes, no on-cartridge
decompressor).

Format reference: [SNES graphics](/docs/reverse-engineering/snes-graphics).

| Gallery | Description |
|---------|-------------|
| [Atlases](/docs/gallery/snes-atlases) | Contact-sheet previews |
| [Wall faces](/docs/gallery/snes-walls) | Indoor/outdoor sheets + panel crops |
| [Monsters](/docs/gallery/snes-monsters) | 77 combat portraits + frame strips |
| [Titles](/docs/gallery/snes-titles) | Title and boot screens |
| [Explore UI](/docs/gallery/snes-explore) | Field exploration overlays |

## Output layout

- **walls/panels_native/** — per-depth face crops @ 8 px/tile (rewrite-ready)
- **walls/sheets_x2/** — full 20×16 face sheets @ 16 px/tile
- **monsters/sprites/** — assembled portrait per table index
- **monsters/frames/** — horizontal animation strip per monster
- **atlases/** — labeled montages from `make_snes_atlases.py`
