# Events by Location

> **Navigation:** [Home](Home) - **Data formats** - Events by Location

Decoded script pages for all **71** `event.dat` locations (indices **0..70**).
Each file lists tile triggers, bytecode segments, and string table entries.

| Resource | Doc |
|----------|-----|
| `event.dat` container | [`06-event-dat-format.md`](event-dat-Format) |
| Opcode reference | [`07-event-script-opcodes.md`](Event-Script-Opcodes) — **C++ `dispatchOp` is authoritative** |
| Runtime / collision `0x80` | [`08-event-runtime.md`](Event-Runtime) — **`EventRuntime` port map** |
| 60 `map.dat` screens | [`21-map-dat-format.md`](map-dat-Format) |
| Wiki hub (numbered) | [`40-events-by-location.md`](Events-By-Location-Hub) |
| Class quests | [`37-mount-farview-class-quest-event.md`](Mount-Farview-Class-Quest) |

Map screen names follow `editor/src/core/AreaNames.h`. Locations **60..70** are
overlay banks (quests, HoS, castle blobs, meta) — not `map.dat` screens.

## Regenerate

```powershell
python tools\build_event_location_docs.py
```

Decoder: `tools/decode_event.py` · Editor: [`editor/README.md`](MM2ED-Editor) (Events section)


### Towns (map 0–4)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 00 | 0 | Middlegate | [loc_00_middlegate.md](Event-Loc-00-Middlegate) |
| 01 | 1 | Atlantium | [loc_01_atlantium.md](Event-Loc-01-Atlantium) |
| 02 | 2 | Tundara | [loc_02_tundara.md](Event-Loc-02-Tundara) |
| 03 | 3 | Vulcania | [loc_03_vulcania.md](Event-Loc-03-Vulcania) |
| 04 | 4 | Sandsobar | [loc_04_sandsobar.md](Event-Loc-04-Sandsobar) |

### Overland sectors (map 5–16)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 05 | 5 · A1 | A1 | [loc_05_a1.md](Event-Loc-05-A1) |
| 06 | 6 · B1 | B1 | [loc_06_b1.md](Event-Loc-06-B1) |
| 07 | 7 · C1 | C1 | [loc_07_c1.md](Event-Loc-07-C1) |
| 08 | 8 · D1 | D1 | [loc_08_d1.md](Event-Loc-08-D1) |
| 09 | 9 · A2 | A2 | [loc_09_a2.md](Event-Loc-09-A2) |
| 10 | 10 · B2 | B2 | [loc_10_b2.md](Event-Loc-10-B2) |
| 11 | 11 · C2 | C2 | [loc_11_c2.md](Event-Loc-11-C2) |
| 12 | 12 · A3 | A3 | [loc_12_a3.md](Event-Loc-12-A3) |
| 13 | 13 · B3 | B3 | [loc_13_b3.md](Event-Loc-13-B3) |
| 14 | 14 · C3 | C3 | [loc_14_c3.md](Event-Loc-14-C3) |
| 15 | 15 · A4 | A4 | [loc_15_a4.md](Event-Loc-15-A4) |
| 16 | 16 · B4 | B4 | [loc_16_b4.md](Event-Loc-16-B4) |

