---
title: Monster Variants (Amiga / PC)
---

# Monster combat sprites — Amiga vs PC

**256** named monsters from [`monsters.dat`](/docs/reverse-engineering/16-monster-ability-format)
(picture byte @ `0x15 & 0x7F`).

Each platform column shows the **animated combat sprite** (composed GIF loop).

PC lookup: header entry **`picture_id − 1`**. Empty slots advance to the next
picture (`→ pic NN`). Some slots differ from Amiga (e.g. Mountain Man pic 43).

Slot-level compare: [PC picture ids 01–74](/docs/gallery/pc-index).

<div class="monster-variants-wrap">

| # | Name | Pic | Amiga | CGA | EGA |
|---:|------|----:|-------|-----|-----|
| 0 | Creepy Crawler | 01 | ![](images/gallery/monster-variants/Creepy_Crawler_amiga.gif?v=3) | ![](images/gallery/monster-variants/Creepy_Crawler_cga.gif?v=3) | ![](images/gallery/monster-variants/Creepy_Crawler_ega.gif?v=3) |
| 1 | Giant Beetle | 02 | ![](images/gallery/monster-variants/Giant_Beetle_amiga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Beetle_cga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Beetle_ega.gif?v=3) |
| 2 | Sewer Rat | 04 | ![](images/gallery/monster-variants/Sewer_Rat_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sewer_Rat_cga.gif?v=3) | ![](images/gallery/monster-variants/Sewer_Rat_ega.gif?v=3) |
| 3 | Kobold | 05 | ![](images/gallery/monster-variants/Kobold_amiga.gif?v=3) | ![](images/gallery/monster-variants/Kobold_cga.gif?v=3) | ![](images/gallery/monster-variants/Kobold_ega.gif?v=3) |
| 4 | Old Miser | 07 | ![](images/gallery/monster-variants/Old_Miser_amiga.gif?v=3) | ![](images/gallery/monster-variants/Old_Miser_cga.gif?v=3) | ![](images/gallery/monster-variants/Old_Miser_ega.gif?v=3) |
| 5 | Goblin | 08 | ![](images/gallery/monster-variants/Goblin_amiga.gif?v=3) | ![](images/gallery/monster-variants/Goblin_cga.gif?v=3) | ![](images/gallery/monster-variants/Goblin_ega.gif?v=3) |
| 6 | Cripple | 12 | ![](images/gallery/monster-variants/Cripple_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cripple_cga.gif?v=3) | ![](images/gallery/monster-variants/Cripple_ega.gif?v=3) |
| 7 | Hungry Plant | 27 | ![](images/gallery/monster-variants/Hungry_Plant_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hungry_Plant_cga.gif?v=3) | ![](images/gallery/monster-variants/Hungry_Plant_ega.gif?v=3) |
| 8 | Merchant | 34 | ![](images/gallery/monster-variants/Merchant_amiga.gif?v=3) | ![](images/gallery/monster-variants/Merchant_cga.gif?v=3) | ![](images/gallery/monster-variants/Merchant_ega.gif?v=3) |
| 9 | Mugger | 39 | ![](images/gallery/monster-variants/Mugger_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mugger_cga.gif?v=3) | ![](images/gallery/monster-variants/Mugger_ega.gif?v=3) |
| 10 | Skeleton | 45 | ![](images/gallery/monster-variants/Skeleton_amiga.gif?v=3) | ![](images/gallery/monster-variants/Skeleton_cga.gif?v=3) | ![](images/gallery/monster-variants/Skeleton_ega.gif?v=3) |
| 11 | Flesh Eater | 53 | ![](images/gallery/monster-variants/Flesh_Eater_amiga.gif?v=3) | ![](images/gallery/monster-variants/Flesh_Eater_cga.gif?v=3) | ![](images/gallery/monster-variants/Flesh_Eater_ega.gif?v=3) |
| 12 | Poltergeist | 51 | ![](images/gallery/monster-variants/Poltergeist_amiga.gif?v=3) | ![](images/gallery/monster-variants/Poltergeist_cga.gif?v=3) | ![](images/gallery/monster-variants/Poltergeist_ega.gif?v=3) |
| 13 | Fool | 60 | ![](images/gallery/monster-variants/Fool_amiga.gif?v=3) | ![](images/gallery/monster-variants/Fool_cga.gif?v=3) | ![](images/gallery/monster-variants/Fool_ega.gif?v=3) |
| 14 | Witch's Cat | 19 | ![](images/gallery/monster-variants/Witchs_Cat_amiga.gif?v=3) | ![](images/gallery/monster-variants/Witchs_Cat_cga.gif?v=3) | ![](images/gallery/monster-variants/Witchs_Cat_ega.gif?v=3) |
| 15 | Mini Rex | 26 | ![](images/gallery/monster-variants/Mini_Rex_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mini_Rex_cga.gif?v=3) | ![](images/gallery/monster-variants/Mini_Rex_ega.gif?v=3) |
| 16 | Greedy Snitch | 08 | ![](images/gallery/monster-variants/Greedy_Snitch_amiga.gif?v=3) | ![](images/gallery/monster-variants/Greedy_Snitch_cga.gif?v=3) | ![](images/gallery/monster-variants/Greedy_Snitch_ega.gif?v=3) |
| 17 | Orc | 11 | ![](images/gallery/monster-variants/Orc_amiga.gif?v=3) | ![](images/gallery/monster-variants/Orc_cga.gif?v=3) | ![](images/gallery/monster-variants/Orc_ega.gif?v=3) |
| 18 | Beggar | 12 | ![](images/gallery/monster-variants/Beggar_amiga.gif?v=3) | ![](images/gallery/monster-variants/Beggar_cga.gif?v=3) | ![](images/gallery/monster-variants/Beggar_ega.gif?v=3) |
| 19 | Sludge Beast | 14 | ![](images/gallery/monster-variants/Sludge_Beast_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sludge_Beast_cga.gif?v=3) | ![](images/gallery/monster-variants/Sludge_Beast_ega.gif?v=3) |
| 20 | Blood Sucker | 16 | ![](images/gallery/monster-variants/Blood_Sucker_amiga.gif?v=3) | ![](images/gallery/monster-variants/Blood_Sucker_cga.gif?v=3) | ![](images/gallery/monster-variants/Blood_Sucker_ega.gif?v=3) |
| 21 | Venomous Snake | 20 | ![](images/gallery/monster-variants/Venomous_Snake_amiga.gif?v=3) | ![](images/gallery/monster-variants/Venomous_Snake_cga.gif?v=3) | ![](images/gallery/monster-variants/Venomous_Snake_ega.gif?v=3) |
| 22 | Screaming Pods | 27 | ![](images/gallery/monster-variants/Screaming_Pods_amiga.gif?v=3) | ![](images/gallery/monster-variants/Screaming_Pods_cga.gif?v=3) | ![](images/gallery/monster-variants/Screaming_Pods_ega.gif?v=3) |
| 23 | Man-at-arms | 29 | ![](images/gallery/monster-variants/Man-at-arms_amiga.gif?v=3) | ![](images/gallery/monster-variants/Man-at-arms_cga.gif?v=3) | ![](images/gallery/monster-variants/Man-at-arms_ega.gif?v=3) |
| 24 | Conjurer | 36 | ![](images/gallery/monster-variants/Conjurer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Conjurer_cga.gif?v=3) | ![](images/gallery/monster-variants/Conjurer_ega.gif?v=3) |
| 25 | Neophyte Thief | 38 | ![](images/gallery/monster-variants/Neophyte_Thief_amiga.gif?v=3) | ![](images/gallery/monster-variants/Neophyte_Thief_cga.gif?v=3) | ![](images/gallery/monster-variants/Neophyte_Thief_ega.gif?v=3) |
| 26 | Zombie | 47 | ![](images/gallery/monster-variants/Zombie_amiga.gif?v=3) | ![](images/gallery/monster-variants/Zombie_cga.gif?v=3) | ![](images/gallery/monster-variants/Zombie_ega.gif?v=3) |
| 27 | Brain Eater | 54 | ![](images/gallery/monster-variants/Brain_Eater_amiga.gif?v=3) | ![](images/gallery/monster-variants/Brain_Eater_cga.gif?v=3) | ![](images/gallery/monster-variants/Brain_Eater_ega.gif?v=3) |
| 28 | Inept Wizard | 37 | ![](images/gallery/monster-variants/Inept_Wizard_amiga.gif?v=3) | ![](images/gallery/monster-variants/Inept_Wizard_cga.gif?v=3) | ![](images/gallery/monster-variants/Inept_Wizard_ega.gif?v=3) |
| 29 | Phantasm | 10 | ![](images/gallery/monster-variants/Phantasm_amiga.gif?v=3) | ![](images/gallery/monster-variants/Phantasm_cga.gif?v=3) | ![](images/gallery/monster-variants/Phantasm_ega.gif?v=3) |
| 30 | Sprite | 57 | ![](images/gallery/monster-variants/Sprite_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sprite_cga.gif?v=3) | ![](images/gallery/monster-variants/Sprite_ega.gif?v=3) |
| 31 | Thug Trainee | 39 | ![](images/gallery/monster-variants/Thug_Trainee_amiga.gif?v=3) | ![](images/gallery/monster-variants/Thug_Trainee_cga.gif?v=3) | ![](images/gallery/monster-variants/Thug_Trainee_ega.gif?v=3) |
| 32 | Hypnobeetle | 02 | ![](images/gallery/monster-variants/Hypnobeetle_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hypnobeetle_cga.gif?v=3) | ![](images/gallery/monster-variants/Hypnobeetle_ega.gif?v=3) |
| 33 | Rabid Rodent | 04 | ![](images/gallery/monster-variants/Rabid_Rodent_amiga.gif?v=3) | ![](images/gallery/monster-variants/Rabid_Rodent_cga.gif?v=3) | ![](images/gallery/monster-variants/Rabid_Rodent_ega.gif?v=3) |
| 34 | Gnome Elder | 07 | ![](images/gallery/monster-variants/Gnome_Elder_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gnome_Elder_cga.gif?v=3) | ![](images/gallery/monster-variants/Gnome_Elder_ega.gif?v=3) |
| 35 | Winged Steed | 21 | ![](images/gallery/monster-variants/Winged_Steed_amiga.gif?v=3) | ![](images/gallery/monster-variants/Winged_Steed_cga.gif?v=3) | ![](images/gallery/monster-variants/Winged_Steed_ega.gif?v=3) |
| 36 | Giant Lizard | 26 | ![](images/gallery/monster-variants/Giant_Lizard_amiga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Lizard_cga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Lizard_ega.gif?v=3) |
| 37 | Foot Soldier | 29 | ![](images/gallery/monster-variants/Foot_Soldier_amiga.gif?v=3) | ![](images/gallery/monster-variants/Foot_Soldier_cga.gif?v=3) | ![](images/gallery/monster-variants/Foot_Soldier_ega.gif?v=3) |
| 38 | Ranger | 32 | ![](images/gallery/monster-variants/Ranger_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ranger_cga.gif?v=3) | ![](images/gallery/monster-variants/Ranger_ega.gif?v=3) |
| 39 | Soldier | 33 | ![](images/gallery/monster-variants/Soldier_amiga.gif?v=3) | ![](images/gallery/monster-variants/Soldier_cga.gif?v=3) | ![](images/gallery/monster-variants/Soldier_ega.gif?v=3) |
| 40 | Friar | 34 | ![](images/gallery/monster-variants/Friar_amiga.gif?v=3) | ![](images/gallery/monster-variants/Friar_cga.gif?v=3) | ![](images/gallery/monster-variants/Friar_ega.gif?v=3) |
| 41 | Burglar | 38 | ![](images/gallery/monster-variants/Burglar_amiga.gif?v=3) | ![](images/gallery/monster-variants/Burglar_cga.gif?v=3) | ![](images/gallery/monster-variants/Burglar_ega.gif?v=3) |
| 42 | Killer Cadaver | 50 | ![](images/gallery/monster-variants/Killer_Cadaver_amiga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Cadaver_cga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Cadaver_ega.gif?v=3) |
| 43 | Ghoul | 53 | ![](images/gallery/monster-variants/Ghoul_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ghoul_cga.gif?v=3) | ![](images/gallery/monster-variants/Ghoul_ega.gif?v=3) |
| 44 | Juggler | 60 | ![](images/gallery/monster-variants/Juggler_amiga.gif?v=3) | ![](images/gallery/monster-variants/Juggler_cga.gif?v=3) | ![](images/gallery/monster-variants/Juggler_ega.gif?v=3) |
| 45 | Carnage Spirit | 52 | ![](images/gallery/monster-variants/Carnage_Spirit_amiga.gif?v=3) | ![](images/gallery/monster-variants/Carnage_Spirit_cga.gif?v=3) | ![](images/gallery/monster-variants/Carnage_Spirit_ega.gif?v=3) |
| 46 | Kobold Captain | 05 | ![](images/gallery/monster-variants/Kobold_Captain_amiga.gif?v=3) | ![](images/gallery/monster-variants/Kobold_Captain_cga.gif?v=3) | ![](images/gallery/monster-variants/Kobold_Captain_ega.gif?v=3) |
| 47 | Brainless One | 48 | ![](images/gallery/monster-variants/Brainless_One_amiga.gif?v=3) | ![](images/gallery/monster-variants/Brainless_One_cga.gif?v=3) | ![](images/gallery/monster-variants/Brainless_One_ega.gif?v=3) |
| 48 | Arachnoid | 01 | ![](images/gallery/monster-variants/Arachnoid_amiga.gif?v=3) | ![](images/gallery/monster-variants/Arachnoid_cga.gif?v=3) | ![](images/gallery/monster-variants/Arachnoid_ega.gif?v=3) |
| 49 | Insect Plague | 03 | ![](images/gallery/monster-variants/Insect_Plague_amiga.gif?v=3) | ![](images/gallery/monster-variants/Insect_Plague_cga.gif?v=3) | ![](images/gallery/monster-variants/Insect_Plague_ega.gif?v=3) |
| 50 | Crazed Dwarf | 06 | ![](images/gallery/monster-variants/Crazed_Dwarf_amiga.gif?v=3) | ![](images/gallery/monster-variants/Crazed_Dwarf_cga.gif?v=3) | ![](images/gallery/monster-variants/Crazed_Dwarf_ega.gif?v=3) |
| 51 | Hermit | 07 | ![](images/gallery/monster-variants/Hermit_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hermit_cga.gif?v=3) | ![](images/gallery/monster-variants/Hermit_ega.gif?v=3) |
| 52 | Mutant Swine | 11 | ![](images/gallery/monster-variants/Mutant_Swine_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_Swine_cga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_Swine_ega.gif?v=3) |
| 53 | Swamp Dog | 18 | ![](images/gallery/monster-variants/Swamp_Dog_amiga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Dog_cga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Dog_ega.gif?v=3) |
| 54 | Deadly Rattler | 20 | ![](images/gallery/monster-variants/Deadly_Rattler_amiga.gif?v=3) | ![](images/gallery/monster-variants/Deadly_Rattler_cga.gif?v=3) | ![](images/gallery/monster-variants/Deadly_Rattler_ega.gif?v=3) |
| 55 | Woodsman | 32 | ![](images/gallery/monster-variants/Woodsman_amiga.gif?v=3) | ![](images/gallery/monster-variants/Woodsman_cga.gif?v=3) | ![](images/gallery/monster-variants/Woodsman_ega.gif?v=3) |
| 56 | Ninja | 40 | ![](images/gallery/monster-variants/Ninja_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ninja_cga.gif?v=3) | ![](images/gallery/monster-variants/Ninja_ega.gif?v=3) |
| 57 | Squire | 44 | ![](images/gallery/monster-variants/Squire_amiga.gif?v=3) | ![](images/gallery/monster-variants/Squire_cga.gif?v=3) | ![](images/gallery/monster-variants/Squire_ega.gif?v=3) |
| 58 | Dancing Bones | 45 | ![](images/gallery/monster-variants/Dancing_Bones_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dancing_Bones_cga.gif?v=3) | ![](images/gallery/monster-variants/Dancing_Bones_ega.gif?v=3) |
| 59 | Dancing Dead | 49 | ![](images/gallery/monster-variants/Dancing_Dead_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dancing_Dead_cga.gif?v=3) | ![](images/gallery/monster-variants/Dancing_Dead_ega.gif?v=3) |
| 60 | Cursed Corpse | 50 | ![](images/gallery/monster-variants/Cursed_Corpse_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cursed_Corpse_cga.gif?v=3) | ![](images/gallery/monster-variants/Cursed_Corpse_ega.gif?v=3) |
| 61 | Nasty Witch | 58 | ![](images/gallery/monster-variants/Nasty_Witch_amiga.gif?v=3) | ![](images/gallery/monster-variants/Nasty_Witch_cga.gif?v=3) | ![](images/gallery/monster-variants/Nasty_Witch_ega.gif?v=3) |
| 62 | Super Sprite | 57 | ![](images/gallery/monster-variants/Super_Sprite_amiga.gif?v=3) | ![](images/gallery/monster-variants/Super_Sprite_cga.gif?v=3) | ![](images/gallery/monster-variants/Super_Sprite_ega.gif?v=3) |
| 63 | Cat Corpse | 19 | ![](images/gallery/monster-variants/Cat_Corpse_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cat_Corpse_cga.gif?v=3) | ![](images/gallery/monster-variants/Cat_Corpse_ega.gif?v=3) |
| 64 | Giant Scorpion | 02 | ![](images/gallery/monster-variants/Giant_Scorpion_amiga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Scorpion_cga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Scorpion_ega.gif?v=3) |
| 65 | Killer Bees | 03 | ![](images/gallery/monster-variants/Killer_Bees_amiga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Bees_cga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Bees_ega.gif?v=3) |
| 66 | Minor Demon | 09 | ![](images/gallery/monster-variants/Minor_Demon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Minor_Demon_cga.gif?v=3) | ![](images/gallery/monster-variants/Minor_Demon_ega.gif?v=3) |
| 67 | Hunchback | 12 | ![](images/gallery/monster-variants/Hunchback_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hunchback_cga.gif?v=3) | ![](images/gallery/monster-variants/Hunchback_ega.gif?v=3) |
| 68 | Giant Ogre | 15 | ![](images/gallery/monster-variants/Giant_Ogre_amiga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Ogre_cga.gif?v=3) | ![](images/gallery/monster-variants/Giant_Ogre_ega.gif?v=3) |
| 69 | Werebat | 16 | ![](images/gallery/monster-variants/Werebat_amiga.gif?v=3) | ![](images/gallery/monster-variants/Werebat_cga.gif?v=3) | ![](images/gallery/monster-variants/Werebat_ega.gif?v=3) |
| 70 | Wind Mare | 21 | ![](images/gallery/monster-variants/Wind_Mare_amiga.gif?v=3) | ![](images/gallery/monster-variants/Wind_Mare_cga.gif?v=3) | ![](images/gallery/monster-variants/Wind_Mare_ega.gif?v=3) |
| 71 | Werebull | 22 | ![](images/gallery/monster-variants/Werebull_amiga.gif?v=3) | ![](images/gallery/monster-variants/Werebull_cga.gif?v=3) | ![](images/gallery/monster-variants/Werebull_ega.gif?v=3) |
| 72 | Snapping Spore | 27 | ![](images/gallery/monster-variants/Snapping_Spore_amiga.gif?v=3) | ![](images/gallery/monster-variants/Snapping_Spore_cga.gif?v=3) | ![](images/gallery/monster-variants/Snapping_Spore_ega.gif?v=3) |
| 73 | Cavalier | 31 | ![](images/gallery/monster-variants/Cavalier_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cavalier_cga.gif?v=3) | ![](images/gallery/monster-variants/Cavalier_ega.gif?v=3) |
| 74 | Druid | 36 | ![](images/gallery/monster-variants/Druid_amiga.gif?v=3) | ![](images/gallery/monster-variants/Druid_cga.gif?v=3) | ![](images/gallery/monster-variants/Druid_ega.gif?v=3) |
| 75 | Crazed Native | 42 | ![](images/gallery/monster-variants/Crazed_Native_amiga.gif?v=3) | ![](images/gallery/monster-variants/Crazed_Native_cga.gif?v=3) | ![](images/gallery/monster-variants/Crazed_Native_ega.gif?v=3) |
| 76 | Coffin Creep | 49 | ![](images/gallery/monster-variants/Coffin_Creep_amiga.gif?v=3) | ![](images/gallery/monster-variants/Coffin_Creep_cga.gif?v=3) | ![](images/gallery/monster-variants/Coffin_Creep_ega.gif?v=3) |
| 77 | Gargoyle | 53 | ![](images/gallery/monster-variants/Gargoyle_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gargoyle_cga.gif?v=3) | ![](images/gallery/monster-variants/Gargoyle_ega.gif?v=3) |
| 78 | Vampiric Rat | 04 | ![](images/gallery/monster-variants/Vampiric_Rat_amiga.gif?v=3) | ![](images/gallery/monster-variants/Vampiric_Rat_cga.gif?v=3) | ![](images/gallery/monster-variants/Vampiric_Rat_ega.gif?v=3) |
| 79 | Cursed Slayer | 22 | ![](images/gallery/monster-variants/Cursed_Slayer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cursed_Slayer_cga.gif?v=3) | ![](images/gallery/monster-variants/Cursed_Slayer_ega.gif?v=3) |
| 80 | Viking | 06 | ![](images/gallery/monster-variants/Viking_amiga.gif?v=3) | ![](images/gallery/monster-variants/Viking_cga.gif?v=3) | ![](images/gallery/monster-variants/Viking_ega.gif?v=3) |
| 81 | Gnome | 07 | ![](images/gallery/monster-variants/Gnome_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gnome_cga.gif?v=3) | ![](images/gallery/monster-variants/Gnome_ega.gif?v=3) |
| 82 | Minor Devil | 10 | ![](images/gallery/monster-variants/Minor_Devil_amiga.gif?v=3) | ![](images/gallery/monster-variants/Minor_Devil_cga.gif?v=3) | ![](images/gallery/monster-variants/Minor_Devil_ega.gif?v=3) |
| 83 | Warrior Boar | 11 | ![](images/gallery/monster-variants/Warrior_Boar_amiga.gif?v=3) | ![](images/gallery/monster-variants/Warrior_Boar_cga.gif?v=3) | ![](images/gallery/monster-variants/Warrior_Boar_ega.gif?v=3) |
| 84 | Cockatrice | 17 | ![](images/gallery/monster-variants/Cockatrice_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cockatrice_cga.gif?v=3) | ![](images/gallery/monster-variants/Cockatrice_ega.gif?v=3) |
| 85 | Killer Canine | 18 | ![](images/gallery/monster-variants/Killer_Canine_amiga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Canine_cga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Canine_ega.gif?v=3) |
| 86 | Killer Cobra | 20 | ![](images/gallery/monster-variants/Killer_Cobra_amiga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Cobra_cga.gif?v=3) | ![](images/gallery/monster-variants/Killer_Cobra_ega.gif?v=3) |
| 87 | Champion | 28 | ![](images/gallery/monster-variants/Champion_amiga.gif?v=3) | ![](images/gallery/monster-variants/Champion_cga.gif?v=3) | ![](images/gallery/monster-variants/Champion_ega.gif?v=3) |
| 88 | Gate Keeper | 29 | ![](images/gallery/monster-variants/Gate_Keeper_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gate_Keeper_cga.gif?v=3) | ![](images/gallery/monster-variants/Gate_Keeper_ega.gif?v=3) |
| 89 | Shaman | 34 | ![](images/gallery/monster-variants/Shaman_amiga.gif?v=3) | ![](images/gallery/monster-variants/Shaman_cga.gif?v=3) | ![](images/gallery/monster-variants/Shaman_ega.gif?v=3) |
| 90 | Illusionist | 37 | ![](images/gallery/monster-variants/Illusionist_amiga.gif?v=3) | ![](images/gallery/monster-variants/Illusionist_cga.gif?v=3) | ![](images/gallery/monster-variants/Illusionist_ega.gif?v=3) |
| 91 | Mounted Patrol | 44 | ![](images/gallery/monster-variants/Mounted_Patrol_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mounted_Patrol_cga.gif?v=3) | ![](images/gallery/monster-variants/Mounted_Patrol_ega.gif?v=3) |
| 92 | Night Stalker | 46 | ![](images/gallery/monster-variants/Night_Stalker_amiga.gif?v=3) | ![](images/gallery/monster-variants/Night_Stalker_cga.gif?v=3) | ![](images/gallery/monster-variants/Night_Stalker_ega.gif?v=3) |
| 93 | Wraith | 51 | ![](images/gallery/monster-variants/Wraith_amiga.gif?v=3) | ![](images/gallery/monster-variants/Wraith_cga.gif?v=3) | ![](images/gallery/monster-variants/Wraith_ega.gif?v=3) |
| 94 | Mad Peasant | 12 | ![](images/gallery/monster-variants/Mad_Peasant_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mad_Peasant_cga.gif?v=3) | ![](images/gallery/monster-variants/Mad_Peasant_ega.gif?v=3) |
| 95 | Canine Creep | 05 | ![](images/gallery/monster-variants/Canine_Creep_amiga.gif?v=3) | ![](images/gallery/monster-variants/Canine_Creep_cga.gif?v=3) | ![](images/gallery/monster-variants/Canine_Creep_ega.gif?v=3) |
| 96 | Dinobug | 02 | ![](images/gallery/monster-variants/Dinobug_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dinobug_cga.gif?v=3) | ![](images/gallery/monster-variants/Dinobug_ega.gif?v=3) |
| 97 | Swarming Wasps | 03 | ![](images/gallery/monster-variants/Swarming_Wasps_amiga.gif?v=3) | ![](images/gallery/monster-variants/Swarming_Wasps_cga.gif?v=3) | ![](images/gallery/monster-variants/Swarming_Wasps_ega.gif?v=3) |
| 98 | Leprechaun | 08 | ![](images/gallery/monster-variants/Leprechaun_amiga.gif?v=3) | ![](images/gallery/monster-variants/Leprechaun_cga.gif?v=3) | ![](images/gallery/monster-variants/Leprechaun_ega.gif?v=3) |
| 99 | Flaming Fear | 09 | ![](images/gallery/monster-variants/Flaming_Fear_amiga.gif?v=3) | ![](images/gallery/monster-variants/Flaming_Fear_cga.gif?v=3) | ![](images/gallery/monster-variants/Flaming_Fear_ega.gif?v=3) |
| 100 | Leper | 12 | ![](images/gallery/monster-variants/Leper_amiga.gif?v=3) | ![](images/gallery/monster-variants/Leper_cga.gif?v=3) | ![](images/gallery/monster-variants/Leper_ega.gif?v=3) |
| 101 | Troll | 13 | ![](images/gallery/monster-variants/Troll_amiga.gif?v=3) | ![](images/gallery/monster-variants/Troll_cga.gif?v=3) | ![](images/gallery/monster-variants/Troll_ega.gif?v=3) |
| 102 | Acidic Blob | 14 | ![](images/gallery/monster-variants/Acidic_Blob_amiga.gif?v=3) | ![](images/gallery/monster-variants/Acidic_Blob_cga.gif?v=3) | ![](images/gallery/monster-variants/Acidic_Blob_ega.gif?v=3) |
| 103 | Werewolf | 18 | ![](images/gallery/monster-variants/Werewolf_amiga.gif?v=3) | ![](images/gallery/monster-variants/Werewolf_cga.gif?v=3) | ![](images/gallery/monster-variants/Werewolf_ega.gif?v=3) |
| 104 | Pyro Hydra | 25 | ![](images/gallery/monster-variants/Pyro_Hydra_amiga.gif?v=3) | ![](images/gallery/monster-variants/Pyro_Hydra_cga.gif?v=3) | ![](images/gallery/monster-variants/Pyro_Hydra_ega.gif?v=3) |
| 105 | Castle Guard | 33 | ![](images/gallery/monster-variants/Castle_Guard_amiga.gif?v=3) | ![](images/gallery/monster-variants/Castle_Guard_cga.gif?v=3) | ![](images/gallery/monster-variants/Castle_Guard_ega.gif?v=3) |
| 106 | Thief | 39 | ![](images/gallery/monster-variants/Thief_amiga.gif?v=3) | ![](images/gallery/monster-variants/Thief_cga.gif?v=3) | ![](images/gallery/monster-variants/Thief_ega.gif?v=3) |
| 107 | Warrior Maiden | 42 | ![](images/gallery/monster-variants/Warrior_Maiden_amiga.gif?v=3) | ![](images/gallery/monster-variants/Warrior_Maiden_cga.gif?v=3) | ![](images/gallery/monster-variants/Warrior_Maiden_ega.gif?v=3) |
| 108 | Swamp Thing | 50 | ![](images/gallery/monster-variants/Swamp_Thing_amiga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Thing_cga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Thing_ega.gif?v=3) |
| 109 | Iron Wizard | 59 | ![](images/gallery/monster-variants/Iron_Wizard_amiga.gif?v=3) | ![](images/gallery/monster-variants/Iron_Wizard_cga.gif?v=3) | ![](images/gallery/monster-variants/Iron_Wizard_ega.gif?v=3) |
| 110 | Mutant | 47 | ![](images/gallery/monster-variants/Mutant_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_cga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_ega.gif?v=3) |
| 111 | Strangler | 48 | ![](images/gallery/monster-variants/Strangler_amiga.gif?v=3) | ![](images/gallery/monster-variants/Strangler_cga.gif?v=3) | ![](images/gallery/monster-variants/Strangler_ega.gif?v=3) |
| 112 | Dwarven Knight | 06 | ![](images/gallery/monster-variants/Dwarven_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dwarven_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/Dwarven_Knight_ega.gif?v=3) |
| 113 | Horned Fiend | 10 | ![](images/gallery/monster-variants/Horned_Fiend_amiga.gif?v=3) | ![](images/gallery/monster-variants/Horned_Fiend_cga.gif?v=3) | ![](images/gallery/monster-variants/Horned_Fiend_ega.gif?v=3) |
| 114 | Swamp Beast | 13 | ![](images/gallery/monster-variants/Swamp_Beast_amiga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Beast_cga.gif?v=3) | ![](images/gallery/monster-variants/Swamp_Beast_ega.gif?v=3) |
| 115 | Hill Giant | 15 | ![](images/gallery/monster-variants/Hill_Giant_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hill_Giant_cga.gif?v=3) | ![](images/gallery/monster-variants/Hill_Giant_ega.gif?v=3) |
| 116 | Wyvern | 23 | ![](images/gallery/monster-variants/Wyvern_amiga.gif?v=3) | ![](images/gallery/monster-variants/Wyvern_cga.gif?v=3) | ![](images/gallery/monster-variants/Wyvern_ega.gif?v=3) |
| 117 | Earth Wyrm | 24 | ![](images/gallery/monster-variants/Earth_Wyrm_amiga.gif?v=3) | ![](images/gallery/monster-variants/Earth_Wyrm_cga.gif?v=3) | ![](images/gallery/monster-variants/Earth_Wyrm_ega.gif?v=3) |
| 118 | White Knight | 31 | ![](images/gallery/monster-variants/White_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/White_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/White_Knight_ega.gif?v=3) |
| 119 | Necromancer | 36 | ![](images/gallery/monster-variants/Necromancer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Necromancer_cga.gif?v=3) | ![](images/gallery/monster-variants/Necromancer_ega.gif?v=3) |
| 120 | Mountain Man | 43 | ![](images/gallery/monster-variants/Mountain_Man_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mountain_Man_cga.gif?v=3) | ![](images/gallery/monster-variants/Mountain_Man_ega.gif?v=3) |
| 121 | Gravewalker | 50 | ![](images/gallery/monster-variants/Gravewalker_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gravewalker_cga.gif?v=3) | ![](images/gallery/monster-variants/Gravewalker_ega.gif?v=3) |
| 122 | Phantom | 51 | ![](images/gallery/monster-variants/Phantom_amiga.gif?v=3) | ![](images/gallery/monster-variants/Phantom_cga.gif?v=3) | ![](images/gallery/monster-variants/Phantom_ega.gif?v=3) |
| 123 | Lost Soul | 52 | ![](images/gallery/monster-variants/Lost_Soul_amiga.gif?v=3) | ![](images/gallery/monster-variants/Lost_Soul_cga.gif?v=3) | ![](images/gallery/monster-variants/Lost_Soul_ega.gif?v=3) |
| 124 | Slasher | 53 | ![](images/gallery/monster-variants/Slasher_amiga.gif?v=3) | ![](images/gallery/monster-variants/Slasher_cga.gif?v=3) | ![](images/gallery/monster-variants/Slasher_ega.gif?v=3) |
| 125 | Guardian | 54 | ![](images/gallery/monster-variants/Guardian_amiga.gif?v=3) | ![](images/gallery/monster-variants/Guardian_cga.gif?v=3) | ![](images/gallery/monster-variants/Guardian_ega.gif?v=3) |
| 126 | Seductress | 58 | ![](images/gallery/monster-variants/Seductress_amiga.gif?v=3) | ![](images/gallery/monster-variants/Seductress_cga.gif?v=3) | ![](images/gallery/monster-variants/Seductress_ega.gif?v=3) |
| 127 | Pixie | 57 | ![](images/gallery/monster-variants/Pixie_amiga.gif?v=3) | ![](images/gallery/monster-variants/Pixie_cga.gif?v=3) | ![](images/gallery/monster-variants/Pixie_ega.gif?v=3) |
| 128 | Lightning Bugs | 03 | ![](images/gallery/monster-variants/Lightning_Bugs_amiga.gif?v=3) | ![](images/gallery/monster-variants/Lightning_Bugs_cga.gif?v=3) | ![](images/gallery/monster-variants/Lightning_Bugs_ega.gif?v=3) |
| 129 | Trickster | 08 | ![](images/gallery/monster-variants/Trickster_amiga.gif?v=3) | ![](images/gallery/monster-variants/Trickster_cga.gif?v=3) | ![](images/gallery/monster-variants/Trickster_ega.gif?v=3) |
| 130 | Griffin | 17 | ![](images/gallery/monster-variants/Griffin_amiga.gif?v=3) | ![](images/gallery/monster-variants/Griffin_cga.gif?v=3) | ![](images/gallery/monster-variants/Griffin_ega.gif?v=3) |
| 131 | Pegasus | 21 | ![](images/gallery/monster-variants/Pegasus_amiga.gif?v=3) | ![](images/gallery/monster-variants/Pegasus_cga.gif?v=3) | ![](images/gallery/monster-variants/Pegasus_ega.gif?v=3) |
| 132 | Gorgon | 22 | ![](images/gallery/monster-variants/Gorgon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gorgon_cga.gif?v=3) | ![](images/gallery/monster-variants/Gorgon_ega.gif?v=3) |
| 133 | Cloud Dragon | 23 | ![](images/gallery/monster-variants/Cloud_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cloud_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Cloud_Dragon_ega.gif?v=3) |
| 134 | Troubadour | 28 | ![](images/gallery/monster-variants/Troubadour_amiga.gif?v=3) | ![](images/gallery/monster-variants/Troubadour_cga.gif?v=3) | ![](images/gallery/monster-variants/Troubadour_ega.gif?v=3) |
| 135 | Paladin | 30 | ![](images/gallery/monster-variants/Paladin_amiga.gif?v=3) | ![](images/gallery/monster-variants/Paladin_cga.gif?v=3) | ![](images/gallery/monster-variants/Paladin_ega.gif?v=3) |
| 136 | Elf Warrior | 32 | ![](images/gallery/monster-variants/Elf_Warrior_amiga.gif?v=3) | ![](images/gallery/monster-variants/Elf_Warrior_cga.gif?v=3) | ![](images/gallery/monster-variants/Elf_Warrior_ega.gif?v=3) |
| 137 | Priest | 34 | ![](images/gallery/monster-variants/Priest_amiga.gif?v=3) | ![](images/gallery/monster-variants/Priest_cga.gif?v=3) | ![](images/gallery/monster-variants/Priest_ega.gif?v=3) |
| 138 | Assassin | 40 | ![](images/gallery/monster-variants/Assassin_amiga.gif?v=3) | ![](images/gallery/monster-variants/Assassin_cga.gif?v=3) | ![](images/gallery/monster-variants/Assassin_ega.gif?v=3) |
| 139 | Amazon | 42 | ![](images/gallery/monster-variants/Amazon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Amazon_cga.gif?v=3) | ![](images/gallery/monster-variants/Amazon_ega.gif?v=3) |
| 140 | Grim Reaper | 46 | ![](images/gallery/monster-variants/Grim_Reaper_amiga.gif?v=3) | ![](images/gallery/monster-variants/Grim_Reaper_cga.gif?v=3) | ![](images/gallery/monster-variants/Grim_Reaper_ega.gif?v=3) |
| 141 | Mummy | 49 | ![](images/gallery/monster-variants/Mummy_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mummy_cga.gif?v=3) | ![](images/gallery/monster-variants/Mummy_ega.gif?v=3) |
| 142 | Bonehead | 45 | ![](images/gallery/monster-variants/Bonehead_amiga.gif?v=3) | ![](images/gallery/monster-variants/Bonehead_cga.gif?v=3) | ![](images/gallery/monster-variants/Bonehead_ega.gif?v=3) |
| 143 | Melting Man | 47 | ![](images/gallery/monster-variants/Melting_Man_amiga.gif?v=3) | ![](images/gallery/monster-variants/Melting_Man_cga.gif?v=3) | ![](images/gallery/monster-variants/Melting_Man_ega.gif?v=3) |
| 144 | Demon Soldier | 05 | ![](images/gallery/monster-variants/Demon_Soldier_amiga.gif?v=3) | ![](images/gallery/monster-variants/Demon_Soldier_cga.gif?v=3) | ![](images/gallery/monster-variants/Demon_Soldier_ega.gif?v=3) |
| 145 | Fire Devil | 09 | ![](images/gallery/monster-variants/Fire_Devil_amiga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Devil_cga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Devil_ega.gif?v=3) |
| 146 | Apparition | 10 | ![](images/gallery/monster-variants/Apparition_amiga.gif?v=3) | ![](images/gallery/monster-variants/Apparition_cga.gif?v=3) | ![](images/gallery/monster-variants/Apparition_ega.gif?v=3) |
| 147 | Vampire | 16 | ![](images/gallery/monster-variants/Vampire_amiga.gif?v=3) | ![](images/gallery/monster-variants/Vampire_cga.gif?v=3) | ![](images/gallery/monster-variants/Vampire_ega.gif?v=3) |
| 148 | Frost Dragon | 23 | ![](images/gallery/monster-variants/Frost_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Frost_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Frost_Dragon_ega.gif?v=3) |
| 149 | Dinosaur | 26 | ![](images/gallery/monster-variants/Dinosaur_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dinosaur_cga.gif?v=3) | ![](images/gallery/monster-variants/Dinosaur_ega.gif?v=3) |
| 150 | Avenger | 31 | ![](images/gallery/monster-variants/Avenger_amiga.gif?v=3) | ![](images/gallery/monster-variants/Avenger_cga.gif?v=3) | ![](images/gallery/monster-variants/Avenger_ega.gif?v=3) |
| 151 | Court Bowman | 33 | ![](images/gallery/monster-variants/Court_Bowman_amiga.gif?v=3) | ![](images/gallery/monster-variants/Court_Bowman_cga.gif?v=3) | ![](images/gallery/monster-variants/Court_Bowman_ega.gif?v=3) |
| 152 | Holy Man | 35 | ![](images/gallery/monster-variants/Holy_Man_amiga.gif?v=3) | ![](images/gallery/monster-variants/Holy_Man_cga.gif?v=3) | ![](images/gallery/monster-variants/Holy_Man_ega.gif?v=3) |
| 153 | Court Mage | 37 | ![](images/gallery/monster-variants/Court_Mage_amiga.gif?v=3) | ![](images/gallery/monster-variants/Court_Mage_cga.gif?v=3) | ![](images/gallery/monster-variants/Court_Mage_ega.gif?v=3) |
| 154 | Warlock | 37 | ![](images/gallery/monster-variants/Warlock_amiga.gif?v=3) | ![](images/gallery/monster-variants/Warlock_cga.gif?v=3) | ![](images/gallery/monster-variants/Warlock_ega.gif?v=3) |
| 155 | Barbarian | 42 | ![](images/gallery/monster-variants/Barbarian_amiga.gif?v=3) | ![](images/gallery/monster-variants/Barbarian_cga.gif?v=3) | ![](images/gallery/monster-variants/Barbarian_ega.gif?v=3) |
| 156 | Royal Horseman | 44 | ![](images/gallery/monster-variants/Royal_Horseman_amiga.gif?v=3) | ![](images/gallery/monster-variants/Royal_Horseman_cga.gif?v=3) | ![](images/gallery/monster-variants/Royal_Horseman_ega.gif?v=3) |
| 157 | Court Jester | 60 | ![](images/gallery/monster-variants/Court_Jester_amiga.gif?v=3) | ![](images/gallery/monster-variants/Court_Jester_cga.gif?v=3) | ![](images/gallery/monster-variants/Court_Jester_ega.gif?v=3) |
| 158 | Fire Faery | 57 | ![](images/gallery/monster-variants/Fire_Faery_amiga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Faery_cga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Faery_ega.gif?v=3) |
| 159 | Thug Leader | 39 | ![](images/gallery/monster-variants/Thug_Leader_amiga.gif?v=3) | ![](images/gallery/monster-variants/Thug_Leader_cga.gif?v=3) | ![](images/gallery/monster-variants/Thug_Leader_ega.gif?v=3) |
| 160 | Dino Spider | 01 | ![](images/gallery/monster-variants/Dino_Spider_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dino_Spider_cga.gif?v=3) | ![](images/gallery/monster-variants/Dino_Spider_ega.gif?v=3) |
| 161 | Plant Golem | 13 | ![](images/gallery/monster-variants/Plant_Golem_amiga.gif?v=3) | ![](images/gallery/monster-variants/Plant_Golem_cga.gif?v=3) | ![](images/gallery/monster-variants/Plant_Golem_ega.gif?v=3) |
| 162 | Stone Golem | 15 | ![](images/gallery/monster-variants/Stone_Golem_amiga.gif?v=3) | ![](images/gallery/monster-variants/Stone_Golem_cga.gif?v=3) | ![](images/gallery/monster-variants/Stone_Golem_ega.gif?v=3) |
| 163 | War Eagle | 17 | ![](images/gallery/monster-variants/War_Eagle_amiga.gif?v=3) | ![](images/gallery/monster-variants/War_Eagle_cga.gif?v=3) | ![](images/gallery/monster-variants/War_Eagle_ega.gif?v=3) |
| 164 | Guardian Hound | 18 | ![](images/gallery/monster-variants/Guardian_Hound_amiga.gif?v=3) | ![](images/gallery/monster-variants/Guardian_Hound_cga.gif?v=3) | ![](images/gallery/monster-variants/Guardian_Hound_ega.gif?v=3) |
| 165 | Minotaur | 22 | ![](images/gallery/monster-variants/Minotaur_amiga.gif?v=3) | ![](images/gallery/monster-variants/Minotaur_cga.gif?v=3) | ![](images/gallery/monster-variants/Minotaur_ega.gif?v=3) |
| 166 | Fire Dragon | 24 | ![](images/gallery/monster-variants/Fire_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Dragon_ega.gif?v=3) |
| 167 | Shadow Rogue | 38 | ![](images/gallery/monster-variants/Shadow_Rogue_amiga.gif?v=3) | ![](images/gallery/monster-variants/Shadow_Rogue_cga.gif?v=3) | ![](images/gallery/monster-variants/Shadow_Rogue_ega.gif?v=3) |
| 168 | Crusader | 30 | ![](images/gallery/monster-variants/Crusader_amiga.gif?v=3) | ![](images/gallery/monster-variants/Crusader_cga.gif?v=3) | ![](images/gallery/monster-variants/Crusader_ega.gif?v=3) |
| 169 | Chancellor | 35 | ![](images/gallery/monster-variants/Chancellor_amiga.gif?v=3) | ![](images/gallery/monster-variants/Chancellor_cga.gif?v=3) | ![](images/gallery/monster-variants/Chancellor_ega.gif?v=3) |
| 170 | Ghost | 51 | ![](images/gallery/monster-variants/Ghost_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ghost_cga.gif?v=3) | ![](images/gallery/monster-variants/Ghost_ega.gif?v=3) |
| 171 | Dead Head | 54 | ![](images/gallery/monster-variants/Dead_Head_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dead_Head_cga.gif?v=3) | ![](images/gallery/monster-variants/Dead_Head_ega.gif?v=3) |
| 172 | Enchantress | 58 | ![](images/gallery/monster-variants/Enchantress_amiga.gif?v=3) | ![](images/gallery/monster-variants/Enchantress_cga.gif?v=3) | ![](images/gallery/monster-variants/Enchantress_ega.gif?v=3) |
| 173 | Warbot | 59 | ![](images/gallery/monster-variants/Warbot_amiga.gif?v=3) | ![](images/gallery/monster-variants/Warbot_cga.gif?v=3) | ![](images/gallery/monster-variants/Warbot_ega.gif?v=3) |
| 174 | Stalker | 19 | ![](images/gallery/monster-variants/Stalker_amiga.gif?v=3) | ![](images/gallery/monster-variants/Stalker_cga.gif?v=3) | ![](images/gallery/monster-variants/Stalker_ega.gif?v=3) |
| 175 | Hatchet Man | 43 | ![](images/gallery/monster-variants/Hatchet_Man_amiga.gif?v=3) | ![](images/gallery/monster-variants/Hatchet_Man_cga.gif?v=3) | ![](images/gallery/monster-variants/Hatchet_Man_ega.gif?v=3) |
| 176 | Dwarven Elder | 06 | ![](images/gallery/monster-variants/Dwarven_Elder_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dwarven_Elder_cga.gif?v=3) | ![](images/gallery/monster-variants/Dwarven_Elder_ega.gif?v=3) |
| 177 | Ooze Warrior | 14 | ![](images/gallery/monster-variants/Ooze_Warrior_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ooze_Warrior_cga.gif?v=3) | ![](images/gallery/monster-variants/Ooze_Warrior_ega.gif?v=3) |
| 178 | Roc | 17 | ![](images/gallery/monster-variants/Roc_amiga.gif?v=3) | ![](images/gallery/monster-variants/Roc_cga.gif?v=3) | ![](images/gallery/monster-variants/Roc_ega.gif?v=3) |
| 179 | Dagger Jaw | 20 | ![](images/gallery/monster-variants/Dagger_Jaw_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dagger_Jaw_cga.gif?v=3) | ![](images/gallery/monster-variants/Dagger_Jaw_ega.gif?v=3) |
| 180 | Armored Dragon | 23 | ![](images/gallery/monster-variants/Armored_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Armored_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Armored_Dragon_ega.gif?v=3) |
| 181 | Tyrannosaurus | 26 | ![](images/gallery/monster-variants/Tyrannosaurus_amiga.gif?v=3) | ![](images/gallery/monster-variants/Tyrannosaurus_cga.gif?v=3) | ![](images/gallery/monster-variants/Tyrannosaurus_ega.gif?v=3) |
| 182 | Valiant Knight | 28 | ![](images/gallery/monster-variants/Valiant_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/Valiant_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/Valiant_Knight_ega.gif?v=3) |
| 183 | Endless Knight | 29 | ![](images/gallery/monster-variants/Endless_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/Endless_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/Endless_Knight_ega.gif?v=3) |
| 184 | Archer | 33 | ![](images/gallery/monster-variants/Archer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Archer_cga.gif?v=3) | ![](images/gallery/monster-variants/Archer_ega.gif?v=3) |
| 185 | Wizard | 37 | ![](images/gallery/monster-variants/Wizard_amiga.gif?v=3) | ![](images/gallery/monster-variants/Wizard_cga.gif?v=3) | ![](images/gallery/monster-variants/Wizard_ega.gif?v=3) |
| 186 | Crypt Fiend | 49 | ![](images/gallery/monster-variants/Crypt_Fiend_amiga.gif?v=3) | ![](images/gallery/monster-variants/Crypt_Fiend_cga.gif?v=3) | ![](images/gallery/monster-variants/Crypt_Fiend_ega.gif?v=3) |
| 187 | Phase Spirit | 52 | ![](images/gallery/monster-variants/Phase_Spirit_amiga.gif?v=3) | ![](images/gallery/monster-variants/Phase_Spirit_cga.gif?v=3) | ![](images/gallery/monster-variants/Phase_Spirit_ega.gif?v=3) |
| 188 | Sorceress | 58 | ![](images/gallery/monster-variants/Sorceress_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sorceress_cga.gif?v=3) | ![](images/gallery/monster-variants/Sorceress_ega.gif?v=3) |
| 189 | Mystic Clown | 60 | ![](images/gallery/monster-variants/Mystic_Clown_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mystic_Clown_cga.gif?v=3) | ![](images/gallery/monster-variants/Mystic_Clown_ega.gif?v=3) |
| 190 | Spido Bug | 01 | ![](images/gallery/monster-variants/Spido_Bug_amiga.gif?v=3) | ![](images/gallery/monster-variants/Spido_Bug_cga.gif?v=3) | ![](images/gallery/monster-variants/Spido_Bug_ega.gif?v=3) |
| 191 | Living Dead | 47 | ![](images/gallery/monster-variants/Living_Dead_amiga.gif?v=3) | ![](images/gallery/monster-variants/Living_Dead_cga.gif?v=3) | ![](images/gallery/monster-variants/Living_Dead_ega.gif?v=3) |
| 192 | Devil's Mouse | 04 | ![](images/gallery/monster-variants/Devils_Mouse_amiga.gif?v=3) | ![](images/gallery/monster-variants/Devils_Mouse_cga.gif?v=3) | ![](images/gallery/monster-variants/Devils_Mouse_ega.gif?v=3) |
| 193 | Fire Elemental | 09 | ![](images/gallery/monster-variants/Fire_Elemental_amiga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Elemental_cga.gif?v=3) | ![](images/gallery/monster-variants/Fire_Elemental_ega.gif?v=3) |
| 194 | Air Elemental | 52 | ![](images/gallery/monster-variants/Air_Elemental_amiga.gif?v=3) | ![](images/gallery/monster-variants/Air_Elemental_cga.gif?v=3) | ![](images/gallery/monster-variants/Air_Elemental_ega.gif?v=3) |
| 195 | Mist Rider | 21 | ![](images/gallery/monster-variants/Mist_Rider_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mist_Rider_cga.gif?v=3) | ![](images/gallery/monster-variants/Mist_Rider_ega.gif?v=3) |
| 196 | Magic Serpent | 24 | ![](images/gallery/monster-variants/Magic_Serpent_amiga.gif?v=3) | ![](images/gallery/monster-variants/Magic_Serpent_cga.gif?v=3) | ![](images/gallery/monster-variants/Magic_Serpent_ega.gif?v=3) |
| 197 | Cron Man Trap | 27 | ![](images/gallery/monster-variants/Cron_Man_Trap_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cron_Man_Trap_cga.gif?v=3) | ![](images/gallery/monster-variants/Cron_Man_Trap_ega.gif?v=3) |
| 198 | Dark Knight | 28 | ![](images/gallery/monster-variants/Dark_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dark_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/Dark_Knight_ega.gif?v=3) |
| 199 | Sorcerer | 36 | ![](images/gallery/monster-variants/Sorcerer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sorcerer_cga.gif?v=3) | ![](images/gallery/monster-variants/Sorcerer_ega.gif?v=3) |
| 200 | Kensai | 40 | ![](images/gallery/monster-variants/Kensai_amiga.gif?v=3) | ![](images/gallery/monster-variants/Kensai_cga.gif?v=3) | ![](images/gallery/monster-variants/Kensai_ega.gif?v=3) |
| 201 | Jouster | 44 | ![](images/gallery/monster-variants/Jouster_amiga.gif?v=3) | ![](images/gallery/monster-variants/Jouster_cga.gif?v=3) | ![](images/gallery/monster-variants/Jouster_ega.gif?v=3) |
| 202 | Devil's Envoy | 46 | ![](images/gallery/monster-variants/Devils_Envoy_amiga.gif?v=3) | ![](images/gallery/monster-variants/Devils_Envoy_cga.gif?v=3) | ![](images/gallery/monster-variants/Devils_Envoy_ega.gif?v=3) |
| 203 | Ethereal Being | 52 | ![](images/gallery/monster-variants/Ethereal_Being_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ethereal_Being_cga.gif?v=3) | ![](images/gallery/monster-variants/Ethereal_Being_ega.gif?v=3) |
| 204 | Death's Agent | 54 | ![](images/gallery/monster-variants/Deaths_Agent_amiga.gif?v=3) | ![](images/gallery/monster-variants/Deaths_Agent_cga.gif?v=3) | ![](images/gallery/monster-variants/Deaths_Agent_ega.gif?v=3) |
| 205 | Alien Probe | 59 | ![](images/gallery/monster-variants/Alien_Probe_amiga.gif?v=3) | ![](images/gallery/monster-variants/Alien_Probe_cga.gif?v=3) | ![](images/gallery/monster-variants/Alien_Probe_ega.gif?v=3) |
| 206 | Element Hydra | 25 | ![](images/gallery/monster-variants/Element_Hydra_amiga.gif?v=3) | ![](images/gallery/monster-variants/Element_Hydra_cga.gif?v=3) | ![](images/gallery/monster-variants/Element_Hydra_ega.gif?v=3) |
| 207 | Monster Masher | 48 | ![](images/gallery/monster-variants/Monster_Masher_amiga.gif?v=3) | ![](images/gallery/monster-variants/Monster_Masher_cga.gif?v=3) | ![](images/gallery/monster-variants/Monster_Masher_ega.gif?v=3) |
| 208 | Devil King | 10 | ![](images/gallery/monster-variants/Devil_King_amiga.gif?v=3) | ![](images/gallery/monster-variants/Devil_King_cga.gif?v=3) | ![](images/gallery/monster-variants/Devil_King_ega.gif?v=3) |
| 209 | Titan | 15 | ![](images/gallery/monster-variants/Titan_amiga.gif?v=3) | ![](images/gallery/monster-variants/Titan_cga.gif?v=3) | ![](images/gallery/monster-variants/Titan_ega.gif?v=3) |
| 210 | Ancient Dragon | 24 | ![](images/gallery/monster-variants/Ancient_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Ancient_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Ancient_Dragon_ega.gif?v=3) |
| 211 | Reptoid | 26 | ![](images/gallery/monster-variants/Reptoid_amiga.gif?v=3) | ![](images/gallery/monster-variants/Reptoid_cga.gif?v=3) | ![](images/gallery/monster-variants/Reptoid_ega.gif?v=3) |
| 212 | Cuisinart | 28 | ![](images/gallery/monster-variants/Cuisinart_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cuisinart_cga.gif?v=3) | ![](images/gallery/monster-variants/Cuisinart_ega.gif?v=3) |
| 213 | Holy Warrior | 30 | ![](images/gallery/monster-variants/Holy_Warrior_amiga.gif?v=3) | ![](images/gallery/monster-variants/Holy_Warrior_cga.gif?v=3) | ![](images/gallery/monster-variants/Holy_Warrior_ega.gif?v=3) |
| 214 | Elven Archer | 32 | ![](images/gallery/monster-variants/Elven_Archer_amiga.gif?v=3) | ![](images/gallery/monster-variants/Elven_Archer_cga.gif?v=3) | ![](images/gallery/monster-variants/Elven_Archer_ega.gif?v=3) |
| 215 | High Priest | 35 | ![](images/gallery/monster-variants/High_Priest_amiga.gif?v=3) | ![](images/gallery/monster-variants/High_Priest_cga.gif?v=3) | ![](images/gallery/monster-variants/High_Priest_ega.gif?v=3) |
| 216 | Master Robber | 38 | ![](images/gallery/monster-variants/Master_Robber_amiga.gif?v=3) | ![](images/gallery/monster-variants/Master_Robber_cga.gif?v=3) | ![](images/gallery/monster-variants/Master_Robber_ega.gif?v=3) |
| 217 | Master Ninja | 40 | ![](images/gallery/monster-variants/Master_Ninja_amiga.gif?v=3) | ![](images/gallery/monster-variants/Master_Ninja_cga.gif?v=3) | ![](images/gallery/monster-variants/Master_Ninja_ega.gif?v=3) |
| 218 | Lich Lord | 46 | ![](images/gallery/monster-variants/Lich_Lord_amiga.gif?v=3) | ![](images/gallery/monster-variants/Lich_Lord_cga.gif?v=3) | ![](images/gallery/monster-variants/Lich_Lord_ega.gif?v=3) |
| 219 | Time Lord | 52 | ![](images/gallery/monster-variants/Time_Lord_amiga.gif?v=3) | ![](images/gallery/monster-variants/Time_Lord_cga.gif?v=3) | ![](images/gallery/monster-variants/Time_Lord_ega.gif?v=3) |
| 220 | Orc God | 11 | ![](images/gallery/monster-variants/Orc_God_amiga.gif?v=3) | ![](images/gallery/monster-variants/Orc_God_cga.gif?v=3) | ![](images/gallery/monster-variants/Orc_God_ega.gif?v=3) |
| 221 | Death in a Box | 59 | ![](images/gallery/monster-variants/Death_in_a_Box_amiga.gif?v=3) | ![](images/gallery/monster-variants/Death_in_a_Box_cga.gif?v=3) | ![](images/gallery/monster-variants/Death_in_a_Box_ega.gif?v=3) |
| 222 | Mega Troll | 13 | ![](images/gallery/monster-variants/Mega_Troll_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mega_Troll_cga.gif?v=3) | ![](images/gallery/monster-variants/Mega_Troll_ega.gif?v=3) |
| 223 | Cat from Hell | 19 | ![](images/gallery/monster-variants/Cat_from_Hell_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cat_from_Hell_cga.gif?v=3) | ![](images/gallery/monster-variants/Cat_from_Hell_ega.gif?v=3) |
| 224 | Earth Elementl | 54 | ![](images/gallery/monster-variants/Earth_Elementl_amiga.gif?v=3) | ![](images/gallery/monster-variants/Earth_Elementl_cga.gif?v=3) | ![](images/gallery/monster-variants/Earth_Elementl_ega.gif?v=3) |
| 225 | Water Elementl | 14 | ![](images/gallery/monster-variants/Water_Elementl_amiga.gif?v=3) | ![](images/gallery/monster-variants/Water_Elementl_cga.gif?v=3) | ![](images/gallery/monster-variants/Water_Elementl_ega.gif?v=3) |
| 226 | Gnasher | 55 | ![](images/gallery/monster-variants/Gnasher_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gnasher_cga.gif?v=3) | ![](images/gallery/monster-variants/Gnasher_ega.gif?v=3) |
| 227 | Chomper | 55 | ![](images/gallery/monster-variants/Chomper_amiga.gif?v=3) | ![](images/gallery/monster-variants/Chomper_cga.gif?v=3) | ![](images/gallery/monster-variants/Chomper_ega.gif?v=3) |
| 228 | Mutant Fish | 55 | ![](images/gallery/monster-variants/Mutant_Fish_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_Fish_cga.gif?v=3) | ![](images/gallery/monster-variants/Mutant_Fish_ega.gif?v=3) |
| 229 | Sea Monster | 55 | ![](images/gallery/monster-variants/Sea_Monster_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sea_Monster_cga.gif?v=3) | ![](images/gallery/monster-variants/Sea_Monster_ega.gif?v=3) |
| 230 | Aquasaurus | 55 | ![](images/gallery/monster-variants/Aquasaurus_amiga.gif?v=3) | ![](images/gallery/monster-variants/Aquasaurus_cga.gif?v=3) | ![](images/gallery/monster-variants/Aquasaurus_ega.gif?v=3) |
| 231 | Cosmic Sludge | 14 | ![](images/gallery/monster-variants/Cosmic_Sludge_amiga.gif?v=3) | ![](images/gallery/monster-variants/Cosmic_Sludge_cga.gif?v=3) | ![](images/gallery/monster-variants/Cosmic_Sludge_ega.gif?v=3) |
| 232 | Sarakin | 51 | ![](images/gallery/monster-variants/Sarakin_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sarakin_cga.gif?v=3) | ![](images/gallery/monster-variants/Sarakin_ega.gif?v=3) |
| 233 | The Long One | 24 | ![](images/gallery/monster-variants/The_Long_One_amiga.gif?v=3) | ![](images/gallery/monster-variants/The_Long_One_cga.gif?v=3) | ![](images/gallery/monster-variants/The_Long_One_ega.gif?v=3) |
| 234 | Spaz Twit | 28 | ![](images/gallery/monster-variants/Spaz_Twit_amiga.gif?v=3) | ![](images/gallery/monster-variants/Spaz_Twit_cga.gif?v=3) | ![](images/gallery/monster-variants/Spaz_Twit_ega.gif?v=3) |
| 235 | The Snowbeast | 53 | ![](images/gallery/monster-variants/The_Snowbeast_amiga.gif?v=3) | ![](images/gallery/monster-variants/The_Snowbeast_cga.gif?v=3) | ![](images/gallery/monster-variants/The_Snowbeast_ega.gif?v=3) |
| 236 | Bozorc the Orc | 11 | ![](images/gallery/monster-variants/Bozorc_the_Orc_amiga.gif?v=3) | ![](images/gallery/monster-variants/Bozorc_the_Orc_cga.gif?v=3) | ![](images/gallery/monster-variants/Bozorc_the_Orc_ega.gif?v=3) |
| 237 | Brutal Bruno | 43 | ![](images/gallery/monster-variants/Brutal_Bruno_amiga.gif?v=3) | ![](images/gallery/monster-variants/Brutal_Bruno_cga.gif?v=3) | ![](images/gallery/monster-variants/Brutal_Bruno_ega.gif?v=3) |
| 238 | Death Spider | 01 | ![](images/gallery/monster-variants/Death_Spider_amiga.gif?v=3) | ![](images/gallery/monster-variants/Death_Spider_cga.gif?v=3) | ![](images/gallery/monster-variants/Death_Spider_ega.gif?v=3) |
| 239 | Dread Knight | 44 | ![](images/gallery/monster-variants/Dread_Knight_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dread_Knight_cga.gif?v=3) | ![](images/gallery/monster-variants/Dread_Knight_ega.gif?v=3) |
| 240 | Baron Wilfrey | 31 | ![](images/gallery/monster-variants/Baron_Wilfrey_amiga.gif?v=3) | ![](images/gallery/monster-variants/Baron_Wilfrey_cga.gif?v=3) | ![](images/gallery/monster-variants/Baron_Wilfrey_ega.gif?v=3) |
| 241 | Mist Warrior | 28 | ![](images/gallery/monster-variants/Mist_Warrior_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mist_Warrior_cga.gif?v=3) | ![](images/gallery/monster-variants/Mist_Warrior_ega.gif?v=3) |
| 242 | Queen Beetle | 02 | ![](images/gallery/monster-variants/Queen_Beetle_amiga.gif?v=3) | ![](images/gallery/monster-variants/Queen_Beetle_cga.gif?v=3) | ![](images/gallery/monster-variants/Queen_Beetle_ega.gif?v=3) |
| 243 | Serpent King | 24 | ![](images/gallery/monster-variants/Serpent_King_amiga.gif?v=3) | ![](images/gallery/monster-variants/Serpent_King_cga.gif?v=3) | ![](images/gallery/monster-variants/Serpent_King_ega.gif?v=3) |
| 244 | Dragon Lord | 23 | ![](images/gallery/monster-variants/Dragon_Lord_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dragon_Lord_cga.gif?v=3) | ![](images/gallery/monster-variants/Dragon_Lord_ega.gif?v=3) |
| 245 | Mandagual | 29 | ![](images/gallery/monster-variants/Mandagual_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mandagual_cga.gif?v=3) | ![](images/gallery/monster-variants/Mandagual_ega.gif?v=3) |
| 246 | Lucky Dog | 18 | ![](images/gallery/monster-variants/Lucky_Dog_amiga.gif?v=3) | ![](images/gallery/monster-variants/Lucky_Dog_cga.gif?v=3) | ![](images/gallery/monster-variants/Lucky_Dog_ega.gif?v=3) |
| 247 | The Horvath | 10 | ![](images/gallery/monster-variants/The_Horvath_amiga.gif?v=3) | ![](images/gallery/monster-variants/The_Horvath_cga.gif?v=3) | ![](images/gallery/monster-variants/The_Horvath_ega.gif?v=3) |
| 248 | Orb Guardian | 15 | ![](images/gallery/monster-variants/Orb_Guardian_amiga.gif?v=3) | ![](images/gallery/monster-variants/Orb_Guardian_cga.gif?v=3) | ![](images/gallery/monster-variants/Orb_Guardian_ega.gif?v=3) |
| 249 | Dawn | 58 | ![](images/gallery/monster-variants/Dawn_amiga.gif?v=3) | ![](images/gallery/monster-variants/Dawn_cga.gif?v=3) | ![](images/gallery/monster-variants/Dawn_ega.gif?v=3) |
| 250 | Mega Dragon | 26 | ![](images/gallery/monster-variants/Mega_Dragon_amiga.gif?v=3) | ![](images/gallery/monster-variants/Mega_Dragon_cga.gif?v=3) | ![](images/gallery/monster-variants/Mega_Dragon_ega.gif?v=3) |
| 251 | Shalwend | 52 | ![](images/gallery/monster-variants/Shalwend_amiga.gif?v=3) | ![](images/gallery/monster-variants/Shalwend_cga.gif?v=3) | ![](images/gallery/monster-variants/Shalwend_ega.gif?v=3) |
| 252 | Pyrannaste | 09 | ![](images/gallery/monster-variants/Pyrannaste_amiga.gif?v=3) | ![](images/gallery/monster-variants/Pyrannaste_cga.gif?v=3) | ![](images/gallery/monster-variants/Pyrannaste_ega.gif?v=3) |
| 253 | Acwalandar | 14 | ![](images/gallery/monster-variants/Acwalandar_amiga.gif?v=3) | ![](images/gallery/monster-variants/Acwalandar_cga.gif?v=3) | ![](images/gallery/monster-variants/Acwalandar_ega.gif?v=3) |
| 254 | Gralkor | 54 | ![](images/gallery/monster-variants/Gralkor_amiga.gif?v=3) | ![](images/gallery/monster-variants/Gralkor_cga.gif?v=3) | ![](images/gallery/monster-variants/Gralkor_ega.gif?v=3) |
| 255 | Sheltem | 10 | ![](images/gallery/monster-variants/Sheltem_amiga.gif?v=3) | ![](images/gallery/monster-variants/Sheltem_cga.gif?v=3) | ![](images/gallery/monster-variants/Sheltem_ega.gif?v=3) |

</div>
