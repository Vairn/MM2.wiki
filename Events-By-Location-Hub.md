# Events By Location Hub

> **Navigation:** [Home](Home) - **Data formats** - Events By Location Hub

Hub for all **71** decoded `event.dat` location scripts (tile triggers, bytecode, strings).

## Full index

**[events/README.md](Events-by-Location)** — grouped table (loc, map screen, area name, link to each `loc_*.md`).

Regenerate:

```powershell
python tools\build_event_location_docs.py
```

## Related format docs

| Topic | Doc |
|-------|-----|
| `event.dat` container | [06-event-dat-format.md](event-dat-Format) |
| Script opcodes | [07-event-script-opcodes.md](Event-Script-Opcodes) |
| Collision → VM | [08-event-runtime.md](Event-Runtime) |
| `map.dat` screens | [21-map-dat-format.md](map-dat-Format) |
| Class quests | [37-mount-farview-class-quest-event.md](Mount-Farview-Class-Quest) |

---

### See also

| Page | Why |
|------|-----|
| [Events by Location](Events-by-Location) | Full index + 71 pages |
| [event dat Format](event-dat-Format) | event.dat format |
| [Event Runtime](Event-Runtime) | Collision 0x80 → VM |
