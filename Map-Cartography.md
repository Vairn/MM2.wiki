# Auto-map cartography

Each screen is a **16×16** auto-map render using `map.dat` page 0 (visual tiles)
and the cartography rules from `Cartography.h` / asm `@0x2182`.
Outdoor/surface screens use **`outb.32`**; interiors use **`townb.32`**.

**North is at the top** (disk row 15); row 0 on disk is south — same as MM2ED
and the in-game Location spell map. Raw bytes: [map.dat grids](Map-dat-Grids)

![All 60 screens](images/gallery/maps/overview.png?v=2)

## Carto tilesets

### `townb.32` (interior dungeon auto-map, 36 frames)

![townb frames](images/gallery/carto/townb-frames.png)

### `outb.32` (outdoor surface auto-map, 36 frames)

![outb frames](images/gallery/carto/outb-frames.png)

## Per-screen maps

### 00 — Middlegate

![Middlegate](images/gallery/maps/00-middlegate.png?v=2)

### 01 — Atlantium

![Atlantium](images/gallery/maps/01-atlantium.png?v=2)

### 02 — Tundara

![Tundara](images/gallery/maps/02-tundara.png?v=2)

### 03 — Vulcania

![Vulcania](images/gallery/maps/03-vulcania.png?v=2)

### 04 — Sandsobar

![Sandsobar](images/gallery/maps/04-sandsobar.png?v=2)

### 05 — Outside Area 05

![Outside Area 05](images/gallery/maps/05-outside-area-05.png?v=2)

### 06 — Outside Area 06

![Outside Area 06](images/gallery/maps/06-outside-area-06.png?v=2)

### 07 — Outside Area 07

![Outside Area 07](images/gallery/maps/07-outside-area-07.png?v=2)

### 08 — Outside Area 08

![Outside Area 08](images/gallery/maps/08-outside-area-08.png?v=2)

### 09 — Outside Area 09

![Outside Area 09](images/gallery/maps/09-outside-area-09.png?v=2)

### 10 — Outside Area 10

![Outside Area 10](images/gallery/maps/10-outside-area-10.png?v=2)

### 11 — Outside Area 11

![Outside Area 11](images/gallery/maps/11-outside-area-11.png?v=2)

### 12 — Outside Area 12

![Outside Area 12](images/gallery/maps/12-outside-area-12.png?v=2)

### 13 — Outside Area 13

![Outside Area 13](images/gallery/maps/13-outside-area-13.png?v=2)

### 14 — Outside Area 14

![Outside Area 14](images/gallery/maps/14-outside-area-14.png?v=2)

### 15 — Outside Area 15

![Outside Area 15](images/gallery/maps/15-outside-area-15.png?v=2)

### 16 — Outside Area 16

![Outside Area 16](images/gallery/maps/16-outside-area-16.png?v=2)

### 17 — Middlegate Cavern

![Middlegate Cavern](images/gallery/maps/17-middlegate-cavern.png?v=2)

### 18 — Atlantium Cavern

![Atlantium Cavern](images/gallery/maps/18-atlantium-cavern.png?v=2)

### 19 — Tundara Cavern

![Tundara Cavern](images/gallery/maps/19-tundara-cavern.png?v=2)

### 20 — Vulcania Cavern

![Vulcania Cavern](images/gallery/maps/20-vulcania-cavern.png?v=2)

### 21 — Sandsobar Cavern

![Sandsobar Cavern](images/gallery/maps/21-sandsobar-cavern.png?v=2)

### 22 — Corak's Cave

