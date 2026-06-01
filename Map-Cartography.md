# Auto-map cartography

Each screen is a **16×16** auto-map render using `map.dat` page 0 (visual tiles)
and the cartography rules from `Cartography.h` / asm `@0x2182`.
Outdoor/surface screens use **`outb.32`**; interiors use **`townb.32`**.

**North is at the top** (disk row 15); row 0 on disk is south — same as MM2ED
and the in-game Location spell map. Raw bytes: [map.dat grids](Map-dat-Grids)

## Overview by area type

All **60** map screens (`map.dat` indices 0–59), grouped like the game world.

### Towns (0–4)

![Towns](images/gallery/maps/overview-towns.png?v=10)

### Town caverns (17–21)

![Town caverns](images/gallery/maps/overview-town-caverns.png?v=10)

### Caves (22–32)

![Caves](images/gallery/maps/overview-caves.png?v=10)

### Outdoor overland — 5×4 sectors (A1–E4)

Twenty surface maps in **column A–E, row 1–4** order (north at top), named
by world sector (**A1** … **E4** from `attrib.dat` +0x15). **C2** is Middlegate
overland; town maps are separate interior screens 0–4.

![Outdoor overland](images/gallery/maps/overview-outdoor.png?v=10)

### World overland map (1:1)

Full **7×6** stitch at native auto-map resolution (**14×11** px per carto tile):
center **5×4** surface sectors (**A1–E4**) plus **elemental planes** in the corners
— **Air** NW, **Fire** NE, **Water** SW, **Earth** SE (**1568×1056** px, **112×96** cells).
Town interiors (screens 0–4) appear as terrain icons on the center block.

![World overland 1:1](images/gallery/maps/world-map-7x6.png?v=10)

### Elemental planes (41–44)

![Elemental planes](images/gallery/maps/overview-planes.png?v=10)

### Castle dungeons (45–52)

Two basement levels per castle: Hillstone, Woodhaven, Pinehurst, Luxus Palace.

![Castle dungeons](images/gallery/maps/overview-castle-dungeons.png?v=10)

### Castles (55–59)

![Castles](images/gallery/maps/overview-castles.png?v=10)

### Ancients (53–54)

![Ancients](images/gallery/maps/overview-ancients.png?v=10)

## Carto tilesets

### `townb.32` (interior dungeon auto-map, 36 frames)

![townb frames](images/gallery/carto/townb-frames.png)

### `outb.32` (outdoor surface auto-map, 36 frames)

![outb frames](images/gallery/carto/outb-frames.png)

## Per-screen maps

### 00 — Middlegate

![Middlegate](images/gallery/maps/00-middlegate.png?v=10)

### 01 — Atlantium

![Atlantium](images/gallery/maps/01-atlantium.png?v=10)

### 02 — Tundara

![Tundara](images/gallery/maps/02-tundara.png?v=10)

### 03 — Vulcania

![Vulcania](images/gallery/maps/03-vulcania.png?v=10)

### 04 — Sandsobar

![Sandsobar](images/gallery/maps/04-sandsobar.png?v=10)

### 05 — A1

![A1](images/gallery/maps/05-a1.png?v=10)

### 06 — B1

![B1](images/gallery/maps/06-b1.png?v=10)

### 07 — C1

![C1](images/gallery/maps/07-c1.png?v=10)

### 08 — D1

![D1](images/gallery/maps/08-d1.png?v=10)

### 09 — A2

![A2](images/gallery/maps/09-a2.png?v=10)

### 10 — B2

![B2](images/gallery/maps/10-b2.png?v=10)

### 11 — C2

![C2](images/gallery/maps/11-c2.png?v=10)

### 12 — A3

![A3](images/gallery/maps/12-a3.png?v=10)

### 13 — B3

![B3](images/gallery/maps/13-b3.png?v=10)

### 14 — C3

![C3](images/gallery/maps/14-c3.png?v=10)

### 15 — A4

![A4](images/gallery/maps/15-a4.png?v=10)

### 16 — B4

![B4](images/gallery/maps/16-b4.png?v=10)

### 17 — Middlegate Cavern

![Middlegate Cavern](images/gallery/maps/17-middlegate-cavern.png?v=10)

### 18 — Atlantium Cavern

![Atlantium Cavern](images/gallery/maps/18-atlantium-cavern.png?v=10)

### 19 — Tundara Cavern

![Tundara Cavern](images/gallery/maps/19-tundara-cavern.png?v=10)

### 20 — Vulcania Cavern

![Vulcania Cavern](images/gallery/maps/20-vulcania-cavern.png?v=10)

### 21 — Sandsobar Cavern

![Sandsobar Cavern](images/gallery/maps/21-sandsobar-cavern.png?v=10)

### 22 — Corak's Cave

