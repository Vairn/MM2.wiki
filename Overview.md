# MM2 Reverse-Engineering Overview

> **Navigation:** [Home](Home) · **Getting started** · Overview

This wiki splits the big [Full Analysis](Full-Analysis) narrative into focused pages
that are easier to evolve while reversing and decompiling.

<p align="center">
<img src="images/diagrams/architecture-overview.png" width="720" alt="RE pipeline"/>
<br/><sub>Binary → disassembly → docs → codecs → MM2ED + wiki</sub>
</p>

## Document map

| Topic | Page | Contents |
|-------|------|----------|
| Boot | [Startup and Init](Startup-and-Init) | Hunk entry, DOS/Exec, MANX heap |
| Memory | [Runtime Memory Map](Runtime-Memory-Map) | `A4` workspace, thunk tables |
| World | [Main Loop and Map](Main-Loop-and-Map) | Scheduler `LAB_1280`, overland renderer |
| Party | [Party and Session](Party-and-Session) | New game, session restart |
| Open items | [Open Questions](Open-Questions) | Unknowns and TODOs |
| Graphics | [GFX Loading](GFX-Loading) | `.32`/`.dat` asset table |
| Data | [dat Files and Formats](dat-Files-and-Formats) | All `.dat` layouts |

## Reading order

New here? Start with [Getting Started](Getting-Started), then [dat Files and Formats](dat-Files-and-Formats).

Editing data? Jump to [MM2ED Editor](MM2ED-Editor).

Tracing combat or scripts? [Combat Overview](Combat-Overview) · [Event Script Opcodes](Event-Script-Opcodes).

## Address rules

- Capstone addresses are code-hunk-relative (segment 0 base 0).
- IRA listing tends to be offset by `+0x20` from Capstone in early code.
- Always verify with raw bytes in `mm2` when labels disagree.

## Source files (in repo)

- `EXTRACTED/mm2.capstone.asm` — Capstone disassembly
- `EXTRACTED/mm2.asm` — IRA listing
- `EXTRACTED/mm2-ANALYSIS.md` — full running narrative → [Full Analysis](Full-Analysis)

---

### See also

| Page | Why |
|------|-----|
| [Getting Started](Getting-Started) | Reading roadmap with diagrams |
| [dat Files and Formats](dat-Files-and-Formats) | All .dat layouts |
| [Full Analysis](Full-Analysis) | Complete narrative |