### Wilderness & dungeons (map 17–32)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 17 | 17 | Middlegate Cavern | [loc_17_middlegate_cavern.md](Event-Loc-17-Middlegate-Cavern) |
| 18 | 18 | Atlantium Cavern | [loc_18_atlantium_cavern.md](Event-Loc-18-Atlantium-Cavern) |
| 19 | 19 | Tundara Cavern | [loc_19_tundara_cavern.md](Event-Loc-19-Tundara-Cavern) |
| 20 | 20 | Vulcania Cavern | [loc_20_vulcania_cavern.md](Event-Loc-20-Vulcania-Cavern) |
| 21 | 21 | Sandsobar Cavern | [loc_21_sandsobar_cavern.md](Event-Loc-21-Sandsobar-Cavern) |
| 22 | 22 | Corak's Cave | [loc_22_corak_s_cave.md](Event-Loc-22-Corak-S-Cave) |
| 23 | 23 | Square Lake Cave | [loc_23_square_lake_cave.md](Event-Loc-23-Square-Lake-Cave) |
| 24 | 24 | Ice Cavern | [loc_24_ice_cavern.md](Event-Loc-24-Ice-Cavern) |
| 25 | 25 | Sarakin's Mine | [loc_25_sarakin_s_mine.md](Event-Loc-25-Sarakin-S-Mine) |
| 26 | 26 | Murray's Cave | [loc_26_murray_s_cave.md](Event-Loc-26-Murray-S-Cave) |
| 27 | 27 | Druid's Cave | [loc_27_druid_s_cave.md](Event-Loc-27-Druid-S-Cave) |
| 28 | 28 | Forbidden Forest Cavern | [loc_28_forbidden_forest_cavern.md](Event-Loc-28-Forbidden-Forest-Cavern) |
| 29 | 29 | Dragon's Dominion | [loc_29_dragon_s_dominion.md](Event-Loc-29-Dragon-S-Dominion) |
| 30 | 30 | Dawn's Mist Bog | [loc_30_dawn_s_mist_bog.md](Event-Loc-30-Dawn-S-Mist-Bog) |
| 31 | 31 | Gemmaker's Cave | [loc_31_gemmaker_s_cave.md](Event-Loc-31-Gemmaker-S-Cave) |
| 32 | 32 | Nomadic Rift | [loc_32_nomadic_rift.md](Event-Loc-32-Nomadic-Rift) |

### Overland sectors (map 33–40)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 33 | 33 · E1 | E1 | [loc_33_e1.md](Event-Loc-33-E1) |
| 34 | 34 · D2 | D2 | [loc_34_d2.md](Event-Loc-34-D2) |
| 35 | 35 · E2 | E2 | [loc_35_e2.md](Event-Loc-35-E2) |
| 36 | 36 · D3 | D3 | [loc_36_d3.md](Event-Loc-36-D3) |
| 37 | 37 · E3 | E3 | [loc_37_e3.md](Event-Loc-37-E3) |
| 38 | 38 · C4 | C4 | [loc_38_c4.md](Event-Loc-38-C4) |
| 39 | 39 · D4 | D4 | [loc_39_d4.md](Event-Loc-39-D4) |
| 40 | 40 · E4 | E4 | [loc_40_e4.md](Event-Loc-40-E4) |

### Elemental planes (map 41–44)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 41 | 41 | Elemental Plane of Air | [loc_41_elemental_plane_of_air.md](Event-Loc-41-Elemental-Plane-Of-Air) |
| 42 | 42 | Elemental Plane of Fire | [loc_42_elemental_plane_of_fire.md](Event-Loc-42-Elemental-Plane-Of-Fire) |
| 43 | 43 | Elemental Plane of Earth | [loc_43_elemental_plane_of_earth.md](Event-Loc-43-Elemental-Plane-Of-Earth) |
| 44 | 44 | Elemental Plane of Water | [loc_44_elemental_plane_of_water.md](Event-Loc-44-Elemental-Plane-Of-Water) |

### Castle basements (map 45–52)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 45 | 45 | Hillstone Dungeon Level 1 | [loc_45_hillstone_dungeon_level_1.md](Event-Loc-45-Hillstone-Dungeon-Level-1) |
| 46 | 46 | Hillstone Dungeon Level 2 | [loc_46_hillstone_dungeon_level_2.md](Event-Loc-46-Hillstone-Dungeon-Level-2) |
| 47 | 47 | Woodhaven Dungeon Level 1 | [loc_47_woodhaven_dungeon_level_1.md](Event-Loc-47-Woodhaven-Dungeon-Level-1) |
| 48 | 48 | Woodhaven Dungeon Level 2 | [loc_48_woodhaven_dungeon_level_2.md](Event-Loc-48-Woodhaven-Dungeon-Level-2) |
| 49 | 49 | Pinehurst Dungeon Level 1 | [loc_49_pinehurst_dungeon_level_1.md](Event-Loc-49-Pinehurst-Dungeon-Level-1) |
| 50 | 50 | Pinehurst Dungeon Level 2 | [loc_50_pinehurst_dungeon_level_2.md](Event-Loc-50-Pinehurst-Dungeon-Level-2) |
| 51 | 51 | Luxus Palace Dungeon Level 1 | [loc_51_luxus_palace_dungeon_level_1.md](Event-Loc-51-Luxus-Palace-Dungeon-Level-1) |
| 52 | 52 | Luxus Palace Dungeon Level 2 | [loc_52_luxus_palace_dungeon_level_2.md](Event-Loc-52-Luxus-Palace-Dungeon-Level-2) |

