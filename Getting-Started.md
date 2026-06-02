# Getting Started

> **Navigation:** [Home](Home) · You are here: **Getting Started**

<p align="center">
<img src="images/diagrams/architecture-overview.png" width="720" alt="RE pipeline overview"/>
<br/><sub>Binary → disassembly → docs → codecs → MM2ED + wiki</sub>
</p>

Welcome to the **Might & Magic II (Amiga)** reverse-engineering wiki. This page is the
recommended reading order — pick a path based on what you want to do.

---

## Choose your path

<table>
<tr>
<td width="33%" valign="top">

### I want to understand the project

1. [Overview](Overview) — doc map & address rules  
2. [dat Files and Formats](dat-Files-and-Formats) — every `.dat` file  
3. [Runtime Memory Map](Runtime-Memory-Map) — `A4` workspace  
4. [Full Analysis](Full-Analysis) — long-form narrative  

</td>
<td width="33%" valign="top">

### I want to edit game data

1. [MM2ED Editor](MM2ED-Editor) — ImGui editor build  
2. [items.dat Format](items-dat-Format) · [monsters.dat](monsters-dat-Format)  
3. [map.dat Format](map-dat-Format) · [event.dat Format](event-dat-Format)  
4. [RE Tools](RE-Tools) — Python round-trip codecs  

</td>
<td width="33%" valign="top">

### I want to trace game logic

1. [Main Loop and Map](Main-Loop-and-Map) — scheduler  
2. [Combat Overview](Combat-Overview) → [Combat System](Combat-System)  
3. [Event Script Opcodes](Event-Script-Opcodes) — script VM  
4. [3D View and Game Screen](3D-View-and-Game-Screen) — renderer  

</td>
</tr>
</table>

---

## Key concepts (visual)

### Data files talk to each other

<p align="center">
<img src="images/diagrams/map-dat-structure.png" width="680" alt="map.dat + attrib + event"/>
</p>

`map.dat` **page 1** sets bit **`0x80`** on event tiles. `event.dat` triplets reference
those cells. `attrib.dat` picks wall/floor `.32` sheets and neighbour links.

### Combat is a round loop

<p align="center">
<img src="images/diagrams/combat-round.png" width="640" alt="Combat round loop"/>
</p>

Encounters start from event opcode **OP_12**. See [Combat Overview](Combat-Overview) for
the mermaid chart and command keys (**A/F/S/C/U/B/R/E/V**).

### Events fire on step

<p align="center">
<img src="images/diagrams/event-flow.png" width="720" alt="Event trigger flow"/>
</p>

---

## Interactive tools

| Tool | Link | What it does |
|------|------|--------------|
| **Map walker** | [GitHub Pages](https://Vairn.github.io/MM2/maze-walker/) | First-person 3D — all 60 screens |
| **Sprite gallery** | [Gallery](Gallery) | Decoded `.32` tilesets + `.anm` combat art |
| **MM2ED** | [Editor docs](MM2ED-Editor) | Edit `.dat` files with live hex + previews |

---

## Endianness reminder

> [!IMPORTANT]
> MM2 `.dat` multibyte fields are **little-endian on disk** (matching Blitz3D editors
> and our codecs). The 68000 runtime may byte-swap after load — always trace ASM before
> assuming otherwise.

---

## What's still unknown?

[Open Questions](Open-Questions) tracks unresolved fields and next ASM trace targets.
