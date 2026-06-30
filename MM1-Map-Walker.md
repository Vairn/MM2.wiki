# MM1 map walker

Interactive **HTML5** first-person 3D explorer for all **55** MM1 `MAZEDATA.DTA` screens — indoor dungeons/towns plus converted overland sectors A1–E4.

**GitHub Wiki cannot run JavaScript.** Open the walker on GitHub Pages:

**[https://Vairn.github.io/MM2/mm1-maze-walker/](https://Vairn.github.io/MM2/mm1-maze-walker/)**

Controls: **W/S** forward/back, **A/D** turn. Indoor walls use MM2 `.32` stand-ins; outdoor horizons follow MM1 WALLPIX biomes.

See [MM1 Overview](MM1-Overview) · [MAZEDATA format](MM1-MAZEDATA-Format) · [outdoor conversion](MM1-to-MM2-Outdoor).

### Local dev

```powershell
python tools/export_mm1_map_walker.py
cd wiki/mm1-maze-walker
python -m http.server 8081
# open http://localhost:8081/
```
