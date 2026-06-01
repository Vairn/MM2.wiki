# Map walker

Interactive **HTML5** top-down explorer for all 60 `map.dat` screens — collision walls, screen transitions via `attrib.dat` neighbours, event tiles.

**GitHub Wiki cannot run JavaScript.** Open the walker on GitHub Pages:

**[https://Vairn.github.io/MM2/maze-walker/](https://Vairn.github.io/MM2/maze-walker/)**

Controls: **WASD** / arrow keys to move, **Q/E** to turn. See [map.dat reference](Map-dat-Grids) for tile/event data.

### Local dev

```powershell
python tools/export_map_walker.py
cd wiki/maze-walker
python -m http.server 8080
# open http://localhost:8080/
```