![Corak's Cave](images/gallery/maps/22-coraks-cave.png?v=10)

### 23 — Square Lake Cave

![Square Lake Cave](images/gallery/maps/23-square-lake-cave.png?v=10)

### 24 — Ice Cavern

![Ice Cavern](images/gallery/maps/24-ice-cavern.png?v=10)

### 25 — Sarakin's Mine

![Sarakin's Mine](images/gallery/maps/25-sarakins-mine.png?v=10)

### 26 — Murray's Cave

![Murray's Cave](images/gallery/maps/26-murrays-cave.png?v=10)

### 27 — Druid's Cave

![Druid's Cave](images/gallery/maps/27-druids-cave.png?v=10)

### 28 — Forbidden Forest Cavern

![Forbidden Forest Cavern](images/gallery/maps/28-forbidden-forest-cavern.png?v=10)

### 29 — Dragon's Dominion

![Dragon's Dominion](images/gallery/maps/29-dragons-dominion.png?v=10)

### 30 — Dawn's Mist Bog

![Dawn's Mist Bog](images/gallery/maps/30-dawns-mist-bog.png?v=10)

### 31 — Gemmaker's Cave

![Gemmaker's Cave](images/gallery/maps/31-gemmakers-cave.png?v=10)

### 32 — Nomadic Rift

![Nomadic Rift](images/gallery/maps/32-nomadic-rift.png?v=10)

### 33 — E1

![E1](images/gallery/maps/33-e1.png?v=10)

### 34 — D2

![D2](images/gallery/maps/34-d2.png?v=10)

### 35 — E2

![E2](images/gallery/maps/35-e2.png?v=10)

### 36 — D3

![D3](images/gallery/maps/36-d3.png?v=10)

### 37 — E3

![E3](images/gallery/maps/37-e3.png?v=10)

### 38 — C4

![C4](images/gallery/maps/38-c4.png?v=10)

### 39 — D4

![D4](images/gallery/maps/39-d4.png?v=10)

### 40 — E4

![E4](images/gallery/maps/40-e4.png?v=10)

### 41 — Elemental Plane of Air

![Elemental Plane of Air](images/gallery/maps/41-elemental-plane-of-air.png?v=10)

### 42 — Elemental Plane of Fire

![Elemental Plane of Fire](images/gallery/maps/42-elemental-plane-of-fire.png?v=10)

### 43 — Elemental Plane of Earth

![Elemental Plane of Earth](images/gallery/maps/43-elemental-plane-of-earth.png?v=10)

### 44 — Elemental Plane of Water

![Elemental Plane of Water](images/gallery/maps/44-elemental-plane-of-water.png?v=10)

### 45 — Hillstone Dungeon Level 1

![Hillstone Dungeon Level 1](images/gallery/maps/45-hillstone-dungeon-level-1.png?v=10)

### 46 — Hillstone Dungeon Level 2

![Hillstone Dungeon Level 2](images/gallery/maps/46-hillstone-dungeon-level-2.png?v=10)

### 47 — Woodhaven Dungeon Level 1

![Woodhaven Dungeon Level 1](images/gallery/maps/47-woodhaven-dungeon-level-1.png?v=10)

### 48 — Woodhaven Dungeon Level 2

![Woodhaven Dungeon Level 2](images/gallery/maps/48-woodhaven-dungeon-level-2.png?v=10)

### 49 — Pinehurst Dungeon Level 1

![Pinehurst Dungeon Level 1](images/gallery/maps/49-pinehurst-dungeon-level-1.png?v=10)

### 50 — Pinehurst Dungeon Level 2

![Pinehurst Dungeon Level 2](images/gallery/maps/50-pinehurst-dungeon-level-2.png?v=10)

### 51 — Luxus Palace Dungeon Level 1

![Luxus Palace Dungeon Level 1](images/gallery/maps/51-luxus-palace-dungeon-level-1.png?v=10)

### 52 — Luxus Palace Dungeon Level 2

![Luxus Palace Dungeon Level 2](images/gallery/maps/52-luxus-palace-dungeon-level-2.png?v=10)

### 53 — Ancients (Good)

![Ancients (Good)](images/gallery/maps/53-ancients-good.png?v=10)

### 54 — Ancients (Evil)

![Ancients (Evil)](images/gallery/maps/54-ancients-evil.png?v=10)

### 55 — Hillstone

![Hillstone](images/gallery/maps/55-hillstone.png?v=10)

### 56 — Woodhaven

![Woodhaven](images/gallery/maps/56-woodhaven.png?v=10)

### 57 — Pinehurst

![Pinehurst](images/gallery/maps/57-pinehurst.png?v=10)

### 58 — Luxus Palace Royale

![Luxus Palace Royale](images/gallery/maps/58-luxus-palace-royale.png?v=10)

### 59 — Castle Xabran

![Castle Xabran](images/gallery/maps/59-castle-xabran.png?v=10)
