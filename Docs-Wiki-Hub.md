# Docs Wiki Hub

> **Navigation:** [Home](Home) - **Getting started** - Docs Wiki Hub

Central index for **Might and Magic II (Amiga)** documentation in this repo.
Source of truth: `EXTRACTED/docs/`, `EXTRACTED/mm2-ANALYSIS.md`, `tools/`, `editor/`,
`game/`.

**Also published:** [GitHub Wiki](https://github.com/Vairn/MM2/wiki) via
`python wiki/scripts/export-github-wiki.py` (see [`wiki/README.md`](C-Decomp-Scaffold)).

> **Endianness:** `.dat` multibyte fields are **little-endian on disk** unless a
> specific doc notes an exception (see root [`CLAUDE.md`](Workspace-Notes)).

---

## Quick start

| Goal | Start here |
|------|------------|
| Project overview | [`00-overview.md`](Overview) → [`mm2-ANALYSIS.md`](Full-Analysis) |
| All `.dat` layouts | [`07-dat-files-and-formats.md`](dat-Files-and-Formats) |
| Edit data files | [`editor/README.md`](C-Decomp-Scaffold) |
| Run the remake | [`game/README.md`](C-Decomp-Scaffold) |
| RE tooling | [`tools/RE-TOOLS.md`](RE-Tools) |
| Open unknowns | [`05-open-questions.md`](Open-Questions) |

---

## Runtime & engine

| Doc | Description |
|-----|-------------|
| [`00-overview.md`](Overview) | Split-doc map and address rules |
| [`01-startup-init.md`](Startup-and-Init) | Boot path, hunk entry, DOS/Exec, MANX heap |
| [`02-runtime-memory-map.md`](Runtime-Memory-Map) | `A4` workspace, thunk tables, wrappers |
| [`03-main-loop-and-map.md`](Main-Loop-and-Map) | Main scheduler `LAB_1280`, overland map |
| [`04-party-and-session.md`](Party-and-Session) | New game, party copy, session restart |
| [`05-open-questions.md`](Open-Questions) | Unknowns and next trace targets |
| [`08-event-runtime.md`](Event-Runtime) | Event VM dispatch and collision triggers |
| [`13-time-era-calendar.md`](Time-Era-Calendar) | In-game calendar, day/night, era |
| [`14-game-state-struct.md`](Game-State-Struct) | `A4` field layout and party state |
| [`29-embedded-exe-strings.md`](Embedded-Exe-Strings) | Code-hunk ASCII tables and UI text |

---

## Data formats (`.dat` and assets)

| Doc | Description |
|-----|-------------|
| [`07-dat-files-and-formats.md`](dat-Files-and-Formats) | Inventory hub — all MM2 data files |
| [`06-gfx-loading.md`](GFX-Loading) | `.32` filename table and loader call path |
| [`07-anm-tv-format.md`](ANM-TV-Format) | `.anm` TV prelude + planar image chunk |
| [`06-roster-format.md`](roster-dat-Format) | `roster.dat` — 64 × 130-byte party records |
| [`12-attrib-dat-format.md`](attrib-dat-Format) | `attrib.dat` — per-screen env and neighbours |
| [`18-items-dat-format.md`](items-dat-Format) | `items.dat` — 256 × 20-byte items |
| [`19-spells-and-item-use.md`](Spells-and-Item-Use) | `spells.dat` + item use-byte spell index |
| [`21-map-dat-format.md`](map-dat-Format) | `map.dat` — 60 screens, visual + collision pages |
| [`06-event-dat-format.md`](event-dat-Format) | `event.dat` — 71-location container format |
| [`07-event-script-opcodes.md`](Event-Script-Opcodes) | Script VM opcodes `0x00..0x32` |
| [`16-monster-ability-format.md`](monsters-dat-Format) | `monsters.dat` — 256 × 26-byte records |
| [`20-copy-protection-table.md`](Copy-Protection) | `globe.32` / `disk.32` XOR string tables |

**Regeneration commands**

```powershell
python tools\decode_event.py event.dat <loc>          # decode one location
python tools\build_event_location_docs.py             # events/loc_*.md (71 files)
python tools\build_doc37.py                           # 37-mount-farview-class-quest-event.md
python tools\decode_spells.py spells.dat              # spells round-trip check
python tools\mm2_codec.py items-decode items.dat …    # items / str codecs
```

Per-location event reference: [`events/README.md`](C-Decomp-Scaffold).

---

## Graphics & 3D view

| Doc | Description |
|-----|-------------|
| [`15-3d-view-and-game-screen.md`](3D-View-and-Game-Screen) | First-person hood, wall bits, auto-map |
| [`38-title-screen-and-intro-assets.md`](Title-Screen-Assets) | Title boot, `intro.32` / `introclips.32` / `nwcp.32` |
| [`39-title-screen-animation.md`](Title-Screen-Animation) | Pegasus overlays, peekers, menu — **authoritative coords** |

---

## UI & title screen

| Doc | Description |
|-----|-------------|
| [`39-title-screen-animation.md`](Title-Screen-Animation) | Attract animation, peeker slots, timing, remake |
| [`38-title-screen-and-intro-assets.md`](Title-Screen-Assets) | ASM blit traces, logo `0x26BC4`, asset load strings |
| [`39-character-ui-view-create.md`](Character-UI-View-Create) | **P** / **C** keys, character sheet @ `$39B4` |

Remake: `game/src/TitleScreen.cpp` — **320×200**, `Mm2Font8x8.inc`, menu on **black**
(no `intro.32` under boxes).

---

## Combat

| Doc | Description |
|-----|-------------|
| [`26-combat-overview.md`](Combat-Overview) | Round loop summary and battle slots |
| [`17-combat-system.md`](Combat-System) | Full ASM trace — player bar, AI, rewards |
| [`26-spell-cast-asm.md`](Spell-Cast-ASM) | Spell cast dispatch in combat |
| [`35-encounter-tables.md`](Encounter-Tables) | Random step, arena, OP_12 fixed fights |

---

## Events & scripts

| Doc | Description |
|-----|-------------|
| [`06-event-dat-format.md`](event-dat-Format) | Location header, triplets, string banks |
| [`07-event-script-opcodes.md`](Event-Script-Opcodes) | Opcode argc, names, pseudo-code |
| [`08-event-runtime.md`](Event-Runtime) | Collision `0x80` → interpreter @ `0x172CA` |
| [`30-event-to-string-path.md`](Event-to-String-Path) | When scripts use `str.dat` vs exe text |
| [`events/README.md`](C-Decomp-Scaffold) | Index of 71 per-location decode pages |
| [`37-mount-farview-class-quest-event.md`](Mount-Farview-Class-Quest) | Class quests + Juror turn-in (loc 34) |
| [`36-class-quest-hp-bug.md`](Class-Quest-HP-Bug) | Class-quest reward HP bug @ `0x9D76` |

---

## Gameplay formulas (FAQ-sourced)

| Doc | Description |
|-----|-------------|
| [`32-character-mechanics.md`](Character-Mechanics) | Race mods, HP/SP/AC/XP, thievery |
| [`33-skills-and-hirelings.md`](Skills-and-Hirelings) | 15 skill sellers, 24 hirelings A–X |
| [`34-commerce-formulas.md`](Commerce-Formulas) | Training, healing, portals, bar, shop cycle |
| [`34-commerce-and-world-services.md`](Commerce-World-Services) | Extended commerce / world services notes |
| [`28-town-services.md`](Town-Services) | Inn, temple, guild, training ASM handlers |
| [`31-spell-sources.md`](Spell-Sources) | Where each spell is obtained in-game |

---

## Audio

| Doc | Description |
|-----|-------------|
| [`25-audio-sounds-music.md`](Audio-Sounds-Music) | Paula tones, Controls menu, walk beep |
| [`25-mm2-music-format.md`](MM2-Music-Format) | In-game music blob format |
| [`26-audio-callpaths-title-death-shared.md`](Audio-Title-Death-Paths) | Title music, death tone, shared backend |
| [`27-mm2-known-songs-catalog.md`](Known-Songs-Catalog) | Song id catalog |

---

## MM1 cross-walk

| Doc | Description |
|-----|-------------|
| [`22-mm1-mazedata-format.md`](MM1-MAZEDATA-Format) | DOS `MAZEDATA.DTA` layout |
| [`23-mm1-to-mm2-outdoor.md`](MM1-to-MM2-Outdoor) | MM1 outdoor → MM2 sector mapping |
| [`24-mm1-outdoor-wallpix-by-sector.md`](MM1-Outdoor-WALLPIX) | MM1 wall sprite ids by sector |

---

## Tools, editor, decomp

| Doc | Description |
|-----|-------------|
| [`tools/RE-TOOLS.md`](RE-Tools) | Disasm, Ghidra import, symbol harvest |
| [`editor/README.md`](C-Decomp-Scaffold) | MM2ED ImGui data editor |
| [`EXTRACTED/decomp/README.md`](C-Decomp-Scaffold) | C lift scaffold (`mm2_lift.c`, codecs) |
| [`CLAUDE.md`](Workspace-Notes) | Workspace quick-reference for agents |
| [`mm2-ANALYSIS.md`](Full-Analysis) | Full narrative analysis (parts 1–13) |

**Symbol pipeline**

```powershell
python tools\harvest_symbols.py --merge
python tools\apply_symbols.py
python tools\extract_asm_parts.py
```

Outputs: `EXTRACTED/mm2.annotated.asm`, `EXTRACTED/asm/` splits.

---

## Game remake (`game/`)

| Doc | Description |
|-----|-------------|
| [`game/README.md`](C-Decomp-Scaffold) | Build targets (SDL2 / Amiga ACE), phases |
| [`39-title-screen-animation.md`](Title-Screen-Animation) | Title screen fidelity reference |
| [`39-character-ui-view-create.md`](Character-UI-View-Create) | Character UI backends |

---

## External wiki export

```powershell
python wiki/scripts/export-github-wiki.py          # full gallery if assets present
python wiki/scripts/export-github-wiki.py --skip-gallery
python wiki/scripts/publish-github-wiki.py       # push to MM2.wiki.git
```

Interactive map walker: [vairn.github.io/MM2/maze-walker/](https://vairn.github.io/MM2/maze-walker/)
