# Might & Magic II — Reverse Engineering

![spellbook](images/book-f00.png)

Amiga **Might and Magic II** reverse-engineering notes: data formats, 68k runtime,
combat, events, graphics codecs, and the MM2ED editor.

## Quick start

| Topic | Page |
|-------|------|
| Project overview | [Overview](Overview) |
| `.dat` format inventory | [dat Files and Formats](dat-Files-and-Formats) |
| Monster abilities | [monsters.dat Format](monsters-dat-Format) |
| Combat engine | [Combat System](Combat-System) |
| Sprite gallery | [Gallery](Gallery) |
| RE tooling | [RE Tools](RE-Tools) |
| Data editor | [MM2ED Editor](MM2ED-Editor) |

## Endianness

MM2 `.dat` multibyte fields are **little-endian on disk**. The 68000 runtime may
byte-swap after load — trace ASM before assuming otherwise.

---
*Wiki synced from [Vairn/MM2](https://github.com/Vairn/MM2). Regenerate with*
*`python wiki/scripts/export-github-wiki.py`.*
