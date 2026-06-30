# Getting Started

> **Navigation:** [Home](Home) - You are here: **Getting Started**

Welcome to the **Might & Magic II (Amiga)** reverse-engineering wiki. Everything here
is rebuilt from the original 68000 disassembly. Pick a path below based on what you
want to do.

```mermaid
flowchart LR
  bin["Amiga binary<br/>mm2 (68000)"] --> dis["Disassembly<br/>IRA + Capstone"]
  dis --> docs["EXTRACTED/docs<br/>format specs - ASM traces"]
  docs --> cod["Codecs (Python + C)"]
  docs --> ed["MM2ED editor"]
  docs --> gal["Sprite gallery"]
  docs --> walk["Map walker"]
```

---

## Choose your path

<table>
<tr>
<td width="33%" valign="top">

### Understand the project

1. [Overview](Overview) - doc map & address rules
2. [dat Files and Formats](dat-Files-and-Formats) - every `.dat` file
3. [Runtime Memory Map](Runtime-Memory-Map) - `A4` workspace
4. [Full Analysis](Full-Analysis) - long-form narrative

</td>
<td width="33%" valign="top">

### Edit game data

1. [MM2ED Editor](MM2ED-Editor) - ImGui editor build
2. [items.dat](items-dat-Format) - [monsters.dat](monsters-dat-Format)
3. [map.dat](map-dat-Format) - [event.dat](event-dat-Format)
4. [RE Tools](RE-Tools) - Python round-trip codecs

</td>
<td width="33%" valign="top">

### Trace game logic

1. [Main Loop and Map](Main-Loop-and-Map) - scheduler
2. [Exploration Input and Options](Exploration-Input-and-Options) - key dispatch
3. [Combat Overview](Combat-Overview) -> [Combat System](Combat-System)
4. [Events by location](Events-by-Location) - all 71 map scripts
5. [Event Script Opcodes](Event-Script-Opcodes) - script VM · [Event Script DSL](Event-Script-DSL)
6. [Town Services](Town-Services) - pub, temple, guild, training, blacksmith
7. [3D View and Game Screen](3D-View-and-Game-Screen) - renderer · [Data Hunk](Data-Hunk-mm2-data-00)

</td>
</tr>
</table>

---

## How the data fits together

The world is `map.dat` (geometry) + `attrib.dat` (environment) + `event.dat` (scripts).
Entities and rules live in `monsters.dat`, `items.dat`, `spells.dat`, and `roster.dat`.

```mermaid
flowchart TD
  map["map.dat screen<br/>512 bytes"] --> p0["Page 0 - visual walls"]
  map --> p1["Page 1 - collision<br/>bit 0x80 = event"]
  p0 --> r3d["3D renderer 0x2900"]
  p1 --> ev["event.dat triplets"]
  ev --> vm["script VM 0x172CA"]
  vm -- OP_12 --> combat["combat round loop 0x12A22"]
  attrib["attrib.dat"] -- tileset/env --> r3d
```

Combat is a round loop kicked off by event opcode **OP_12** - see
[Combat Overview](Combat-Overview) for the full chart and the command keys
(**A/F/S/C/U/B/R/E/V**).

---

## Interactive tools

| Tool | Link | What it does |
|------|------|--------------|
| **Map walker** | [GitHub Pages](https://Vairn.github.io/MM2/maze-walker/) | First-person 3D - all 60 screens |
| **MM1 map walker** | [GitHub Pages](https://Vairn.github.io/MM2/mm1-maze-walker/) | MM1 MAZEDATA - 55 screens |
| **Sprite gallery** | [Gallery](Gallery) | Decoded `.32` tilesets + `.anm` combat art |
| **MM2ED** | [Editor docs](MM2ED-Editor) | Edit `.dat` files with live hex + previews |

### Might and Magic I (DOS)

Cross-walk docs for the predecessor: [MM1 Overview](MM1-Overview) - [MAZEDATA](MM1-MAZEDATA-Format) -
[outdoor conversion](MM1-to-MM2-Outdoor) - [WALLPIX art](MM1-Art-and-Graphics).
Items and monsters are **not decoded** yet - see [status page](MM1-Items-Monsters-Events).

---

> [!IMPORTANT]
> **Endianness** - MM2 `.dat` multibyte fields are **little-endian on disk** (matching
> Blitz3D editors and our codecs). The 68000 runtime may byte-swap after load - always
> trace ASM before assuming otherwise.

## What's still unknown?

[Open Questions](Open-Questions) tracks unresolved fields and next ASM trace targets.
