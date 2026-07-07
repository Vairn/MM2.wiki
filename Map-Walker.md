# Map walker

Interactive **HTML5** first-person 3D explorer for all 60 `map.dat` screens — ASM frustum wall rendering, outdoor terrain lanes, cartography minimap.

**GitHub Wiki cannot run JavaScript.** Open the walker on GitHub Pages:

**[https://Vairn.github.io/MM2/maze-walker/](https://Vairn.github.io/MM2/maze-walker/)**

Controls: **W/S** forward/back, **A/D** turn. Toolbar: **Graphics** (Amiga / PC CGA / PC EGA) and **Wallset** (Auto / Town / Cavern / Castle). PC wall art is exported from GOG `.4`/`.16` via `parse_wall_sheet` (packed-u32 tables).

See [map.dat reference](Map-dat-Grids) for tile/event data.

### Local dev

```powershell
python tools/export_map_walker.py --pc-gog "C:\Program Files (x86)\GOG Galaxy\Games\Might and Magic 2"
cd wiki/maze-walker
python -m http.server 8080
# open http://localhost:8080/
```
