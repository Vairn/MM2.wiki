<div align="center">

<img src="images/book-f00.png" width="112" alt="Spellbook icon (book.32 frame 0)"/>

# Might & Magic II

**Amiga reverse-engineering wiki**

<sub>Data formats · 68k runtime · combat · events · graphics · MM2ED</sub>

<br/>

[![GitHub](https://img.shields.io/badge/repo-Vairn%2FMM2-120303?style=for-the-badge&logo=github)](https://github.com/Vairn/MM2)
[![Map Walker](https://img.shields.io/badge/map_walker-GitHub_Pages-731a1a?style=for-the-badge&logo=googlemaps)](https://Vairn.github.io/MM2/maze-walker/)

</div>

<br/>

<div align="center">

[![Start Here](https://img.shields.io/badge/Start_Here-731a1a?style=for-the-badge)](https://github.com/Vairn/MM2/wiki/Getting-Started) [![Overview](https://img.shields.io/badge/Overview-731a1a?style=for-the-badge)](https://github.com/Vairn/MM2/wiki/Overview) [![Data Formats](https://img.shields.io/badge/Data_Formats-731a1a?style=for-the-badge)](https://github.com/Vairn/MM2/wiki/dat-Files-and-Formats) [![Gallery](https://img.shields.io/badge/Gallery-731a1a?style=for-the-badge)](https://github.com/Vairn/MM2/wiki/Gallery) [![MM2ED](https://img.shields.io/badge/MM2ED-731a1a?style=for-the-badge)](https://github.com/Vairn/MM2/wiki/MM2ED-Editor)

</div>

## How it all fits together

```mermaid
flowchart LR
  map["map.dat<br/>geometry"] --> r3d["3D view 0x2ECE"]
  attrib["attrib.dat<br/>environment"] -- tileset --> r3d
  map -- bit 0x80 --> event["event.dat<br/>scripts"]
  event --> vm["script VM 0x172CA"]
  vm -- OP_12 --> combat["combat 0x12A22"]
  combat --> monsters["monsters.dat"]
  roster["roster.dat<br/>party"] -- equips --> items["items.dat"]
  items -- use byte --> spells["spells.dat"]
```

<div align="center"><sub><a href="Getting-Started">Getting Started</a> walks each of these paths.</sub></div>

<br/>

<table align="center"><tr>
<td align="center" width="33%" valign="top"><a href="Monster-Sprites"><img src="images/gallery/monsters/01.gif" width="160" alt="Creepy Crawler"/></a><br/><sub><a href="Monster-Sprites">Creepy Crawler</a></sub></td>
<td align="center" width="33%" valign="top"><a href="Map-Cartography"><img src="images/gallery/maps/overview-towns.png" width="160" alt="Town auto-maps"/></a><br/><sub><a href="Map-Cartography">Town auto-maps</a></sub></td>
</tr></table>

---

<table>
<tr>
<td width="50%" valign="top">

<h3 align="left">📦 Data formats</h3>

<p>ASM-confirmed <code>.dat</code> layouts with round-trip Python &amp; C codecs.</p>

<ul>
<li><a href="https://github.com/Vairn/MM2/wiki/items-dat-Format">items.dat</a> — 256 items, class masks, use spells</li>
<li><a href="https://github.com/Vairn/MM2/wiki/monsters-dat-Format">monsters.dat</a> — abilities, attacks, sprites</li>
<li><a href="https://github.com/Vairn/MM2/wiki/map-dat-Format">map.dat</a> — 60 screens × 512 bytes</li>
<li><a href="https://github.com/Vairn/MM2/wiki/event-dat-Format">event.dat</a> — container format</li>
<li><a href="https://github.com/Vairn/MM2/wiki/Events-by-Location">Events by location</a> — all 71 scripts</li>
<li><a href="https://github.com/Vairn/MM2/wiki/roster-dat-Format">roster.dat</a> · <a href="https://github.com/Vairn/MM2/wiki/Spells-and-Item-Use">spells</a> · <a href="https://github.com/Vairn/MM2/wiki/attrib-dat-Format">attrib.dat</a></li>
</ul>

<p><b><a href="https://github.com/Vairn/MM2/wiki/dat-Files-and-Formats">→ Format inventory</a></b></p>

</td>
<td width="50%" valign="top">

<h3 align="left">⚔️ Game systems</h3>

<p>68000 traces for combat, world simulation, and scripts.</p>

<ul>
<li><a href="https://github.com/Vairn/MM2/wiki/Combat-Overview">Combat overview</a> · <a href="https://github.com/Vairn/MM2/wiki/Combat-System">full ASM trace</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Town-Services">Town services</a> — pub, temple, guild, training</li>
<li><a href="https://github.com/Vairn/MM2/wiki/Spell-Sources">Spell sources</a> — where every spell is obtained</li>
<li><a href="https://github.com/Vairn/MM2/wiki/Amiga-Audio-In-Exe">Amiga audio (Paula / DATA)</a> — 10 SFX + title theme · <a href="https://github.com/Vairn/MM2/wiki/Audio-Sounds-Music">Controls toggles</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/3D-View-and-Game-Screen">3D view &amp; collision</a> — wall pages, auto-map · <a href="https://github.com/Vairn/MM2/wiki/Exploration-Input-and-Options">exploration keys</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Events-by-Location">Events per map</a> · <a href="https://github.com/Vairn/MM2/wiki/Event-Script-Opcodes">opcodes</a> · <a href="https://github.com/Vairn/MM2/wiki/Event-Text-Rendering">text rendering</a> · <a href="https://github.com/Vairn/MM2/wiki/Event-to-String-Path">script → text</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Data-Hunk-mm2-data-00">Data hunk</a> — static <code>A4</code> tables · <a href="https://github.com/Vairn/MM2/wiki/Town-Services">town services</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Main-Loop-and-Map">Main loop &amp; map</a> · <a href="https://github.com/Vairn/MM2/wiki/Copy-Protection">copy protection</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Title-Screen-Animation">Title screen</a> · <a href="https://github.com/Vairn/MM2/wiki/Character-UI-View-Create">character UI</a></li>
</ul>

<p><b><a href="https://github.com/Vairn/MM2/wiki/Full-Analysis">→ Full analysis</a></b></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3 align="left">🐉 Sprite gallery</h3>

<p>Decoded <code>.32</code> tilesets and <code>.anm</code> combat animations from original assets.</p>

<ul>
<li><a href="https://github.com/Vairn/MM2/wiki/Monster-Sprites">Monster .anm</a> — GIF + contact sheets</li>
<li><a href="https://github.com/Vairn/MM2/wiki/Monster-Variants">Monster variants</a> — Amiga vs CGA/EGA</li>
<li><a href="https://github.com/Vairn/MM2/wiki/World-Sprites">World sprites</a> · <a href="https://github.com/Vairn/MM2/wiki/Tilesets">tilesets</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Monsters">Monsters catalog</a> · <a href="https://github.com/Vairn/MM2/wiki/Items-Catalog">items catalog</a></li>
<li><a href="https://github.com/Vairn/MM2/wiki/Map-Cartography">Auto-map cartography</a> · <a href="https://github.com/Vairn/MM2/wiki/3D-View-Graphics">3D views</a></li>
</ul>

<p><b><a href="https://github.com/Vairn/MM2/wiki/Gallery">→ Gallery home</a></b></p>

</td>
<td width="50%" valign="top">

<h3 align="left">🛠️ Tools &amp; code</h3>

<p>Decoders, disassembly helpers, and the ImGui data editor.</p>

<ul>
<li><a href="https://github.com/Vairn/MM2/wiki/RE-Tools">RE Tools</a> — Python disassemblers &amp; codecs</li>
<li><a href="https://github.com/Vairn/MM2/wiki/MM2ED-Editor">MM2ED</a> — edit every major <code>.dat</code> file</li>
<li><a href="https://github.com/Vairn/MM2/wiki/C-Decomp-Scaffold">C lift scaffold</a> — typed structs &amp; loaders</li>
<li><a href="https://github.com/Vairn/MM2/wiki/Map-Walker">Map walker ↗</a> — interactive HTML5 on <a href="https://Vairn.github.io/MM2/maze-walker/">GitHub Pages</a></li>
</ul>

<p><b><a href="https://github.com/Vairn/MM2/wiki/Open-Questions">→ Open questions</a></b></p>

</td>
</tr>
</table>

---

<div align="center">

<h2>By the numbers</h2>

<table>
<tr>
<td align="center" width="20%"><h1>256</h1><sub>items</sub></td>
<td align="center" width="20%"><h1>256</h1><sub>monsters</sub></td>
<td align="center" width="20%"><h1>96</h1><sub>spells</sub></td>
<td align="center" width="20%"><h1>60</h1><sub>map screens</sub></td>
<td align="center" width="20%"><h1>71</h1><sub>event locations</sub></td>
</tr>
</table>

</div>

---

> [!TIP]
> **New here?** Start with [Getting Started](Getting-Started) → [Overview](Overview) → [format inventory](dat-Files-and-Formats).
> Editing data files? Jump to [MM2ED Editor](MM2ED-Editor).
> Tracing combat or scripts? [Combat Overview](Combat-Overview) · [Combat System](Combat-System) · [Event Script Opcodes](Event-Script-Opcodes).
> Audio? [Amiga Audio In Exe](Amiga-Audio-In-Exe) (Paula / remake) · [Controls](Audio-Sounds-Music).

> [!IMPORTANT]
> **Endianness** — MM2 `.dat` multibyte fields are **little-endian on disk**
> (matching our codecs and Blitz3D editors). The 68000 runtime may byte-swap
> after load — trace ASM before assuming otherwise.

<details>
<summary><b>📑 All quick links</b></summary>

| If you want to… | Start here |
|:---|:---|
| Understand the project | [Getting Started](Getting-Started) → [Overview](Overview) → [dat Files and Formats](dat-Files-and-Formats) |
| Edit `.dat` files | [MM2ED Editor](MM2ED-Editor) + sidebar *Data formats* |
| Trace combat or scripts | [Combat Overview](Combat-Overview) · [Events by location](Events-by-Location) · [Event Script Opcodes](Event-Script-Opcodes) |
| Town shops &amp; services | [Town Services](Town-Services) · [Spell Sources](Spell-Sources) · [Event to String Path](Event-to-String-Path) |
| Audio / walk beep / SFX | [Amiga Audio In Exe](Amiga-Audio-In-Exe) · [Controls](Audio-Sounds-Music) |
| Exe-embedded UI strings | [Embedded Exe Strings](Embedded-Exe-Strings) |
| MM1 (DOS) maps &amp; art | [MM1 Overview](MM1-Overview) · [MAZEDATA](MM1-MAZEDATA-Format) · [MM1 map walker ↗](MM1-Map-Walker) |
| Browse decoded art | [Gallery](Gallery) |
| See what's still unknown | [Open Questions](Open-Questions) |
| Boot &amp; memory map | [Startup and Init](Startup-and-Init) · [Runtime Memory Map](Runtime-Memory-Map) · [Data Hunk](Data-Hunk-mm2-data-00) |
| Exploration keys &amp; options | [Exploration Input and Options](Exploration-Input-and-Options) |
| Event script authoring | [Event Script DSL](Event-Script-DSL) · [Event Text Rendering](Event-Text-Rendering) |
| 3D renderer deep-dive | [Amiga 3D Render Process](Amiga-3D-Render-Process) · [Scripted Scene Graphics](Scripted-Scene-Graphics) |
| Remake draw path | [Amiga Cpp Play Screen Draw](Amiga-Cpp-Play-Screen-Draw) · [Game Remake](Game-Remake) |
| RE tooling | [RE Tools](RE-Tools) |

</details>

---

<div align="center">

<sub>Synced from <a href="https://github.com/Vairn/MM2">Vairn/MM2</a> ·
<code>python wiki/scripts/export-github-wiki.py</code></sub>

</div>