![Corak's Cave](images/gallery/maps/22-coraks-cave.png?v=2)

### 23 — Square Lake Cave

![Square Lake Cave](images/gallery/maps/23-square-lake-cave.png?v=2)

### 24 — Ice Cavern

![Ice Cavern](images/gallery/maps/24-ice-cavern.png?v=2)

### 25 — Sarakin's Mine

![Sarakin's Mine](images/gallery/maps/25-sarakins-mine.png?v=2)

### 26 — Murray's Cave

![Murray's Cave](images/gallery/maps/26-murrays-cave.png?v=2)

### 27 — Druid's Cave

![Druid's Cave](images/gallery/maps/27-druids-cave.png?v=2)

### 28 — Forbidden Forest Cavern

![Forbidden Forest Cavern](images/gallery/maps/28-forbidden-forest-cavern.png?v=2)

### 29 — Dragon's Dominion

![Dragon's Dominion](images/gallery/maps/29-dragons-dominion.png?v=2)

### 30 — Dawn's Mist Bog

![Dawn's Mist Bog](images/gallery/maps/30-dawns-mist-bog.png?v=2)

### 31 — Gemmaker's Cave

![Gemmaker's Cave](images/gallery/maps/31-gemmakers-cave.png?v=2)

### 32 — Nomadic Rift

![Nomadic Rift](images/gallery/maps/32-nomadic-rift.png?v=2)

### 33 — Outside Area 33

![Outside Area 33](images/gallery/maps/33-outside-area-33.png?v=2)

### 34 — Outside Area 34

![Outside Area 34](images/gallery/maps/34-outside-area-34.png?v=2)

### 35 — Outside Area 35

![Outside Area 35](images/gallery/maps/35-outside-area-35.png?v=2)

### 36 — Outside Area 36

![Outside Area 36](images/gallery/maps/36-outside-area-36.png?v=2)

### 37 — Outside Area 37

![Outside Area 37](images/gallery/maps/37-outside-area-37.png?v=2)

### 38 — Outside Area 38

![Outside Area 38](images/gallery/maps/38-outside-area-38.png?v=2)

### 39 — Outside Area 39

![Outside Area 39](images/gallery/maps/39-outside-area-39.png?v=2)

### 40 — Outside Area 40

![Outside Area 40](images/gallery/maps/40-outside-area-40.png?v=2)

### 41 — Elemental Plane of Air

![Elemental Plane of Air](images/gallery/maps/41-elemental-plane-of-air.png?v=2)

### 42 — Elemental Plane of Fire

![Elemental Plane of Fire](images/gallery/maps/42-elemental-plane-of-fire.png?v=2)

### 43 — Elemental Plane of Earth

![Elemental Plane of Earth](images/gallery/maps/43-elemental-plane-of-earth.png?v=2)

### 44 — Elemental Plane of Water

![Elemental Plane of Water](images/gallery/maps/44-elemental-plane-of-water.png?v=2)

### 45 — Hillstone Dungeon Level 1

![Hillstone Dungeon Level 1](images/gallery/maps/45-hillstone-dungeon-level-1.png?v=2)

### 46 — Hillstone Dungeon Level 2

![Hillstone Dungeon Level 2](images/gallery/maps/46-hillstone-dungeon-level-2.png?v=2)

### 47 — Woodhaven Dungeon Level 1

![Woodhaven Dungeon Level 1](images/gallery/maps/47-woodhaven-dungeon-level-1.png?v=2)

### 48 — Woodhaven Dungeon Level 2

![Woodhaven Dungeon Level 2](images/gallery/maps/48-woodhaven-dungeon-level-2.png?v=2)

### 49 — Pinehurst Dungeon Level 1

![Pinehurst Dungeon Level 1](images/gallery/maps/49-pinehurst-dungeon-level-1.png?v=2)

### 50 — Pinehurst Dungeon Level 2

![Pinehurst Dungeon Level 2](images/gallery/maps/50-pinehurst-dungeon-level-2.png?v=2)

### 51 — Luxus Palace Dungeon Level 1

![Luxus Palace Dungeon Level 1](images/gallery/maps/51-luxus-palace-dungeon-level-1.png?v=2)

### 52 — Luxus Palace Dungeon Level 2

![Luxus Palace Dungeon Level 2](images/gallery/maps/52-luxus-palace-dungeon-level-2.png?v=2)

### 53 — Ancients (Good)

![Ancients (Good)](images/gallery/maps/53-ancients-good.png?v=2)

### 54 — Ancients (Evil)

![Ancients (Evil)](images/gallery/maps/54-ancients-evil.png?v=2)

### 55 — Hillstone

![Hillstone](images/gallery/maps/55-hillstone.png?v=2)

### 56 — Woodhaven

![Woodhaven](images/gallery/maps/56-woodhaven.png?v=2)

### 57 — Pinehurst

![Pinehurst](images/gallery/maps/57-pinehurst.png?v=2)

### 58 — Luxus Palace Royale

![Luxus Palace Royale](images/gallery/maps/58-luxus-palace-royale.png?v=2)

### 59 — Castle Xabran

![Castle Xabran](images/gallery/maps/59-castle-xabran.png?v=2)