### Ancients & castles (map 53–59)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 53 | 53 | Ancients (Evil) | [loc_53_ancients_evil.md](Event-Loc-53-Ancients-Evil) |
| 54 | 54 | Ancients (Good) | [loc_54_ancients_good.md](Event-Loc-54-Ancients-Good) |
| 55 | 55 | Hillstone | [loc_55_hillstone.md](Event-Loc-55-Hillstone) |
| 56 | 56 | Woodhaven | [loc_56_woodhaven.md](Event-Loc-56-Woodhaven) |
| 57 | 57 | Pinehurst | [loc_57_pinehurst.md](Event-Loc-57-Pinehurst) |
| 58 | 58 | Luxus Palace Royale | [loc_58_luxus_palace_royale.md](Event-Loc-58-Luxus-Palace-Royale) |
| 59 | 59 | Castle Xabran | [loc_59_castle_xabran.md](Event-Loc-59-Castle-Xabran) |

### Overlay banks (loc 60–70, not map screens)

| Loc | Map | Area | Doc |
|-----|-----|------|-----|
| 60 | — | Quest: Nordon/Nordonna/Corak | [loc_60_quest_nordon_nordonna_corak.md](Event-Loc-60-Quest-Nordon-Nordonna-Corak) |
| 61 | — | Spell/hireling index tables | [loc_61_spell_hireling_index_tables.md](Event-Loc-61-Spell-Hireling-Index-Tables) |
| 62 | — | Side quests (Chris, Gertrude) | [loc_62_side_quests_chris_gertrude.md](Event-Loc-62-Side-Quests-Chris-Gertrude) |
| 63 | — | Castle blob A | [loc_63_castle_blob_a.md](Event-Loc-63-Castle-Blob-A) |
| 64 | — | Lord Haart heirloom | [loc_64_lord_haart_heirloom.md](Event-Loc-64-Lord-Haart-Heirloom) |
| 65 | — | Castle blob B | [loc_65_castle_blob_b.md](Event-Loc-65-Castle-Blob-B) |
| 66 | — | Endgame Corak/Murray/Horvath | [loc_66_endgame_corak_murray_horvath.md](Event-Loc-66-Endgame-Corak-Murray-Horvath) |
| 67 | — | Hall of Spells pool | [loc_67_hall_of_spells_pool.md](Event-Loc-67-Hall-Of-Spells-Pool) |
| 68 | — | Castle blob C | [loc_68_castle_blob_c.md](Event-Loc-68-Castle-Blob-C) |
| 69 | — | Queen Lamanda (Luxus) | [loc_69_queen_lamanda_luxus.md](Event-Loc-69-Queen-Lamanda-Luxus) |
| 70 | — | Meta bank (HoS, bishops, puzzles) | [loc_70_meta_bank_hos_bishops_puzzles.md](Event-Loc-70-Meta-Bank-Hos-Bishops-Puzzles) |

---

### See also

| Page | Why |
|------|-----|
| [Events By Location Hub](Events-By-Location-Hub) | Numbered doc series entry |
| [event dat Format](event-dat-Format) | Container layout |
| [Event Script Opcodes](Event-Script-Opcodes) | Opcode reference |
| [map dat Format](map-dat-Format) | 60 map screens |
| [Mount Farview Class Quest](Mount-Farview-Class-Quest) | Class quests (loc 34) |
