# Monsters (`monsters.dat`)

All named combat monsters from **`monsters.dat`** (256 × 26 bytes). Sprite animations: [Monster-Sprites](Monster-Sprites). Record layout: [monsters.dat Format](monsters-dat-Format).

HP / XP / AC / damage are decoded with the same formulas as MM2ED (unpacker asm `0x4C8E`). Treasure byte `0x10` is a reward *tier* pack (gold tier, gem flag, item-drop level — actual gold uses RNG at asm `0x10B74`).

## Monster index

| # | Name | Sprite | HP | XP | AC | Dmg | Large | Group attack | Single effect | Friends | Flags |
|---|------|--------|----|----|----|-----|-------|--------------|---------------|---------|-------|
| 0 | Creepy Crawler | `01.anm` | 5 | 150 | 4 | 6 | no | sprays poison | Poison | 6 | single+ |
| 1 | Giant Beetle | `02.anm` | 10 | 200 | 7 | 10 | no | sprays poison | nothing | 6 | — |
| 2 | Sewer Rat | `04.anm` | 8 | 150 | 2 | 12 | no | sprays poison | Disease | 8 | multiplies, single+ |
| 3 | Kobold | `05.anm` | 8 | 200 | 6 | 6 | no | sprays poison | nothing | 10 | multiplies |
| 4 | Old Miser | `07.anm` | 1 | 60 | 4 | 4 | no | casts a curse | nothing | 4 | — |
| 5 | Goblin | `08.anm` | 6 | 200 | 6 | 12 | no | sprays poison | nothing | 12 | multiplies |
| 6 | Cripple | `12.anm` | 1 | 60 | 1 | 4 | no | sprays poison | Disease | 10 | single+ |
| 7 | Hungry Plant | `27.anm` | 10 | 300 | 4 | 15 | yes | sprays poison | Poison | 6 | single+ |
| 8 | Merchant | `34.anm` | 6 | 120 | 5 | 8 | no | sprays poison | nothing | 4 | multiplies |
| 9 | Mugger | `39.anm` | 10 | 300 | 6 | 6 | no | sprays poison | loose gold | 8 | multiplies |
| 10 | Skeleton | `45.anm` | 6 | 200 | 5 | 8 | no | sprays poison | nothing | 12 | undead |
| 11 | Flesh Eater | `53.anm` | 6 | 200 | 4 | 6 | no | sprays poison | Disease | 8 | undead, single+ |
| 12 | Poltergeist | `51.anm` | 8 | 250 | 6 | 4 | no | sprays poison | nothing | 10 | undead |
| 13 | Fool | `60.anm` | 6 | 150 | 4 | 6 | no | sleep | nothing | 6 | — |
| 14 | Witch's Cat | `19.anm` | 4 | 150 | 3 | 6 | no | sprays poison | nothing | 6 | — |
| 15 | Mini Rex | `26.anm` | 10 | 250 | 6 | 12 | no | sprays poison | nothing | 4 | — |
| 16 | Greedy Snitch | `08.anm` | 12 | 150 | 4 | 8 | no | sprays poison | Steals food | 8 | — |
| 17 | Orc | `11.anm` | 20 | 250 | 6 | 15 | no | sprays poison | nothing | 8 | archer, multiplies |
| 18 | Beggar | `12.anm` | 10 | 250 | 4 | 6 | no | sprays poison | loose gems | 12 | — |
| 19 | Sludge Beast | `14.anm` | 20 | 400 | 4 | 6 | yes | sprays acid | Poison | 6 | single+ |
| 20 | Blood Sucker | `16.anm` | 1 | 300 | 10 | 4 | no | sprays poison | loose 1 level | 10 | single+ |
| 21 | Venomous Snake | `20.anm` | 12 | 300 | 3 | 10 | no | sprays poison | Poison | 4 | single+ |
| 22 | Screaming Pods | `27.anm` | 15 | 400 | 4 | 8 | no | sprays poison | Paralyse | 4 | single+ |
| 23 | Man-at-arms | `29.anm` | 20 | 400 | 9 | 16 | no | sprays poison | nothing | 5 | archer |
| 24 | Conjurer | `36.anm` | 12 | 250 | 3 | 5 | no | energy blast | nothing | 5 | — |
| 25 | Neophyte Thief | `38.anm` | 14 | 250 | 6 | 6 | no | sprays poison | loose gold | 6 | — |
| 26 | Zombie | `47.anm` | 20 | 400 | 7 | 8 | no | sprays poison | Disease | 8 | undead, single+ |
| 27 | Brain Eater | `54.anm` | 10 | 300 | 5 | 10 | no | sleep | Sleep | 4 | undead, single+ |
| 28 | Inept Wizard | `37.anm` | 2 | 200 | 2 | 6 | no | lightning bolts | nothing | 4 | — |
| 29 | Phantasm | `10.anm` | 12 | 400 | 7 | 20 | no | sprays poison | nothing | 6 | undead |
| 30 | Sprite | `57.anm` | 12 | 300 | 8 | 6 | no | casts a curse | nothing | 6 | — |
| 31 | Thug Trainee | `39.anm` | 18 | 300 | 7 | 9 | no | sprays poison | nothing | 8 | archer, multiplies |
| 32 | Hypnobeetle | `02.anm` | 20 | 600 | 8 | 10 | no | sleep | Poison | 6 | single+ |
| 33 | Rabid Rodent | `04.anm` | 20 | 400 | 3 | 10 | no | sprays poison | Disease | 6 | single+ |
| 34 | Gnome Elder | `07.anm` | 20 | 700 | 4 | 8 | no | pain | nothing | 3 | — |
| 35 | Winged Steed | `21.anm` | 30 | 800 | 6 | 8 | no | breathes fire | nothing | 8 | — |
| 36 | Giant Lizard | `26.anm` | 40 | 800 | 8 | 25 | no | sprays poison | nothing | 12 | — |
| 37 | Foot Soldier | `29.anm` | 35 | 500 | 10 | 12 | no | sprays poison | nothing | 10 | — |
| 38 | Ranger | `32.anm` | 28 | 600 | 7 | 6 | no | sprays poison | nothing | 8 | archer |
| 39 | Soldier | `33.anm` | 25 | 400 | 8 | 10 | no | sprays poison | nothing | 12 | archer |
| 40 | Friar | `34.anm` | 20 | 400 | 3 | 8 | no | energy blast | nothing | 6 | — |
| 41 | Burglar | `38.anm` | 22 | 600 | 5 | 7 | no | sprays poison | loose all Gold | 4 | — |
| 42 | Killer Cadaver | `50.anm` | 30 | 700 | 6 | 6 | no | explodes | Disease | 6 | undead, single+ |
| 43 | Ghoul | `53.anm` | 25 | 700 | 7 | 8 | yes | sprays poison | Paralyse | 12 | undead, single+ |
| 44 | Juggler | `60.anm` | 20 | 1500 | 4 | 6 | no | juggles party | nothing | 6 | archer |
| 45 | Carnage Spirit | `52.anm` | 25 | 1000 | 8 | 8 | no | sprays poison | loose 1 level | 5 | undead, single+ |
| 46 | Kobold Captain | `05.anm` | 28 | 600 | 8 | 10 | no | sprays poison | nothing | 6 | archer, multiplies |
| 47 | Brainless One | `48.anm` | 20 | 500 | 6 | 8 | no | sprays poison | nothing | 8 | — |
| 48 | Arachnoid | `01.anm` | 45 | 700 | 8 | 15 | no | sprays poison | Poison | 6 | single+ |
| 49 | Insect Plague | `03.anm` | 35 | 700 | 5 | 2 | no | swarms | nothing | 4 | — |
| 50 | Crazed Dwarf | `06.anm` | 45 | 1200 | 7 | 20 | no | frenzies | nothing | 8 | — |
| 51 | Hermit | `07.anm` | 30 | 500 | 9 | 15 | no | sprays poison | Steals an Item | 3 | single+ |
| 52 | Mutant Swine | `11.anm` | 50 | 800 | 8 | 15 | no | sprays poison | nothing | 10 | — |
| 53 | Swamp Dog | `18.anm` | 40 | 600 | 7 | 20 | no | sprays poison | Disease | 10 | single+ |
| 54 | Deadly Rattler | `20.anm` | 40 | 600 | 5 | 30 | no | sprays poison | Poison | 4 | single+ |
| 55 | Woodsman | `32.anm` | 50 | 1000 | 10 | 20 | no | sprays poison | nothing | 20 | archer, multiplies |
| 56 | Ninja | `40.anm` | 35 | 1200 | 15 | 12 | no | sprays poison | Assassinates | 4 | archer, single+ |
| 57 | Squire | `44.anm` | 40 | 900 | 10 | 15 | no | sprays poison | nothing | 4 | — |
| 58 | Dancing Bones | `45.anm` | 35 | 500 | 4 | 10 | no | sprays poison | nothing | 10 | undead |
| 59 | Dancing Dead | `49.anm` | 45 | 700 | 6 | 16 | yes | sprays poison | Disease | 6 | undead, single+ |
| 60 | Cursed Corpse | `50.anm` | 60 | 1200 | 8 | 10 | no | sprays poison | Curse | 8 | undead, single+ |
| 61 | Nasty Witch | `58.anm` | 38 | 800 | 7 | 12 | no | pain | nothing | 2 | — |
| 62 | Super Sprite | `57.anm` | 40 | 1000 | 10 | 15 | no | casts a curse | Curse | 6 | multiplies, single+ |
| 63 | Cat Corpse | `19.anm` | 40 | 600 | 10 | 18 | no | sprays poison | nothing | 6 | undead |
| 64 | Giant Scorpion | `02.anm` | 60 | 1300 | 11 | 20 | no | sprays poison | Poison | 10 | single+ |
| 65 | Killer Bees | `03.anm` | 40 | 1300 | 9 | 4 | no | swarms | Poison | 4 | single+ |
| 66 | Minor Demon | `09.anm` | 50 | 1200 | 13 | 20 | no | energy blast | nothing | 8 | multiplies |
| 67 | Hunchback | `12.anm` | 35 | 900 | 3 | 12 | no | sprays poison | nothing | 20 | — |
| 68 | Giant Ogre | `15.anm` | 70 | 1500 | 8 | 50 | no | sprays poison | nothing | 6 | — |
| 69 | Werebat | `16.anm` | 35 | 800 | 13 | 10 | yes | sprays poison | Disease | 15 | single+ |
| 70 | Wind Mare | `21.anm` | 50 | 1000 | 15 | 12 | no | sprays poison | Sleep | 4 | — |
| 71 | Werebull | `22.anm` | 62 | 1100 | 10 | 50 | yes | sprays poison | Disease | 4 | single+ |
| 72 | Snapping Spore | `27.anm` | 40 | 900 | 6 | 25 | no | explodes | nothing | 4 | — |
| 73 | Cavalier | `31.anm` | 70 | 1400 | 17 | 20 | no | sprays poison | nothing | 3 | archer |
| 74 | Druid | `36.anm` | 40 | 800 | 9 | 12 | no | silence | nothing | 4 | — |
| 75 | Crazed Native | `42.anm` | 30 | 1000 | 8 | 15 | no | frenzies | nothing | 30 | — |
| 76 | Coffin Creep | `49.anm` | 50 | 1100 | 6 | 10 | no | drains magic | nothing | 10 | undead |
| 77 | Gargoyle | `53.anm` | 50 | 1200 | 10 | 13 | no | sprays poison | Paralyse | 12 | single+ |
| 78 | Vampiric Rat | `04.anm` | 45 | 1100 | 9 | 14 | no | sprays poison | nothing | 10 | multiplies |
| 79 | Cursed Slayer | `22.anm` | 50 | 1200 | 13 | 18 | no | sprays poison | Curse | 6 | archer, single+ |
| 80 | Viking | `06.anm` | 80 | 2100 | 14 | 30 | no | sprays poison | nothing | 6 | — |
| 81 | Gnome | `07.anm` | 40 | 1300 | 10 | 12 | no | sprays poison | loose gold | 20 | multiplies |
| 82 | Minor Devil | `10.anm` | 60 | 2400 | 16 | 40 | no | fireballs | nothing | 8 | — |
| 83 | Warrior Boar | `11.anm` | 60 | 1900 | 11 | 30 | no | sprays poison | nothing | 6 | — |
| 84 | Cockatrice | `17.anm` | 50 | 2200 | 10 | 20 | no | sprays poison | Stones | 4 | single+ |
| 85 | Killer Canine | `18.anm` | 50 | 2000 | 13 | 50 | no | sprays poison | nothing | 10 | — |
| 86 | Killer Cobra | `20.anm` | 50 | 1600 | 10 | 80 | no | sprays poison | Poison | 3 | single+ |
| 87 | Champion | `28.anm` | 80 | 2700 | 20 | 30 | no | sprays poison | nothing | 4 | archer |
| 88 | Gate Keeper | `29.anm` | 60 | 2100 | 15 | 40 | yes | sprays poison | nothing | 4 | — |
| 89 | Shaman | `34.anm` | 45 | 1800 | 8 | 12 | no | paralyze | nothing | 4 | — |
| 90 | Illusionist | `37.anm` | 45 | 2100 | 11 | 10 | no | drains spell level | loose gems | 8 | — |
| 91 | Mounted Patrol | `44.anm` | 70 | 2800 | 22 | 25 | no | sprays poison | nothing | 12 | archer, multiplies |
| 92 | Night Stalker | `46.anm` | 60 | 1900 | 14 | 30 | no | sprays poison | loose 1 level | 6 | undead, single+ |
| 93 | Wraith | `51.anm` | 50 | 3000 | 10 | 18 | no | sprays poison | gives you Personality | 10 | undead, single+ |
| 94 | Mad Peasant | `12.anm` | 60 | 2500 | 13 | 30 | no | frenzies | nothing | 12 | multiplies |
| 95 | Canine Creep | `05.anm` | 64 | 2400 | 15 | 20 | no | sprays poison | nothing | 6 | multiplies |
| 96 | Dinobug | `02.anm` | 100 | 2000 | 10 | 80 | no | sprays poison | nothing | 2 | — |
| 97 | Swarming Wasps | `03.anm` | 50 | 3000 | 15 | 5 | no | swarms | Poison | 5 | single+ |
| 98 | Leprechaun | `08.anm` | 40 | 4000 | 28 | 20 | no | vaporizes valuables | loose all Gold | 2 | — |
| 99 | Flaming Fear | `09.anm` | 70 | 3200 | 18 | 20 | yes | breathes fire | nothing | 8 | — |
| 100 | Leper | `12.anm` | 40 | 1500 | 5 | 10 | no | sprays poison | Disease | 100 | multiplies, single+ |
| 101 | Troll | `13.anm` | 70 | 4000 | 13 | 30 | yes | sprays poison | nothing | 10 | — |
| 102 | Acidic Blob | `14.anm` | 60 | 2100 | 15 | 30 | yes | sprays acid | nothing | 6 | — |
| 103 | Werewolf | `18.anm` | 70 | 3200 | 17 | 25 | yes | sprays poison | Disease | 4 | single+ |
| 104 | Pyro Hydra | `25.anm` | 80 | 5000 | 15 | 50 | no | breathes fire | nothing | 2 | — |
| 105 | Castle Guard | `33.anm` | 70 | 2600 | 17 | 32 | no | sprays poison | nothing | 15 | archer, multiplies |
| 106 | Thief | `39.anm` | 50 | 2800 | 16 | 16 | no | sprays poison | Loose all Gems | 6 | archer, multiplies, single+ |
| 107 | Warrior Maiden | `42.anm` | 50 | 5000 | 19 | 20 | no | sprays poison | nothing | 15 | — |
| 108 | Swamp Thing | `50.anm` | 70 | 4000 | 11 | 40 | yes | sprays poison | Disease | 4 | single+ |
| 109 | Iron Wizard | `59.anm` | 80 | 5000 | 21 | 30 | no | fireballs | nothing | 3 | — |
| 110 | Mutant | `47.anm` | 70 | 3200 | 16 | 30 | yes | energy blast | nothing | 8 | — |
| 111 | Strangler | `48.anm` | 80 | 4000 | 18 | 25 | no | paralyze | Collapse | 4 | single+ |
| 112 | Dwarven Knight | `06.anm` | 100 | 5000 | 23 | 30 | no | sprays poison | nothing | 4 | archer |
| 113 | Horned Fiend | `10.anm` | 80 | 6000 | 18 | 20 | no | gazes | Halves all Stats | 8 | single+ |
| 114 | Swamp Beast | `13.anm` | 100 | 5000 | 11 | 19 | yes | sprays acid | nothing | 4 | — |
| 115 | Hill Giant | `15.anm` | 120 | 5000 | 17 | 70 | no | sprays poison | nothing | 6 | archer |
| 116 | Wyvern | `23.anm` | 100 | 5000 | 15 | 40 | no | sprays poison | Poison | 12 | single+ |
| 117 | Earth Wyrm | `24.anm` | 130 | 7000 | 19 | 60 | no | breathes fire | nothing | 4 | — |
| 118 | White Knight | `31.anm` | 100 | 8000 | 18 | 32 | no | sprays poison | nothing | 3 | archer |
| 119 | Necromancer | `36.anm` | 60 | 5000 | 13 | 15 | no | fingers of death | nothing | 3 | — |
| 120 | Mountain Man | `43.anm` | 90 | 4000 | 11 | 23 | no | sprays poison | nothing | 20 | archer |
| 121 | Gravewalker | `50.anm` | 70 | 5000 | 15 | 20 | no | sprays poison | loose experience levels | 6 | undead, single+ |
| 122 | Phantom | `51.anm` | 64 | 6000 | 19 | 30 | no | drains magic | Spell points loose all | 4 | undead, single+ |
| 123 | Lost Soul | `52.anm` | 80 | 6000 | 18 | 25 | no | drains spell level | Ages (non perm) | 2 | undead, single+ |
| 124 | Slasher | `53.anm` | 60 | 6000 | 11 | 20 | yes | sprays poison | Assassinates | 8 | undead |
| 125 | Guardian | `54.anm` | 150 | 8000 | 13 | 50 | no | breathes gas | nothing | 4 | — |
| 126 | Seductress | `58.anm` | 60 | 8000 | 9 | 10 | no | paralyze | Paralyse | 2 | single+ |
| 127 | Pixie | `57.anm` | 90 | 6000 | 20 | 30 | no | casts a curse | Loose all Gems | 6 | single+ |
| 128 | Lightning Bugs | `03.anm` | 80 | 9000 | 19 | 10 | no | breathes lightning | nothing | 4 | — |
| 129 | Trickster | `08.anm` | 90 | 7000 | 19 | 20 | no | sprays poison | Loose all Gems | 3 | — |
| 130 | Griffin | `17.anm` | 150 | 13000 | 20 | 25 | no | sprays poison | Stones | 4 | single+ |
| 131 | Pegasus | `21.anm` | 120 | 11000 | 26 | 40 | no | sprays poison | nothing | 8 | — |
| 132 | Gorgon | `22.anm` | 150 | 13000 | 14 | 30 | no | gazes | nothing | 10 | — |
| 133 | Cloud Dragon | `23.anm` | 160 | 13000 | 19 | 30 | no | breathes cold | nothing | 3 | — |
| 134 | Troubadour | `28.anm` | 120 | 7000 | 16 | 30 | no | sprays poison | nothing | 3 | — |
| 135 | Paladin | `30.anm` | 120 | 11000 | 24 | 30 | no | sprays poison | nothing | 4 | — |
| 136 | Elf Warrior | `32.anm` | 120 | 6000 | 22 | 20 | no | sprays poison | nothing | 12 | archer |
| 137 | Priest | `34.anm` | 100 | 6000 | 20 | 12 | no | paralyze | nothing | 4 | — |
| 138 | Assassin | `40.anm` | 100 | 10000 | 22 | 80 | no | sprays poison | Assassinates | 3 | single+ |
| 139 | Amazon | `42.anm` | 90 | 5000 | 12 | 30 | no | sprays poison | nothing | 10 | archer |
| 140 | Grim Reaper | `46.anm` | 70 | 10000 | 16 | 25 | no | fingers of death | Kills | 4 | undead, single+ |
| 141 | Mummy | `49.anm` | 150 | 8000 | 11 | 50 | no | sprays poison | Disease | 6 | undead, single+ |
| 142 | Bonehead | `45.anm` | 90 | 7000 | 20 | 30 | yes | explodes | Curse | 6 | undead, single+ |
| 143 | Melting Man | `47.anm` | 130 | 9000 | 22 | 30 | no | sprays poison | Paralyse | 6 | single+ |
| 144 | Demon Soldier | `05.anm` | 200 | 18000 | 22 | 50 | no | sprays poison | nothing | 30 | archer |
| 145 | Fire Devil | `09.anm` | 150 | 18000 | 22 | 60 | no | fireballs | nothing | 6 | archer |
| 146 | Apparition | `10.anm` | 100 | 11000 | 20 | 30 | no | sprays poison | Ages (non perm) | 4 | undead, single+ |
| 147 | Vampire | `16.anm` | 250 | 25000 | 24 | 60 | yes | lightning bolts | gives you Personality | 6 | undead, single+ |
| 148 | Frost Dragon | `23.anm` | 250 | 22000 | 22 | 40 | no | breathes cold | nothing | 3 | — |
| 149 | Dinosaur | `26.anm` | 250 | 16000 | 16 | 100 | no | sprays poison | nothing | 6 | — |
| 150 | Avenger | `31.anm` | 160 | 15000 | 23 | 25 | no | sprays poison | nothing | 2 | archer |
| 151 | Court Bowman | `33.anm` | 150 | 20000 | 25 | 40 | no | sprays poison | nothing | 12 | archer, multiplies |
| 152 | Holy Man | `35.anm` | 100 | 20000 | 20 | 15 | no | invokes power | nothing | 2 | — |
| 153 | Court Mage | `37.anm` | 100 | 22000 | 19 | 20 | no | super shock | nothing | 4 | — |
| 154 | Warlock | `37.anm` | 90 | 21000 | 20 | 19 | no | disintegrate | nothing | 6 | — |
| 155 | Barbarian | `42.anm` | 200 | 16000 | 16 | 30 | no | sprays poison | nothing | 30 | archer |
| 156 | Royal Horseman | `44.anm` | 250 | 24000 | 32 | 40 | no | sprays poison | nothing | 6 | — |
| 157 | Court Jester | `60.anm` | 80 | 25000 | 17 | 20 | no | juggles party | Items Scrambled | 2 | archer, multiplies, single+ |
| 158 | Fire Faery | `57.anm` | 230 | 20000 | 22 | 40 | no | breathes fire | Loose all Gems | 6 | multiplies, single+ |
| 159 | Thug Leader | `39.anm` | 220 | 20000 | 22 | 30 | no | sprays poison | Collapse | 8 | archer, multiplies, single+ |
| 160 | Dino Spider | `01.anm` | 250 | 20000 | 20 | 100 | no | sprays poison | Poison | 4 | single+ |
| 161 | Plant Golem | `13.anm` | 250 | 30000 | 30 | 60 | no | sprays poison | nothing | 4 | — |
| 162 | Stone Golem | `15.anm` | 250 | 40000 | 30 | 70 | no | sprays poison | nothing | 2 | — |
| 163 | War Eagle | `17.anm` | 300 | 25000 | 21 | 70 | no | sprays poison | nothing | 3 | — |
| 164 | Guardian Hound | `18.anm` | 200 | 20000 | 15 | 80 | no | breathes acid | nothing | 6 | multiplies |
| 165 | Minotaur | `22.anm` | 150 | 30000 | 30 | 80 | yes | fireballs | Halves all Stats | 2 | — |
| 166 | Fire Dragon | `24.anm` | 300 | 40000 | 25 | 50 | no | breathes fire | nothing | 3 | — |
| 167 | Shadow Rogue | `38.anm` | 150 | 25000 | 23 | 30 | no | sprays poison | loose all Gold | 4 | archer, single+ |
| 168 | Crusader | `30.anm` | 200 | 20000 | 29 | 40 | no | sprays poison | nothing | 5 | — |
| 169 | Chancellor | `35.anm` | 90 | 30000 | 20 | 20 | no | super shock | nothing | 2 | — |
| 170 | Ghost | `51.anm` | 200 | 40000 | 17 | 30 | no | sprays poison | Ages (PERM) | 4 | undead, single+ |
| 171 | Dead Head | `54.anm` | 250 | 25000 | 15 | 50 | no | sprays poison | loose Experience | 4 | — |
| 172 | Enchantress | `58.anm` | 100 | 25000 | 13 | 25 | no | dancing sword | Spell points loose all | 2 | — |
| 173 | Warbot | `59.anm` | 300 | 40000 | 25 | 60 | no | disintegrate | nothing | 8 | — |
| 174 | Stalker | `19.anm` | 140 | 30000 | 24 | 40 | no | sprays poison | nothing | 8 | multiplies |
| 175 | Hatchet Man | `43.anm` | 200 | 23000 | 25 | 32 | no | sprays poison | Assassinates | 4 | archer |
| 176 | Dwarven Elder | `06.anm` | 300 | 70000 | 24 | 80 | no | sprays poison | nothing | 2 | — |
| 177 | Ooze Warrior | `14.anm` | 350 | 60000 | 22 | 70 | yes | sprays acid | gives you Personality | 6 | single+ |
| 178 | Roc | `17.anm` | 400 | 70000 | 21 | 100 | no | sprays poison | nothing | 2 | — |
| 179 | Dagger Jaw | `20.anm` | 300 | 60000 | 22 | 150 | no | sprays poison | Poison | 2 | — |
| 180 | Armored Dragon | `23.anm` | 400 | 80000 | 31 | 80 | no | breathes gas | nothing | 2 | — |
| 181 | Tyrannosaurus | `26.anm` | 500 | 70000 | 24 | 90 | no | sprays poison | nothing | 4 | — |
| 182 | Valiant Knight | `28.anm` | 300 | 80000 | 32 | 50 | no | sprays poison | nothing | 4 | archer |
| 183 | Endless Knight | `29.anm` | 300 | 80000 | 50 | 50 | no | sprays poison | nothing | 10 | — |
| 184 | Archer | `33.anm` | 250 | 80000 | 31 | 50 | no | lightning bolts | nothing | 6 | archer |
| 185 | Wizard | `37.anm` | 150 | 70000 | 22 | 25 | no | incinerate | nothing | 3 | — |
| 186 | Crypt Fiend | `49.anm` | 150 | 80000 | 32 | 40 | no | fingers of death | loose 1 level | 12 | undead |
| 187 | Phase Spirit | `52.anm` | 200 | 60000 | 60 | 40 | no | drains magic | Spell points loose all | 20 | undead |
| 188 | Sorceress | `58.anm` | 150 | 70000 | 18 | 25 | no | incinerate | nothing | 3 | — |
| 189 | Mystic Clown | `60.anm` | 100 | 120000 | 16 | 30 | no | juggles party | Random Effect | 4 | multiplies, single+ |
| 190 | Spido Bug | `01.anm` | 300 | 70000 | 22 | 70 | yes | sprays poison | Poison | 6 | single+ |
| 191 | Living Dead | `47.anm` | 180 | 60000 | 50 | 70 | yes | fingers of death | Kills | 8 | undead, single+ |
| 192 | Devil's Mouse | `04.anm` | 500 | 180000 | 31 | 120 | yes | sprays poison | Collapse | 1 | single+ |
| 193 | Fire Elemental | `09.anm` | 250 | 180000 | 26 | 50 | no | breathes fire | nothing | 2 | — |
| 194 | Air Elemental | `52.anm` | 250 | 180000 | 26 | 50 | no | breathes cold | nothing | 2 | — |
| 195 | Mist Rider | `21.anm` | 350 | 230000 | 50 | 30 | no | breathes cold | nothing | 4 | — |
| 196 | Magic Serpent | `24.anm` | 800 | 250000 | 40 | 120 | no | breathes gas | nothing | 2 | — |
| 197 | Cron Man Trap | `27.anm` | 400 | 230000 | 21 | 40 | no | explodes | nothing | 4 | — |
| 198 | Dark Knight | `28.anm` | 700 | 250000 | 60 | 40 | yes | sprays poison | halves experience level | 6 | archer, single+ |
| 199 | Sorcerer | `36.anm` | 300 | 150000 | 24 | 30 | no | inferno | nothing | 4 | — |
| 200 | Kensai | `40.anm` | 500 | 190000 | 40 | 32 | no | sprays poison | nothing | 6 | archer |
| 201 | Jouster | `44.anm` | 500 | 210000 | 50 | 80 | no | sprays poison | nothing | 2 | — |
| 202 | Devil's Envoy | `46.anm` | 500 | 220000 | 40 | 50 | yes | fireballs | loose 1 level | 4 | — |
| 203 | Ethereal Being | `52.anm` | 250 | 240000 | 70 | 30 | no | sprays poison | halves experience level | 3 | single+ |
| 204 | Death's Agent | `54.anm` | 600 | 230000 | 40 | 50 | yes | lightning bolts | Ages (non perm) | 4 | — |
| 205 | Alien Probe | `59.anm` | 500 | 230000 | 31 | 50 | no | incinerate | nothing | 4 | — |
| 206 | Element Hydra | `25.anm` | 600 | 230000 | 40 | 40 | no | breathes energy | nothing | 4 | — |
| 207 | Monster Masher | `48.anm` | 500 | 250000 | 40 | 60 | no | disintegrate | Kills | 4 | single+ |
| 208 | Devil King | `10.anm` | 5000 | 30000000 | 60 | 250 | yes | implosion | Eradicates | 1 | single+ |
| 209 | Titan | `15.anm` | 2000 | 1500000 | 40 | 120 | yes | dancing sword | Collapse | 1 | single+ |
| 210 | Ancient Dragon | `24.anm` | 5000 | 20000000 | 50 | 200 | yes | breathes energy | nothing | 1 | — |
| 211 | Reptoid | `26.anm` | 2500 | 1000000 | 32 | 50 | no | sprays poison | nothing | 3 | — |
| 212 | Cuisinart | `28.anm` | 1000 | 20000000 | 60 | 250 | yes | frenzies | nothing | 4 | — |
| 213 | Holy Warrior | `30.anm` | 1000 | 3000000 | 80 | 60 | no | sprays poison | nothing | 2 | — |
| 214 | Elven Archer | `32.anm` | 1000 | 1500000 | 40 | 40 | no | sprays poison | nothing | 3 | archer |
| 215 | High Priest | `35.anm` | 1000 | 3000000 | 32 | 30 | no | invokes power | nothing | 2 | — |
| 216 | Master Robber | `38.anm` | 1000 | 2000000 | 40 | 40 | no | vaporizes valuables | Loose all Valuables | 4 | archer |
| 217 | Master Ninja | `40.anm` | 1000 | 2000000 | 60 | 40 | no | sprays poison | Assassinates | 3 | archer, single+ |
| 218 | Lich Lord | `46.anm` | 2000 | 6000000 | 40 | 50 | yes | implosion | Eradicates | 1 | undead, single+ |
| 219 | Time Lord | `52.anm` | 3000 | 15000000 | 110 | 150 | yes | invokes power | Random Effect | 2 | — |
| 220 | Orc God | `11.anm` | 50000 | 15000000 | 40 | 200 | yes | sprays poison | nothing | 1 | — |
| 221 | Death in a Box | `59.anm` | 2000 | 9000000 | 40 | 100 | no | disintegrate | Eradicates | 1 | single+ |
| 222 | Mega Troll | `13.anm` | 2500 | 4000000 | 50 | 170 | yes | sprays poison | nothing | 2 | — |
| 223 | Cat from Hell | `19.anm` | 2000 | 10000000 | 40 | 100 | no | invokes power | loose Experience | 3 | single+ |
| 224 | Earth Elementl | `54.anm` | 250 | 180000 | 26 | 50 | no | breathes acid | nothing | 2 | — |
| 225 | Water Elementl | `14.anm` | 250 | 180000 | 26 | 50 | no | breathes cold | nothing | 2 | — |
| 226 | Gnasher | `55.anm` | 25 | 700 | 8 | 10 | no | sprays poison | nothing | 12 | multiplies |
| 227 | Chomper | `55.anm` | 50 | 1200 | 15 | 8 | no | frenzies | nothing | 12 | multiplies |
| 228 | Mutant Fish | `55.anm` | 6 | 200 | 6 | 12 | no | sprays poison | Poison | 14 | multiplies, single+ |
| 229 | Sea Monster | `55.anm` | 70 | 4000 | 16 | 30 | yes | gazes | nothing | 3 | — |
| 230 | Aquasaurus | `55.anm` | 160 | 9000 | 25 | 70 | no | sprays poison | nothing | 40 | — |
| 231 | Cosmic Sludge | `14.anm` | 130 | 11000 | 25 | 30 | no | sprays poison | Disease | 6 | single+ |
| 232 | Sarakin | `51.anm` | 250 | 150000 | 25 | 40 | no | gazes | Ages (PERM) | 1 | single+ |
| 233 | The Long One | `24.anm` | 300 | 400000 | 30 | 70 | no | invokes power | Halves all Stats | 1 | archer, single+ |
| 234 | Spaz Twit | `28.anm` | 50 | 120000 | 200 | 40 | no | disintegrate | nothing | 1 | archer |
| 235 | The Snowbeast | `53.anm` | 60 | 3000 | 16 | 25 | yes | sprays poison | nothing | 1 | — |
| 236 | Bozorc the Orc | `11.anm` | 200 | 20000 | 25 | 40 | no | sprays poison | loose gold | 1 | archer |
| 237 | Brutal Bruno | `43.anm` | 300 | 60000 | 30 | 50 | no | sprays poison | nothing | 1 | archer |
| 238 | Death Spider | `01.anm` | 90 | 10000 | 19 | 23 | yes | sprays poison | Poison | 1 | single+ |
| 239 | Dread Knight | `44.anm` | 300 | 80000 | 28 | 70 | no | sprays poison | nothing | 1 | archer |
| 240 | Baron Wilfrey | `31.anm` | 300 | 90000 | 50 | 60 | no | sprays poison | nothing | 1 | archer |
| 241 | Mist Warrior | `28.anm` | 350 | 160000 | 30 | 60 | no | dancing sword | nothing | 1 | — |
| 242 | Queen Beetle | `02.anm` | 350 | 230000 | 50 | 80 | no | breathes gas | Paralyse | 1 | — |
| 243 | Serpent King | `24.anm` | 400 | 240000 | 60 | 200 | yes | breathes acid | Poison | 1 | — |
| 244 | Dragon Lord | `23.anm` | 340 | 260000 | 40 | 50 | no | breathes lightning | Stones | 1 | — |
| 245 | Mandagual | `29.anm` | 100 | 10000 | 20 | 25 | no | sprays poison | Poison | 1 | archer |
| 246 | Lucky Dog | `18.anm` | 70 | 5000 | 20 | 32 | yes | juggles party | Random Effect | 7 | multiplies, single+ |
| 247 | The Horvath | `10.anm` | 400 | 230000 | 50 | 90 | no | gazes | Stones | 1 | single+ |
| 248 | Orb Guardian | `15.anm` | 300 | 80000 | 32 | 100 | no | sprays poison | Spell points loose all | 1 | single+ |
| 249 | Dawn | `58.anm` | 300 | 200000 | 25 | 70 | no | breathes gas | Assassinates | 1 | archer, single+ |
| 250 | Mega Dragon | `26.anm` | 64000 | 32000000 | 250 | 250 | yes | breathes energy | Eradicates | 1 | archer |
| 251 | Shalwend | `52.anm` | 1000 | 5000000 | 70 | 80 | no | invokes power | Eradicates | 1 | — |
| 252 | Pyrannaste | `09.anm` | 1500 | 6000000 | 60 | 80 | no | breathes fire | Eradicates | 1 | — |
| 253 | Acwalandar | `14.anm` | 2000 | 8000000 | 80 | 100 | yes | breathes cold | Eradicates | 1 | — |
| 254 | Gralkor | `54.anm` | 1700 | 7000000 | 70 | 80 | no | breathes acid | Eradicates | 1 | single+ |
| 255 | Sheltem | `10.anm` | 500 | 500000 | 60 | 60 | no | sprays poison | Collapse | 1 | archer, single+ |

## Per-monster detail

<details><summary><strong>#0 Creepy Crawler</strong> — HP 5, XP 150, AC 4, dmg 6</summary>

![Creepy Crawler](images/gallery/monsters/01.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **5** | `0x04` |
| XP | **150** | `0x2E` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **4** | `0x03` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `01.anm` | `0x01` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#1 Giant Beetle</strong> — HP 10, XP 200, AC 7, dmg 10</summary>

![Giant Beetle](images/gallery/monsters/02.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **200** | `0x33` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **7** | `0x06` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **15** | `0xCE` |
| Sprite | `02.anm` | `0x02` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#2 Sewer Rat</strong> — HP 8, XP 150, AC 2, dmg 12</summary>

![Sewer Rat](images/gallery/monsters/04.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **8** | `0x07` |
| XP | **150** | `0x2E` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **2** | `0x01` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `04.anm` | `0x04` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 8 (flee tier 0) | `0x87` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#3 Kobold</strong> — HP 8, XP 200, AC 6, dmg 6</summary>

![Kobold](images/gallery/monsters/05.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **8** | `0x07` |
| XP | **200** | `0x33` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x49` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `05.anm` | `0x05` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 0) | `0x89` |
| Flags | multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#4 Old Miser</strong> — HP 1, XP 60, AC 4, dmg 4</summary>

![Old Miser](images/gallery/monsters/07.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1** | `0x00` |
| XP | **60** | `0x25` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x4C` |
| AC | **4** | `0x03` |
| Damage | **4** | `0x03` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `07.anm` | `0x07` |
| Large | no | picture bit 7 |
| Group attack | casts a curse (chance tier 6) | `0xC2` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 0) | `0x03` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#5 Goblin</strong> — HP 6, XP 200, AC 6, dmg 12</summary>

![Goblin](images/gallery/monsters/08.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **200** | `0x33` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x49` |
| AC | **6** | `0x05` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `08.anm` | `0x08` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 12 (flee tier 1) | `0xAB` |
| Flags | multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#6 Cripple</strong> — HP 1, XP 60, AC 1, dmg 4</summary>

![Cripple](images/gallery/monsters/12.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1** | `0x00` |
| XP | **60** | `0x25` |
| Treasure | item drop 0, gems no, gold tier 0 | `0xE0` |
| AC | **1** | `0x00` |
| Damage | **4** | `0x03` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **5** | `0x04` |
| Sprite | `12.anm` | `0x0C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 10 (flee tier 0) | `0x09` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#7 Hungry Plant</strong> — HP 10, XP 300, AC 4, dmg 15</summary>

![Hungry Plant](images/gallery/monsters/27.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **300** | `0x3D` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **4** | `0x03` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `27.anm` | `0x9B` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#8 Merchant</strong> — HP 6, XP 120, AC 5, dmg 8</summary>

![Merchant](images/gallery/monsters/34.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **120** | `0x2B` |
| Treasure | item drop 1, gems no, gold tier 1 | `0xE9` |
| AC | **5** | `0x04` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **13** | `0x0C` |
| Sprite | `34.anm` | `0x22` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 0) | `0x83` |
| Flags | multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#9 Mugger</strong> — HP 10, XP 300, AC 6, dmg 6</summary>

![Mugger](images/gallery/monsters/39.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **300** | `0x3D` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x4D` |
| AC | **6** | `0x05` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `39.anm` | `0x27` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose gold | `0x01` |
| Adds friends | 8 (flee tier 0) | `0x87` |
| Flags | multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#10 Skeleton</strong> — HP 6, XP 200, AC 5, dmg 8</summary>

![Skeleton](images/gallery/monsters/45.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **200** | `0x33` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x08` |
| AC | **5 (flag bit6)** | `0x44` |
| Damage | **8** | `0xC7` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **14** | `0x4D` |
| Sprite | `45.anm` | `0x2D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x80` |
| Adds friends | 12 (flee tier 3) | `0x6B` |
| Flags | undead | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#11 Flesh Eater</strong> — HP 6, XP 200, AC 4, dmg 6</summary>

![Flesh Eater](images/gallery/monsters/53.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **200** | `0x33` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **4 (flag bit6)** | `0x43` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `53.anm` | `0x35` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0xA4` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#12 Poltergeist</strong> — HP 8, XP 250, AC 6, dmg 4</summary>

![Poltergeist](images/gallery/monsters/51.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **8** | `0x07` |
| XP | **250** | `0x38` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **4** | `0x43` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **25** | `0xD8` |
| Sprite | `51.anm` | `0x33` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x80` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | undead | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#13 Fool</strong> — HP 6, XP 150, AC 4, dmg 6</summary>

![Fool](images/gallery/monsters/60.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **150** | `0x2E` |
| Treasure | item drop 1, gems no, gold tier 1 | `0xE9` |
| AC | **4** | `0x03` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `60.anm` | `0x3C` |
| Large | no | picture bit 7 |
| Group attack | sleep (chance tier 4) | `0x90` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#14 Witch's Cat</strong> — HP 4, XP 150, AC 3, dmg 6</summary>

![Witch's Cat](images/gallery/monsters/19.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **4** | `0x03` |
| XP | **150** | `0x2E` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **3 (flag bit6)** | `0x42` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `19.anm` | `0x13` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#15 Mini Rex</strong> — HP 10, XP 250, AC 6, dmg 12</summary>

![Mini Rex](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **250** | `0x38` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `26.anm` | `0x1A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x01` |

</details>

<details><summary><strong>#16 Greedy Snitch</strong> — HP 12, XP 150, AC 4, dmg 8</summary>

![Greedy Snitch](images/gallery/monsters/08.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **12** | `0x0B` |
| XP | **150** | `0x2E` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x4D` |
| AC | **4** | `0x03` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `08.anm` | `0x08` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Steals food | `0x0F` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#17 Orc</strong> — HP 20, XP 250, AC 6, dmg 15</summary>

![Orc](images/gallery/monsters/11.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **250** | `0x38` |
| Treasure | item drop 1, gems no, gold tier 1 | `0xE9` |
| AC | **6** | `0x05` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `11.anm` | `0x0B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 8 (flee tier 1) | `0xA7` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#18 Beggar</strong> — HP 10, XP 250, AC 4, dmg 6</summary>

![Beggar](images/gallery/monsters/12.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **250** | `0x38` |
| Treasure | item drop 0, gems no, gold tier 1 | `0xE8` |
| AC | **4** | `0x03` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **10** | `0x09` |
| Sprite | `12.anm` | `0x0C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose gems | `0x02` |
| Adds friends | 12 (flee tier 0) | `0x0B` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#19 Sludge Beast</strong> — HP 20, XP 400, AC 4, dmg 6</summary>

![Sludge Beast](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **4** | `0x03` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 4 | `0x31` |
| Initiative (0x18) | **18** | `0x51` |
| Sprite | `14.anm` | `0x8E` |
| Large | yes | picture bit 7 |
| Group attack | sprays acid (chance tier 3) | `0x61` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#20 Blood Sucker</strong> — HP 1, XP 300, AC 10, dmg 4</summary>

![Blood Sucker](images/gallery/monsters/16.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1** | `0x00` |
| XP | **300** | `0x3D` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **10** | `0x09` |
| Damage | **4** | `0x03` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `16.anm` | `0x10` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose 1 level | `0x36` |
| Adds friends | 10 (flee tier 0) | `0x09` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#21 Venomous Snake</strong> — HP 12, XP 300, AC 3, dmg 10</summary>

![Venomous Snake](images/gallery/monsters/20.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **12** | `0x0B` |
| XP | **300** | `0x3D` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **3** | `0x02` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `20.anm` | `0x14` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#22 Screaming Pods</strong> — HP 15, XP 400, AC 4, dmg 8</summary>

![Screaming Pods](images/gallery/monsters/27.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **15** | `0x0E` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **4** | `0x03` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `27.anm` | `0x1B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Paralyse | `0x28` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#23 Man-at-arms</strong> — HP 20, XP 400, AC 9, dmg 16</summary>

![Man-at-arms](images/gallery/monsters/29.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **400** | `0x43` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x49` |
| AC | **9** | `0x08` |
| Damage | **16** | `0x0F` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **14** | `0x0D` |
| Sprite | `29.anm` | `0x1D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 5 (flee tier 1) | `0x24` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#24 Conjurer</strong> — HP 12, XP 250, AC 3, dmg 5</summary>

![Conjurer](images/gallery/monsters/36.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **12** | `0x0B` |
| XP | **250** | `0x38` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x8C` |
| AC | **3** | `0x02` |
| Damage | **5** | `0x04` |
| Speed (0x14) | low 1, high 6 | `0x50` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `36.anm` | `0x24` |
| Large | no | picture bit 7 |
| Group attack | energy blast (chance tier 6) | `0xCF` |
| Single attack | nothing | `0x00` |
| Adds friends | 5 (flee tier 0) | `0x04` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#25 Neophyte Thief</strong> — HP 14, XP 250, AC 6, dmg 6</summary>

![Neophyte Thief](images/gallery/monsters/38.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **14** | `0x0D` |
| XP | **250** | `0x38` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x4C` |
| AC | **6** | `0x05` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `38.anm` | `0x26` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose gold | `0x01` |
| Adds friends | 6 (flee tier 0) | `0x05` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#26 Zombie</strong> — HP 20, XP 400, AC 7, dmg 8</summary>

![Zombie](images/gallery/monsters/47.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **7** | `0x06` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **2** | `0x01` |
| Sprite | `47.anm` | `0x2F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0xA4` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#27 Brain Eater</strong> — HP 10, XP 300, AC 5, dmg 10</summary>

![Brain Eater](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **10** | `0x09` |
| XP | **300** | `0x3D` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **5** | `0x04` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `54.anm` | `0x36` |
| Large | no | picture bit 7 |
| Group attack | sleep (chance tier 6) | `0xD0` |
| Single attack | Sleep | `0xA5` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#28 Inept Wizard</strong> — HP 2, XP 200, AC 2, dmg 6</summary>

![Inept Wizard](images/gallery/monsters/37.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2** | `0x01` |
| XP | **200** | `0x33` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x88` |
| AC | **2** | `0x01` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 1, high 4 | `0x30` |
| Initiative (0x18) | **10** | `0x09` |
| Sprite | `37.anm` | `0x25` |
| Large | no | picture bit 7 |
| Group attack | lightning bolts (chance tier 2) | `0x51` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 0) | `0x03` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#29 Phantasm</strong> — HP 12, XP 400, AC 7, dmg 20</summary>

![Phantasm](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **12** | `0x0B` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **7** | `0x06` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x80` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#30 Sprite</strong> — HP 12, XP 300, AC 8, dmg 6</summary>

![Sprite](images/gallery/monsters/57.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **12** | `0x0B` |
| XP | **300** | `0x3D` |
| Treasure | item drop 1, gems yes, gold tier 0 | `0x85` |
| AC | **8** | `0x07` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 1, high 4 | `0x30` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `57.anm` | `0x39` |
| Large | no | picture bit 7 |
| Group attack | casts a curse (chance tier 4) | `0x82` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#31 Thug Trainee</strong> — HP 18, XP 300, AC 7, dmg 9</summary>

![Thug Trainee](images/gallery/monsters/39.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **18** | `0x11` |
| XP | **300** | `0x3D` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0xCD` |
| AC | **7 (flag bit6)** | `0x46` |
| Damage | **9** | `0x08` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `39.anm` | `0x27` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 8 (flee tier 2) | `0xC7` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#32 Hypnobeetle</strong> — HP 20, XP 600, AC 8, dmg 10</summary>

![Hypnobeetle](images/gallery/monsters/02.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **600** | `0x45` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **8** | `0x07` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `02.anm` | `0x02` |
| Large | no | picture bit 7 |
| Group attack | sleep (chance tier 3) | `0x70` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#33 Rabid Rodent</strong> — HP 20, XP 400, AC 3, dmg 10</summary>

![Rabid Rodent](images/gallery/monsters/04.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **3** | `0x02` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `04.anm` | `0x04` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#34 Gnome Elder</strong> — HP 20, XP 700, AC 4, dmg 8</summary>

![Gnome Elder](images/gallery/monsters/07.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **700** | `0x46` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x95` |
| AC | **4** | `0x03` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 1, high 6 | `0x50` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `07.anm` | `0x07` |
| Large | no | picture bit 7 |
| Group attack | pain (chance tier 6) | `0xDB` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 1) | `0x22` |
| Flags | — | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#35 Winged Steed</strong> — HP 30, XP 800, AC 6, dmg 8</summary>

![Winged Steed](images/gallery/monsters/21.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **30** | `0x1D` |
| XP | **800** | `0x47` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x4C` |
| AC | **6** | `0x05` |
| Damage | **8** | `0x47` |
| Speed (0x14) | low 3, high 2 | `0x12` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `21.anm` | `0x15` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 4) | `0x83` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | — | — |
| Magic resist | — | `0x62` |

</details>

<details><summary><strong>#36 Giant Lizard</strong> — HP 40, XP 800, AC 8, dmg 25</summary>

![Giant Lizard](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **800** | `0x47` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **8** | `0x07` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `26.anm` | `0x1A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 12 (flee tier 2) | `0x4B` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#37 Foot Soldier</strong> — HP 35, XP 500, AC 10, dmg 12</summary>

![Foot Soldier](images/gallery/monsters/29.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **500** | `0x44` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x49` |
| AC | **10** | `0x09` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `29.anm` | `0x1D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#38 Ranger</strong> — HP 28, XP 600, AC 7, dmg 6</summary>

![Ranger](images/gallery/monsters/32.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **28** | `0x1B` |
| XP | **600** | `0x45` |
| Treasure | item drop 2, gems no, gold tier 1 | `0x4A` |
| AC | **7** | `0x06` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **17** | `0x10` |
| Sprite | `32.anm` | `0x20` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | archer | — |
| Magic resist | — | `0x22` |

</details>

<details><summary><strong>#39 Soldier</strong> — HP 25, XP 400, AC 8, dmg 10</summary>

![Soldier](images/gallery/monsters/33.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **25** | `0x18` |
| XP | **400** | `0x43` |
| Treasure | item drop 2, gems no, gold tier 1 | `0x4A` |
| AC | **8** | `0x07` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `33.anm` | `0x21` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 12 (flee tier 1) | `0x2B` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#40 Friar</strong> — HP 20, XP 400, AC 3, dmg 8</summary>

![Friar](images/gallery/monsters/34.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **400** | `0x43` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **3** | `0x02` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **13** | `0x0C` |
| Sprite | `34.anm` | `0x22` |
| Large | no | picture bit 7 |
| Group attack | energy blast (chance tier 4) | `0x8F` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#41 Burglar</strong> — HP 22, XP 600, AC 5, dmg 7</summary>

![Burglar](images/gallery/monsters/38.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **22** | `0x15` |
| XP | **600** | `0x45` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0xD5` |
| AC | **5** | `0x04` |
| Damage | **7** | `0x06` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `38.anm` | `0x26` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose all Gold | `0x11` |
| Adds friends | 4 (flee tier 0) | `0x03` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#42 Killer Cadaver</strong> — HP 30, XP 700, AC 6, dmg 6</summary>

![Killer Cadaver](images/gallery/monsters/50.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **30** | `0x1D` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **13** | `0x0C` |
| Sprite | `50.anm` | `0x32` |
| Large | no | picture bit 7 |
| Group attack | explodes (chance tier 2) | `0x49` |
| Single attack | Disease | `0xA4` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#43 Ghoul</strong> — HP 25, XP 700, AC 7, dmg 8</summary>

![Ghoul](images/gallery/monsters/53.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **25** | `0x18` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **7 (flag bit6)** | `0x46` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `53.anm` | `0xB5` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Paralyse | `0xA8` |
| Adds friends | 12 (flee tier 1) | `0x2B` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#44 Juggler</strong> — HP 20, XP 1500, AC 4, dmg 6</summary>

![Juggler](images/gallery/monsters/60.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **1500** | `0x4E` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x55` |
| AC | **4** | `0x03` |
| Damage | **6** | `0x05` |
| Speed (0x14) | low 3, high 2 | `0x12` |
| Initiative (0x18) | **26** | `0x19` |
| Sprite | `60.anm` | `0x3C` |
| Large | no | picture bit 7 |
| Group attack | juggles party (chance tier 5) | `0xAE` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | archer | — |
| Magic resist | — | `0x80` |

</details>

<details><summary><strong>#45 Carnage Spirit</strong> — HP 25, XP 1000, AC 8, dmg 8</summary>

![Carnage Spirit](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **25** | `0x18` |
| XP | **1000** | `0x49` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **17** | `0x10` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose 1 level | `0xB6` |
| Adds friends | 5 (flee tier 3) | `0x64` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x2B` |

</details>

<details><summary><strong>#46 Kobold Captain</strong> — HP 28, XP 600, AC 8, dmg 10</summary>

![Kobold Captain](images/gallery/monsters/05.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **28** | `0x1B` |
| XP | **600** | `0x45` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x49` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `05.anm` | `0x05` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 3) | `0xE5` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x01` |

</details>

<details><summary><strong>#47 Brainless One</strong> — HP 20, XP 500, AC 6, dmg 8</summary>

![Brainless One](images/gallery/monsters/48.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **20** | `0x13` |
| XP | **500** | `0x44` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **6** | `0x05` |
| Damage | **8** | `0x07` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `48.anm` | `0x30` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#48 Arachnoid</strong> — HP 45, XP 700, AC 8, dmg 15</summary>

![Arachnoid](images/gallery/monsters/01.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x55` |
| Sprite | `01.anm` | `0x01` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#49 Insect Plague</strong> — HP 35, XP 700, AC 5, dmg 2</summary>

![Insect Plague](images/gallery/monsters/03.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **5** | `0x04` |
| Damage | **2** | `0x01` |
| Speed (0x14) | low 16, high 5 | `0x4F` |
| Initiative (0x18) | **17** | `0x10` |
| Sprite | `03.anm` | `0x03` |
| Large | no | picture bit 7 |
| Group attack | swarms (chance tier 3) | `0x7F` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#50 Crazed Dwarf</strong> — HP 45, XP 1200, AC 7, dmg 20</summary>

![Crazed Dwarf](images/gallery/monsters/06.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x4D` |
| AC | **7 (flag bit6)** | `0x46` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `06.anm` | `0x06` |
| Large | no | picture bit 7 |
| Group attack | frenzies (chance tier 3) | `0x7D` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 2) | `0x47` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#51 Hermit</strong> — HP 30, XP 500, AC 9, dmg 15</summary>

![Hermit](images/gallery/monsters/07.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **30** | `0x1D` |
| XP | **500** | `0x44` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xF6` |
| AC | **9** | `0x08` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **14** | `0x0D` |
| Sprite | `07.anm` | `0x07` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Steals an Item | `0x2D` |
| Adds friends | 3 (flee tier 1) | `0x22` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#52 Mutant Swine</strong> — HP 50, XP 800, AC 8, dmg 15</summary>

![Mutant Swine](images/gallery/monsters/11.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **800** | `0x47` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `11.anm` | `0x0B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#53 Swamp Dog</strong> — HP 40, XP 600, AC 7, dmg 20</summary>

![Swamp Dog](images/gallery/monsters/18.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **600** | `0x45` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **7 (flag bit6)** | `0x46` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `18.anm` | `0x12` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#54 Deadly Rattler</strong> — HP 40, XP 600, AC 5, dmg 30</summary>

![Deadly Rattler](images/gallery/monsters/20.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **600** | `0x45` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **5** | `0x04` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `20.anm` | `0x14` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#55 Woodsman</strong> — HP 50, XP 1000, AC 10, dmg 20</summary>

![Woodsman](images/gallery/monsters/32.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1000** | `0x80` |
| Treasure | item drop 1, gems no, gold tier 1 | `0xE9` |
| AC | **10** | `0x09` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `32.anm` | `0x20` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 20 (flee tier 2) | `0xD1` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#56 Ninja</strong> — HP 35, XP 1200, AC 15, dmg 12</summary>

![Ninja](images/gallery/monsters/40.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0x0E` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **27** | `0x1A` |
| Sprite | `40.anm` | `0x28` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Assassinates | `0x7E` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x62` |

</details>

<details><summary><strong>#57 Squire</strong> — HP 40, XP 900, AC 10, dmg 15</summary>

![Squire](images/gallery/monsters/44.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **900** | `0x48` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x09` |
| AC | **10 (flag bit6)** | `0x49` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `44.anm` | `0x2C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#58 Dancing Bones</strong> — HP 35, XP 500, AC 4, dmg 10</summary>

![Dancing Bones](images/gallery/monsters/45.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **500** | `0x44` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x08` |
| AC | **4** | `0x03` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `45.anm` | `0x2D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x80` |
| Adds friends | 10 (flee tier 3) | `0x69` |
| Flags | undead | — |
| Magic resist | — | `0x2B` |

</details>

<details><summary><strong>#59 Dancing Dead</strong> — HP 45, XP 700, AC 6, dmg 16</summary>

![Dancing Dead](images/gallery/monsters/49.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **16** | `0x0F` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **12** | `0x0B` |
| Sprite | `49.anm` | `0xB1` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0xA4` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#60 Cursed Corpse</strong> — HP 60, XP 1200, AC 8, dmg 10</summary>

![Cursed Corpse](images/gallery/monsters/50.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `50.anm` | `0x32` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Curse | `0xA6` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x33` |

</details>

<details><summary><strong>#61 Nasty Witch</strong> — HP 38, XP 800, AC 7, dmg 12</summary>

![Nasty Witch](images/gallery/monsters/58.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **38** | `0x25` |
| XP | **800** | `0x47` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0xCE` |
| AC | **7** | `0x06` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 6 | `0x51` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `58.anm` | `0x3A` |
| Large | no | picture bit 7 |
| Group attack | pain (chance tier 6) | `0xDB` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 1) | `0x21` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#62 Super Sprite</strong> — HP 40, XP 1000, AC 10, dmg 15</summary>

![Super Sprite](images/gallery/monsters/57.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **1000** | `0x49` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0xCD` |
| AC | **10** | `0x09` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 2, high 6 | `0x51` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `57.anm` | `0x39` |
| Large | no | picture bit 7 |
| Group attack | casts a curse (chance tier 4) | `0x82` |
| Single attack | Curse | `0x26` |
| Adds friends | 6 (flee tier 2) | `0xC5` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#63 Cat Corpse</strong> — HP 40, XP 600, AC 10, dmg 18</summary>

![Cat Corpse](images/gallery/monsters/19.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **600** | `0x45` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **10** | `0x09` |
| Damage | **18** | `0x11` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `19.anm` | `0x13` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x80` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#64 Giant Scorpion</strong> — HP 60, XP 1300, AC 11, dmg 20</summary>

![Giant Scorpion](images/gallery/monsters/02.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **1300** | `0x4C` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **11 (flag bit6)** | `0x4A` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `02.anm` | `0x02` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 10 (flee tier 2) | `0x49` |
| Flags | single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#65 Killer Bees</strong> — HP 40, XP 1300, AC 9, dmg 4</summary>

![Killer Bees](images/gallery/monsters/03.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **1300** | `0x4C` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **9 (flag bit6)** | `0x48` |
| Damage | **4** | `0x03` |
| Speed (0x14) | low 16, high 4 | `0x3F` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `03.anm` | `0x03` |
| Large | no | picture bit 7 |
| Group attack | swarms (chance tier 3) | `0x7F` |
| Single attack | Poison | `0x23` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#66 Minor Demon</strong> — HP 50, XP 1200, AC 13, dmg 20</summary>

![Minor Demon](images/gallery/monsters/09.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **13 (flag bit6, flag bit7)** | `0xCC` |
| Damage | **20** | `0x53` |
| Speed (0x14) | low 2, high 6 | `0x51` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `09.anm` | `0x09` |
| Large | no | picture bit 7 |
| Group attack | energy blast (chance tier 3) | `0x6F` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 2) | `0xC7` |
| Flags | multiplies | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#67 Hunchback</strong> — HP 35, XP 900, AC 3, dmg 12</summary>

![Hunchback](images/gallery/monsters/12.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **900** | `0x48` |
| Treasure | item drop 0, gems no, gold tier 1 | `0xE8` |
| AC | **3 (flag bit7)** | `0x82` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **10** | `0x09` |
| Sprite | `12.anm` | `0x0C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 20 (flee tier 1) | `0x31` |
| Flags | — | — |
| Magic resist | — | `0x10` |

</details>

<details><summary><strong>#68 Giant Ogre</strong> — HP 70, XP 1500, AC 8, dmg 50</summary>

![Giant Ogre](images/gallery/monsters/15.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **1500** | `0x4E` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **17** | `0x10` |
| Sprite | `15.anm` | `0x0F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | — | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#69 Werebat</strong> — HP 35, XP 800, AC 13, dmg 10</summary>

![Werebat](images/gallery/monsters/16.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **35** | `0x22` |
| XP | **800** | `0x47` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **13 (flag bit6)** | `0x4C` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `16.anm` | `0x90` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 15 (flee tier 1) | `0x2E` |
| Flags | single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#70 Wind Mare</strong> — HP 50, XP 1000, AC 15, dmg 12</summary>

![Wind Mare](images/gallery/monsters/21.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1000** | `0x80` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0x14` |
| AC | **15 (flag bit6, flag bit7)** | `0xCE` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **28** | `0x5B` |
| Sprite | `21.anm` | `0x15` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Sleep | `0x05` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x62` |

</details>

<details><summary><strong>#71 Werebull</strong> — HP 62, XP 1100, AC 10, dmg 50</summary>

![Werebull](images/gallery/monsters/22.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **62** | `0x3D` |
| XP | **1100** | `0x4A` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x8D` |
| AC | **10 (flag bit6)** | `0x49` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `22.anm` | `0x96` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#72 Snapping Spore</strong> — HP 40, XP 900, AC 6, dmg 25</summary>

![Snapping Spore](images/gallery/monsters/27.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **900** | `0x48` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x28` |
| AC | **6 (flag bit6)** | `0x45` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `27.anm` | `0x1B` |
| Large | no | picture bit 7 |
| Group attack | explodes (chance tier 2) | `0x49` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#73 Cavalier</strong> — HP 70, XP 1400, AC 17, dmg 20</summary>

![Cavalier](images/gallery/monsters/31.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **1400** | `0x4D` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **17 (flag bit6)** | `0x50` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `31.anm` | `0x1F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | archer | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#74 Druid</strong> — HP 40, XP 800, AC 9, dmg 12</summary>

![Druid](images/gallery/monsters/36.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **800** | `0x47` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x8D` |
| AC | **9** | `0x08` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `36.anm` | `0x24` |
| Large | no | picture bit 7 |
| Group attack | silence (chance tier 5) | `0xBC` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 1) | `0x23` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#75 Crazed Native</strong> — HP 30, XP 1000, AC 8, dmg 15</summary>

![Crazed Native](images/gallery/monsters/42.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **30** | `0x1D` |
| XP | **1000** | `0x80` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x28` |
| AC | **8 (flag bit6)** | `0x47` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `42.anm` | `0x2A` |
| Large | no | picture bit 7 |
| Group attack | frenzies (chance tier 3) | `0x7D` |
| Single attack | nothing | `0x00` |
| Adds friends | 30 (flee tier 2) | `0x52` |
| Flags | — | — |
| Magic resist | — | `0x80` |

</details>

<details><summary><strong>#76 Coffin Creep</strong> — HP 50, XP 1100, AC 6, dmg 10</summary>

![Coffin Creep](images/gallery/monsters/49.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1100** | `0x4A` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **6 (flag bit6, flag bit7)** | `0xC5` |
| Damage | **10** | `0xC9` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **6** | `0xC5` |
| Sprite | `49.anm` | `0x31` |
| Large | no | picture bit 7 |
| Group attack | drains magic (chance tier 3) | `0x6B` |
| Single attack | nothing | `0x80` |
| Adds friends | 10 (flee tier 3) | `0x69` |
| Flags | undead | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#77 Gargoyle</strong> — HP 50, XP 1200, AC 10, dmg 13</summary>

![Gargoyle](images/gallery/monsters/53.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **10 (flag bit6, flag bit7)** | `0xC9` |
| Damage | **13** | `0x4C` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **20** | `0x53` |
| Sprite | `53.anm` | `0x35` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Paralyse | `0x28` |
| Adds friends | 12 (flee tier 2) | `0x4B` |
| Flags | single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#78 Vampiric Rat</strong> — HP 45, XP 1100, AC 9, dmg 14</summary>

![Vampiric Rat](images/gallery/monsters/04.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **1100** | `0x4A` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **9 (flag bit6)** | `0x48` |
| Damage | **14** | `0x0D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `04.anm` | `0x04` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 3) | `0xE9` |
| Flags | multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#79 Cursed Slayer</strong> — HP 50, XP 1200, AC 13, dmg 18</summary>

![Cursed Slayer](images/gallery/monsters/22.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 1, gems no, gold tier 1 | `0x09` |
| AC | **13 (flag bit6)** | `0x4C` |
| Damage | **18** | `0x11` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `22.anm` | `0x16` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Curse | `0x66` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#80 Viking</strong> — HP 80, XP 2100, AC 14, dmg 30</summary>

![Viking](images/gallery/monsters/06.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **2100** | `0x54` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x4D` |
| AC | **14 (flag bit6)** | `0x4D` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `06.anm` | `0x06` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#81 Gnome</strong> — HP 40, XP 1300, AC 10, dmg 12</summary>

![Gnome](images/gallery/monsters/07.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **1300** | `0x4C` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0xF5` |
| AC | **10** | `0x09` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `07.anm` | `0x07` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose gold | `0x01` |
| Adds friends | 20 (flee tier 0) | `0x91` |
| Flags | multiplies | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#82 Minor Devil</strong> — HP 60, XP 2400, AC 16, dmg 40</summary>

![Minor Devil](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **2400** | `0x57` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **16 (flag bit6, flag bit7)** | `0xCF` |
| Damage | **40** | `0x63` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **19** | `0x52` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | fireballs (chance tier 3) | `0x72` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 2) | `0x47` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#83 Warrior Boar</strong> — HP 60, XP 1900, AC 11, dmg 30</summary>

![Warrior Boar](images/gallery/monsters/11.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **1900** | `0x52` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **11 (flag bit6)** | `0x4A` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `11.anm` | `0x0B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | — | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#84 Cockatrice</strong> — HP 50, XP 2200, AC 10, dmg 20</summary>

![Cockatrice](images/gallery/monsters/17.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **2200** | `0x55` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0xCE` |
| AC | **10 (flag bit6, flag bit7)** | `0xC9` |
| Damage | **20** | `0x53` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **18** | `0x51` |
| Sprite | `17.anm` | `0x11` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Stones | `0x2B` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#85 Killer Canine</strong> — HP 50, XP 2000, AC 13, dmg 50</summary>

![Killer Canine](images/gallery/monsters/18.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **2000** | `0x53` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **13 (flag bit6)** | `0x4C` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `18.anm` | `0x12` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#86 Killer Cobra</strong> — HP 50, XP 1600, AC 10, dmg 80</summary>

![Killer Cobra](images/gallery/monsters/20.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1600** | `0x4F` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **10 (flag bit6)** | `0x49` |
| Damage | **80** | `0x27` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `20.anm` | `0x14` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#87 Champion</strong> — HP 80, XP 2700, AC 20, dmg 30</summary>

![Champion](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **2700** | `0x5A` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **20** | `0x13` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **22** | `0x55` |
| Sprite | `28.anm` | `0x1C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | archer | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#88 Gate Keeper</strong> — HP 60, XP 2100, AC 15, dmg 40</summary>

![Gate Keeper](images/gallery/monsters/29.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **2100** | `0x54` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0xED` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **13** | `0xCC` |
| Sprite | `29.anm` | `0x9D` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#89 Shaman</strong> — HP 45, XP 1800, AC 8, dmg 12</summary>

![Shaman](images/gallery/monsters/34.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **1800** | `0x51` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **8** | `0x07` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 1, high 4 | `0x30` |
| Initiative (0x18) | **17** | `0x10` |
| Sprite | `34.anm` | `0x22` |
| Large | no | picture bit 7 |
| Group attack | paralyze (chance tier 4) | `0x9E` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 1) | `0x23` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#90 Illusionist</strong> — HP 45, XP 2100, AC 11, dmg 10</summary>

![Illusionist](images/gallery/monsters/37.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **45** | `0x2C` |
| XP | **2100** | `0x54` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0x0E` |
| AC | **11** | `0x0A` |
| Damage | **10** | `0xC9` |
| Speed (0x14) | low 1, high 12 | `0xB0` |
| Initiative (0x18) | **21** | `0xD4` |
| Sprite | `37.anm` | `0x25` |
| Large | no | picture bit 7 |
| Group attack | drains spell level (chance tier 3) | `0x6C` |
| Single attack | loose gems | `0x02` |
| Adds friends | 8 (flee tier 1) | `0x27` |
| Flags | — | — |
| Magic resist | — | `0x22` |

</details>

<details><summary><strong>#91 Mounted Patrol</strong> — HP 70, XP 2800, AC 22, dmg 25</summary>

![Mounted Patrol](images/gallery/monsters/44.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **2800** | `0x5B` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x56` |
| AC | **22 (flag bit6)** | `0x55` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `44.anm` | `0x2C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 12 (flee tier 2) | `0xCB` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#92 Night Stalker</strong> — HP 60, XP 1900, AC 14, dmg 30</summary>

![Night Stalker](images/gallery/monsters/46.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **1900** | `0x52` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0x14` |
| AC | **14 (flag bit6, flag bit7)** | `0xCD` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **15** | `0x0E` |
| Sprite | `46.anm` | `0x2E` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose 1 level | `0xB6` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#93 Wraith</strong> — HP 50, XP 3000, AC 10, dmg 18</summary>

![Wraith](images/gallery/monsters/51.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **3000** | `0x82` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **10 (flag bit6, flag bit7)** | `0xC9` |
| Damage | **18** | `0x11` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `51.anm` | `0x33` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | gives you Personality | `0xB8` |
| Adds friends | 10 (flee tier 3) | `0x69` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#94 Mad Peasant</strong> — HP 60, XP 2500, AC 13, dmg 30</summary>

![Mad Peasant](images/gallery/monsters/12.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **2500** | `0x58` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x68` |
| AC | **13** | `0x0C` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `12.anm` | `0x0C` |
| Large | no | picture bit 7 |
| Group attack | frenzies (chance tier 2) | `0x5D` |
| Single attack | nothing | `0x00` |
| Adds friends | 12 (flee tier 2) | `0xCB` |
| Flags | multiplies | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#95 Canine Creep</strong> — HP 64, XP 2400, AC 15, dmg 20</summary>

![Canine Creep](images/gallery/monsters/05.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **64** | `0x3F` |
| XP | **2400** | `0x57` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x51` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `05.anm` | `0x05` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 3) | `0xE5` |
| Flags | multiplies | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#96 Dinobug</strong> — HP 100, XP 2000, AC 10, dmg 80</summary>

![Dinobug](images/gallery/monsters/02.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **2000** | `0x81` |
| Treasure | item drop 0, gems no, gold tier 1 | `0x28` |
| AC | **10 (flag bit6)** | `0x49` |
| Damage | **80** | `0x27` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `02.anm` | `0x02` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#97 Swarming Wasps</strong> — HP 50, XP 3000, AC 15, dmg 5</summary>

![Swarming Wasps](images/gallery/monsters/03.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **3000** | `0x5D` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **5** | `0x04` |
| Speed (0x14) | low 16, high 4 | `0x3F` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `03.anm` | `0x03` |
| Large | no | picture bit 7 |
| Group attack | swarms (chance tier 3) | `0x7F` |
| Single attack | Poison | `0x23` |
| Adds friends | 5 (flee tier 3) | `0x64` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#98 Leprechaun</strong> — HP 40, XP 4000, AC 28, dmg 20</summary>

![Leprechaun](images/gallery/monsters/08.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **4000** | `0x83` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **28 (flag bit6, flag bit7)** | `0xDB` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 1, high 2 | `0x10` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `08.anm` | `0x08` |
| Large | no | picture bit 7 |
| Group attack | vaporizes valuables (chance tier 4) | `0x8D` |
| Single attack | loose all Gold | `0x11` |
| Adds friends | 2 (flee tier 1) | `0x21` |
| Flags | — | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#99 Flaming Fear</strong> — HP 70, XP 3200, AC 18, dmg 20</summary>

![Flaming Fear](images/gallery/monsters/09.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **3200** | `0x5F` |
| Treasure | item drop 1, gems yes, gold tier 0 | `0x05` |
| AC | **18 (flag bit6, flag bit7)** | `0xD1` |
| Damage | **20** | `0xD3` |
| Speed (0x14) | low 2, high 6 | `0x51` |
| Initiative (0x18) | **18** | `0x91` |
| Sprite | `09.anm` | `0x89` |
| Large | yes | picture bit 7 |
| Group attack | breathes fire (chance tier 5) | `0xA3` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | — | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#100 Leper</strong> — HP 40, XP 1500, AC 5, dmg 10</summary>

![Leper](images/gallery/monsters/12.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **40** | `0x27` |
| XP | **1500** | `0x4E` |
| Treasure | item drop 0, gems no, gold tier 1 | `0xE8` |
| AC | **5** | `0x04` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **8** | `0x07` |
| Sprite | `12.anm` | `0x0C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 100 (flee tier 1) | `0xB9` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#101 Troll</strong> — HP 70, XP 4000, AC 13, dmg 30</summary>

![Troll](images/gallery/monsters/13.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **4000** | `0x83` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **13 (flag bit6, flag bit7)** | `0xCC` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `13.anm` | `0x8D` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 2) | `0x49` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#102 Acidic Blob</strong> — HP 60, XP 2100, AC 15, dmg 30</summary>

![Acidic Blob](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **2100** | `0x54` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 2, high 5 | `0x41` |
| Initiative (0x18) | **7** | `0xC6` |
| Sprite | `14.anm` | `0x8E` |
| Large | yes | picture bit 7 |
| Group attack | sprays acid (chance tier 3) | `0x61` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#103 Werewolf</strong> — HP 70, XP 3200, AC 17, dmg 25</summary>

![Werewolf](images/gallery/monsters/18.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **3200** | `0x5F` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x11` |
| AC | **17 (flag bit6, flag bit7)** | `0xD0` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `18.anm` | `0x92` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x22` |

</details>

<details><summary><strong>#104 Pyro Hydra</strong> — HP 80, XP 5000, AC 15, dmg 50</summary>

![Pyro Hydra](images/gallery/monsters/25.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 3, high 5 | `0x42` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `25.anm` | `0x19` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 4) | `0x83` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#105 Castle Guard</strong> — HP 70, XP 2600, AC 17, dmg 32</summary>

![Castle Guard](images/gallery/monsters/33.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **2600** | `0x59` |
| Treasure | item drop 1, gems no, gold tier 2 | `0xD1` |
| AC | **17** | `0x10` |
| Damage | **32** | `0x1F` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **19** | `0x12` |
| Sprite | `33.anm` | `0x21` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 15 (flee tier 1) | `0xAE` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#106 Thief</strong> — HP 50, XP 2800, AC 16, dmg 16</summary>

![Thief](images/gallery/monsters/39.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **2800** | `0x5B` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **16 (flag bit6)** | `0x4F` |
| Damage | **16** | `0x0F` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **26** | `0x19` |
| Sprite | `39.anm` | `0x27` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Loose all Gems | `0x72` |
| Adds friends | 6 (flee tier 1) | `0xA5` |
| Flags | archer, multiplies, single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#107 Warrior Maiden</strong> — HP 50, XP 5000, AC 19, dmg 20</summary>

![Warrior Maiden](images/gallery/monsters/42.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **5000** | `0x84` |
| Treasure | item drop 0, gems no, gold tier 1 | `0xE8` |
| AC | **19 (flag bit6, flag bit7)** | `0xD2` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `42.anm` | `0x2A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 15 (flee tier 1) | `0x2E` |
| Flags | — | — |
| Magic resist | — | `0x88` |

</details>

<details><summary><strong>#108 Swamp Thing</strong> — HP 70, XP 4000, AC 11, dmg 40</summary>

![Swamp Thing](images/gallery/monsters/50.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **4000** | `0x83` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0xF4` |
| AC | **11 (flag bit6, flag bit7)** | `0xCA` |
| Damage | **40** | `0xA3` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **17** | `0xD0` |
| Sprite | `50.anm` | `0xB2` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 3) | `0x60` |
| Single attack | Disease | `0x24` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x01` |

</details>

<details><summary><strong>#109 Iron Wizard</strong> — HP 80, XP 5000, AC 21, dmg 30</summary>

![Iron Wizard](images/gallery/monsters/59.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **5000** | `0x84` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **21 (flag bit6)** | `0x54` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 10 | `0x91` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `59.anm` | `0x3B` |
| Large | no | picture bit 7 |
| Group attack | fireballs (chance tier 3) | `0x72` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | — | — |
| Magic resist | — | `0x07` |

</details>

<details><summary><strong>#110 Mutant</strong> — HP 70, XP 3200, AC 16, dmg 30</summary>

![Mutant](images/gallery/monsters/47.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **3200** | `0x5F` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **16 (flag bit6, flag bit7)** | `0xCF` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 2, high 4 | `0x31` |
| Initiative (0x18) | **16** | `0x8F` |
| Sprite | `47.anm` | `0xAF` |
| Large | yes | picture bit 7 |
| Group attack | energy blast (chance tier 2) | `0x4F` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#111 Strangler</strong> — HP 80, XP 4000, AC 18, dmg 25</summary>

![Strangler](images/gallery/monsters/48.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **4000** | `0x83` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x12` |
| AC | **18 (flag bit6)** | `0x51` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 3, high 4 | `0x32` |
| Initiative (0x18) | **25** | `0x18` |
| Sprite | `48.anm` | `0x30` |
| Large | no | picture bit 7 |
| Group attack | paralyze (chance tier 3) | `0x7E` |
| Single attack | Collapse | `0x29` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#112 Dwarven Knight</strong> — HP 100, XP 5000, AC 23, dmg 30</summary>

![Dwarven Knight](images/gallery/monsters/06.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x9E` |
| AC | **23 (flag bit6)** | `0x56` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **24** | `0x57` |
| Sprite | `06.anm` | `0x06` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | archer | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#113 Horned Fiend</strong> — HP 80, XP 6000, AC 18, dmg 20</summary>

![Horned Fiend](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **6000** | `0x85` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0x14` |
| AC | **18 (flag bit6, flag bit7)** | `0xD1` |
| Damage | **20** | `0x53` |
| Speed (0x14) | low 3, high 2 | `0x12` |
| Initiative (0x18) | **19** | `0x52` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | gazes (chance tier 2) | `0x4A` |
| Single attack | Halves all Stats | `0x37` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | single+ | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#114 Swamp Beast</strong> — HP 100, XP 5000, AC 11, dmg 19</summary>

![Swamp Beast](images/gallery/monsters/13.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **5000** | `0x84` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0xF4` |
| AC | **11 (flag bit6)** | `0x4A` |
| Damage | **19** | `0x12` |
| Speed (0x14) | low 4, high 3 | `0x23` |
| Initiative (0x18) | **17** | `0x90` |
| Sprite | `13.anm` | `0x8D` |
| Large | yes | picture bit 7 |
| Group attack | sprays acid (chance tier 3) | `0x61` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#115 Hill Giant</strong> — HP 120, XP 5000, AC 17, dmg 70</summary>

![Hill Giant](images/gallery/monsters/15.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **120** | `0x4B` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **17 (flag bit6)** | `0x50` |
| Damage | **70** | `0x66` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **21** | `0x54` |
| Sprite | `15.anm` | `0x0F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#116 Wyvern</strong> — HP 100, XP 5000, AC 15, dmg 40</summary>

![Wyvern](images/gallery/monsters/23.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x5E` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `23.anm` | `0x17` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 12 (flee tier 2) | `0x4B` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#117 Earth Wyrm</strong> — HP 130, XP 7000, AC 19, dmg 60</summary>

![Earth Wyrm](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **130** | `0x4C` |
| XP | **7000** | `0x86` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **19 (flag bit6, flag bit7)** | `0xD2` |
| Damage | **60** | `0x65` |
| Speed (0x14) | low 3, high 5 | `0x42` |
| Initiative (0x18) | **23** | `0x56` |
| Sprite | `24.anm` | `0x18` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 3) | `0x63` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#118 White Knight</strong> — HP 100, XP 8000, AC 18, dmg 32</summary>

![White Knight](images/gallery/monsters/31.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **8000** | `0x87` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **18 (flag bit6)** | `0x51` |
| Damage | **32** | `0x5F` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **27** | `0x5A` |
| Sprite | `31.anm` | `0x1F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | archer | — |
| Magic resist | — | `0xB3` |

</details>

<details><summary><strong>#119 Necromancer</strong> — HP 60, XP 5000, AC 13, dmg 15</summary>

![Necromancer](images/gallery/monsters/36.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **13** | `0x0C` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 1, high 5 | `0x40` |
| Initiative (0x18) | **31** | `0x1E` |
| Sprite | `36.anm` | `0x24` |
| Large | no | picture bit 7 |
| Group attack | fingers of death (chance tier 5) | `0xB3` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 1) | `0x22` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#120 Mountain Man</strong> — HP 90, XP 4000, AC 11, dmg 23</summary>

![Mountain Man](images/gallery/monsters/43.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **4000** | `0x83` |
| Treasure | item drop 1, gems no, gold tier 1 | `0xE9` |
| AC | **11 (flag bit6)** | `0x4A` |
| Damage | **23** | `0x16` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x54` |
| Sprite | `43.anm` | `0x2B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 20 (flee tier 1) | `0x31` |
| Flags | archer | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#121 Gravewalker</strong> — HP 70, XP 5000, AC 15, dmg 20</summary>

![Gravewalker](images/gallery/monsters/50.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **5000** | `0x84` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **15 (flag bit6, flag bit7)** | `0xCE` |
| Damage | **20** | `0x53` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **23** | `0x56` |
| Sprite | `50.anm` | `0x32` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose experience levels | `0xB9` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#122 Phantom</strong> — HP 64, XP 6000, AC 19, dmg 30</summary>

![Phantom](images/gallery/monsters/51.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **64** | `0x3F` |
| XP | **6000** | `0x85` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **19 (flag bit6, flag bit7)** | `0xD2` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 2, high 9 | `0x81` |
| Initiative (0x18) | **21** | `0xD4` |
| Sprite | `51.anm` | `0x33` |
| Large | no | picture bit 7 |
| Group attack | drains magic (chance tier 1) | `0x2B` |
| Single attack | Spell points loose all | `0xBD` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#123 Lost Soul</strong> — HP 80, XP 6000, AC 18, dmg 25</summary>

![Lost Soul](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **6000** | `0x85` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x0C` |
| AC | **18 (flag bit6, flag bit7)** | `0xD1` |
| Damage | **25** | `0xD8` |
| Speed (0x14) | low 2, high 16 | `0xF1` |
| Initiative (0x18) | **25** | `0xD8` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | drains spell level (chance tier 5) | `0xAC` |
| Single attack | Ages (non perm) | `0xB4` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#124 Slasher</strong> — HP 60, XP 6000, AC 11, dmg 20</summary>

![Slasher](images/gallery/monsters/53.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **6000** | `0x85` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **11 (flag bit6, flag bit7)** | `0xCA` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `53.anm` | `0xB5` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Assassinates | `0x9E` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | undead | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#125 Guardian</strong> — HP 150, XP 8000, AC 13, dmg 50</summary>

![Guardian](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **8000** | `0x87` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **13 (flag bit6, flag bit7)** | `0xCC` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 1, high 3 | `0x20` |
| Initiative (0x18) | **15** | `0xCE` |
| Sprite | `54.anm` | `0x36` |
| Large | no | picture bit 7 |
| Group attack | breathes gas (chance tier 1) | `0x27` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#126 Seductress</strong> — HP 60, XP 8000, AC 9, dmg 10</summary>

![Seductress](images/gallery/monsters/58.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **8000** | `0x87` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **9** | `0x08` |
| Damage | **10** | `0x09` |
| Speed (0x14) | low 1, high 10 | `0x90` |
| Initiative (0x18) | **26** | `0x19` |
| Sprite | `58.anm` | `0x3A` |
| Large | no | picture bit 7 |
| Group attack | paralyze (chance tier 3) | `0x7E` |
| Single attack | Paralyse | `0x28` |
| Adds friends | 2 (flee tier 1) | `0x21` |
| Flags | single+ | — |
| Magic resist | — | `0x6B` |

</details>

<details><summary><strong>#127 Pixie</strong> — HP 90, XP 6000, AC 20, dmg 30</summary>

![Pixie](images/gallery/monsters/57.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **6000** | `0x85` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0x8E` |
| AC | **20 (flag bit7)** | `0x93` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **24** | `0x57` |
| Sprite | `57.anm` | `0x39` |
| Large | no | picture bit 7 |
| Group attack | casts a curse (chance tier 2) | `0x42` |
| Single attack | Loose all Gems | `0x32` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#128 Lightning Bugs</strong> — HP 80, XP 9000, AC 19, dmg 10</summary>

![Lightning Bugs](images/gallery/monsters/03.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **9000** | `0x88` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **19 (flag bit6)** | `0x52` |
| Damage | **10** | `0x89` |
| Speed (0x14) | low 10, high 5 | `0x49` |
| Initiative (0x18) | **25** | `0x58` |
| Sprite | `03.anm` | `0x03` |
| Large | no | picture bit 7 |
| Group attack | breathes lightning (chance tier 3) | `0x64` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#129 Trickster</strong> — HP 90, XP 7000, AC 19, dmg 20</summary>

![Trickster](images/gallery/monsters/08.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **7000** | `0x86` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **19 (flag bit6)** | `0x52` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `08.anm` | `0x08` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Loose all Gems | `0x12` |
| Adds friends | 3 (flee tier 1) | `0x22` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#130 Griffin</strong> — HP 150, XP 13000, AC 20, dmg 25</summary>

![Griffin](images/gallery/monsters/17.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **13000** | `0x8C` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **20 (flag bit6, flag bit7)** | `0xD3` |
| Damage | **25** | `0x58` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **22** | `0x55` |
| Sprite | `17.anm` | `0x11` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Stones | `0x2B` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#131 Pegasus</strong> — HP 120, XP 11000, AC 26, dmg 40</summary>

![Pegasus](images/gallery/monsters/21.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **120** | `0x4B` |
| XP | **11000** | `0x8A` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xFE` |
| AC | **26 (flag bit6, flag bit7)** | `0xD9` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **29** | `0xDC` |
| Sprite | `21.anm` | `0x15` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 2) | `0x47` |
| Flags | — | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#132 Gorgon</strong> — HP 150, XP 13000, AC 14, dmg 30</summary>

![Gorgon](images/gallery/monsters/22.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **13000** | `0x8C` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **14 (flag bit6)** | `0x4D` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 3, high 6 | `0x52` |
| Initiative (0x18) | **23** | `0x56` |
| Sprite | `22.anm` | `0x16` |
| Large | no | picture bit 7 |
| Group attack | gazes (chance tier 3) | `0x6A` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 2) | `0x49` |
| Flags | — | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#133 Cloud Dragon</strong> — HP 160, XP 13000, AC 19, dmg 30</summary>

![Cloud Dragon](images/gallery/monsters/23.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **160** | `0x4F` |
| XP | **13000** | `0x8C` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **19 (flag bit6, flag bit7)** | `0xD2` |
| Damage | **30** | `0x9D` |
| Speed (0x14) | low 5, high 6 | `0x54` |
| Initiative (0x18) | **26** | `0x59` |
| Sprite | `23.anm` | `0x17` |
| Large | no | picture bit 7 |
| Group attack | breathes cold (chance tier 4) | `0x85` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#134 Troubadour</strong> — HP 120, XP 7000, AC 16, dmg 30</summary>

![Troubadour](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **120** | `0x4B` |
| XP | **7000** | `0x86` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **16 (flag bit6)** | `0x4F` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0xD1` |
| Sprite | `28.anm` | `0x1C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#135 Paladin</strong> — HP 120, XP 11000, AC 24, dmg 30</summary>

![Paladin](images/gallery/monsters/30.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **120** | `0x4B` |
| XP | **11000** | `0x8A` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **24 (flag bit6)** | `0x57` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **26** | `0x59` |
| Sprite | `30.anm` | `0x1E` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#136 Elf Warrior</strong> — HP 120, XP 6000, AC 22, dmg 20</summary>

![Elf Warrior](images/gallery/monsters/32.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **120** | `0x4B` |
| XP | **6000** | `0x85` |
| Treasure | item drop 2, gems no, gold tier 2 | `0xD2` |
| AC | **22** | `0x15` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **32** | `0x1F` |
| Sprite | `32.anm` | `0x20` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 12 (flee tier 2) | `0x4B` |
| Flags | archer | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#137 Priest</strong> — HP 100, XP 6000, AC 20, dmg 12</summary>

![Priest](images/gallery/monsters/34.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **6000** | `0x85` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **20** | `0x13` |
| Damage | **12** | `0x0B` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `34.anm` | `0x22` |
| Large | no | picture bit 7 |
| Group attack | paralyze (chance tier 5) | `0xBE` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 1) | `0x23` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#138 Assassin</strong> — HP 100, XP 10000, AC 22, dmg 80</summary>

![Assassin](images/gallery/monsters/40.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **10000** | `0x89` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x12` |
| AC | **22 (flag bit6)** | `0x55` |
| Damage | **80** | `0x27` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **28** | `0x1B` |
| Sprite | `40.anm` | `0x28` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Assassinates | `0x3E` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#139 Amazon</strong> — HP 90, XP 5000, AC 12, dmg 30</summary>

![Amazon](images/gallery/monsters/42.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **5000** | `0x84` |
| Treasure | item drop 0, gems no, gold tier 1 | `0xE8` |
| AC | **12 (flag bit6)** | `0x4B` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `42.anm` | `0x2A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 10 (flee tier 1) | `0x29` |
| Flags | archer | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#140 Grim Reaper</strong> — HP 70, XP 10000, AC 16, dmg 25</summary>

![Grim Reaper](images/gallery/monsters/46.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **10000** | `0x89` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **16 (flag bit6, flag bit7)** | `0xCF` |
| Damage | **25** | `0xD8` |
| Speed (0x14) | low 2, high 16 | `0xF1` |
| Initiative (0x18) | **14** | `0x4D` |
| Sprite | `46.anm` | `0x2E` |
| Large | no | picture bit 7 |
| Group attack | fingers of death (chance tier 3) | `0x73` |
| Single attack | Kills | `0xAA` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#141 Mummy</strong> — HP 150, XP 8000, AC 11, dmg 50</summary>

![Mummy](images/gallery/monsters/49.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **8000** | `0x87` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **11 (flag bit6, flag bit7)** | `0xCA` |
| Damage | **50** | `0xA4` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **10** | `0x49` |
| Sprite | `49.anm` | `0x31` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0xA4` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#142 Bonehead</strong> — HP 90, XP 7000, AC 20, dmg 30</summary>

![Bonehead](images/gallery/monsters/45.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **7000** | `0x86` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x15` |
| AC | **20 (flag bit6, flag bit7)** | `0xD3` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **16** | `0x0F` |
| Sprite | `45.anm` | `0xAD` |
| Large | yes | picture bit 7 |
| Group attack | explodes (chance tier 2) | `0x49` |
| Single attack | Curse | `0xA6` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#143 Melting Man</strong> — HP 130, XP 9000, AC 22, dmg 30</summary>

![Melting Man](images/gallery/monsters/47.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **130** | `0x4C` |
| XP | **9000** | `0x88` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x12` |
| AC | **22 (flag bit6)** | `0x55` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **20** | `0x93` |
| Sprite | `47.anm` | `0x2F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Paralyse | `0x28` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#144 Demon Soldier</strong> — HP 200, XP 18000, AC 22, dmg 50</summary>

![Demon Soldier](images/gallery/monsters/05.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **18000** | `0x91` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **22 (flag bit6, flag bit7)** | `0xD5` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **19** | `0x52` |
| Sprite | `05.anm` | `0x05` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 30 (flee tier 2) | `0x52` |
| Flags | archer | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#145 Fire Devil</strong> — HP 150, XP 18000, AC 22, dmg 60</summary>

![Fire Devil](images/gallery/monsters/09.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **18000** | `0x91` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x15` |
| AC | **22 (flag bit6, flag bit7)** | `0xD5` |
| Damage | **60** | `0x65` |
| Speed (0x14) | low 3, high 8 | `0x72` |
| Initiative (0x18) | **19** | `0x52` |
| Sprite | `09.anm` | `0x09` |
| Large | no | picture bit 7 |
| Group attack | fireballs (chance tier 4) | `0x92` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | archer | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#146 Apparition</strong> — HP 100, XP 11000, AC 20, dmg 30</summary>

![Apparition](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **11000** | `0x8A` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0x14` |
| AC | **20 (flag bit6, flag bit7)** | `0xD3` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Ages (non perm) | `0xB4` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | undead, single+ | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#147 Vampire</strong> — HP 250, XP 25000, AC 24, dmg 60</summary>

![Vampire](images/gallery/monsters/16.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **25000** | `0x98` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **24 (flag bit6, flag bit7)** | `0xD7` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 3, high 10 | `0x92` |
| Initiative (0x18) | **16** | `0xCF` |
| Sprite | `16.anm` | `0x90` |
| Large | yes | picture bit 7 |
| Group attack | lightning bolts (chance tier 3) | `0x71` |
| Single attack | gives you Personality | `0xB8` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#148 Frost Dragon</strong> — HP 250, XP 22000, AC 22, dmg 40</summary>

![Frost Dragon](images/gallery/monsters/23.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **22000** | `0x95` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x5F` |
| AC | **22 (flag bit6, flag bit7)** | `0xD5` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 5, high 8 | `0x74` |
| Initiative (0x18) | **16** | `0xCF` |
| Sprite | `23.anm` | `0x17` |
| Large | no | picture bit 7 |
| Group attack | breathes cold (chance tier 4) | `0x85` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#149 Dinosaur</strong> — HP 250, XP 16000, AC 16, dmg 100</summary>

![Dinosaur](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **16000** | `0x8F` |
| Treasure | item drop 0, gems no, gold tier 2 | `0x10` |
| AC | **16 (flag bit6)** | `0x4F` |
| Damage | **100** | `0x29` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **21** | `0x14` |
| Sprite | `26.anm` | `0x1A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 1) | `0x25` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#150 Avenger</strong> — HP 160, XP 15000, AC 23, dmg 25</summary>

![Avenger](images/gallery/monsters/31.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **160** | `0x4F` |
| XP | **15000** | `0x8E` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x11` |
| AC | **23 (flag bit6)** | `0x56` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `31.anm` | `0x1F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | archer | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#151 Court Bowman</strong> — HP 150, XP 20000, AC 25, dmg 40</summary>

![Court Bowman](images/gallery/monsters/33.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **20000** | `0x93` |
| Treasure | item drop 2, gems no, gold tier 2 | `0xD2` |
| AC | **25** | `0x18` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 6, high 1 | `0x05` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `33.anm` | `0x21` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 12 (flee tier 2) | `0xCB` |
| Flags | archer, multiplies | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#152 Holy Man</strong> — HP 100, XP 20000, AC 20, dmg 15</summary>

![Holy Man](images/gallery/monsters/35.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **20000** | `0x93` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **20** | `0x13` |
| Damage | **15** | `0x0E` |
| Speed (0x14) | low 2, high 2 | `0x11` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `35.anm` | `0x23` |
| Large | no | picture bit 7 |
| Group attack | invokes power (chance tier 3) | `0x78` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 1) | `0x21` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#153 Court Mage</strong> — HP 100, XP 22000, AC 19, dmg 20</summary>

![Court Mage](images/gallery/monsters/37.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **22000** | `0x95` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0xD5` |
| AC | **19** | `0x12` |
| Damage | **20** | `0x53` |
| Speed (0x14) | low 1, high 16 | `0xF0` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `37.anm` | `0x25` |
| Large | no | picture bit 7 |
| Group attack | super shock (chance tier 6) | `0xD5` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#154 Warlock</strong> — HP 90, XP 21000, AC 20, dmg 19</summary>

![Warlock](images/gallery/monsters/37.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **21000** | `0x94` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0xD5` |
| AC | **20** | `0x13` |
| Damage | **19** | `0xD2` |
| Speed (0x14) | low 2, high 12 | `0xB1` |
| Initiative (0x18) | **32** | `0x1F` |
| Sprite | `37.anm` | `0x25` |
| Large | no | picture bit 7 |
| Group attack | disintegrate (chance tier 5) | `0xB4` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | — | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#155 Barbarian</strong> — HP 200, XP 16000, AC 16, dmg 30</summary>

![Barbarian](images/gallery/monsters/42.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **16000** | `0x8F` |
| Treasure | item drop 1, gems no, gold tier 2 | `0xF1` |
| AC | **16 (flag bit6)** | `0x4F` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **23** | `0x56` |
| Sprite | `42.anm` | `0x2A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 30 (flee tier 2) | `0x52` |
| Flags | archer | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#156 Royal Horseman</strong> — HP 250, XP 24000, AC 32, dmg 40</summary>

![Royal Horseman](images/gallery/monsters/44.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **24000** | `0x97` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **32 (flag bit6)** | `0x5F` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 6, high 1 | `0x05` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `44.anm` | `0x2C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#157 Court Jester</strong> — HP 80, XP 25000, AC 17, dmg 20</summary>

![Court Jester](images/gallery/monsters/60.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **80** | `0x47` |
| XP | **25000** | `0x98` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x97` |
| AC | **17 (flag bit6, flag bit7)** | `0xD0` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 3, high 5 | `0x42` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `60.anm` | `0x3C` |
| Large | no | picture bit 7 |
| Group attack | juggles party (chance tier 5) | `0xAE` |
| Single attack | Items Scrambled | `0x7C` |
| Adds friends | 2 (flee tier 1) | `0xA1` |
| Flags | archer, multiplies, single+ | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#158 Fire Faery</strong> — HP 230, XP 20000, AC 22, dmg 40</summary>

![Fire Faery](images/gallery/monsters/57.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **230** | `0x56` |
| XP | **20000** | `0x93` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x97` |
| AC | **22 (flag bit7)** | `0x95` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 3, high 8 | `0x72` |
| Initiative (0x18) | **28** | `0x1B` |
| Sprite | `57.anm` | `0x39` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 4) | `0x83` |
| Single attack | Loose all Gems | `0x32` |
| Adds friends | 6 (flee tier 2) | `0xC5` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#159 Thug Leader</strong> — HP 220, XP 20000, AC 22, dmg 30</summary>

![Thug Leader](images/gallery/monsters/39.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **220** | `0x55` |
| XP | **20000** | `0x93` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **22 (flag bit6)** | `0x55` |
| Damage | **30** | `0x1D` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `39.anm` | `0x27` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Collapse | `0x69` |
| Adds friends | 8 (flee tier 2) | `0xC7` |
| Flags | archer, multiplies, single+ | — |
| Magic resist | — | `0x01` |

</details>

<details><summary><strong>#160 Dino Spider</strong> — HP 250, XP 20000, AC 20, dmg 100</summary>

![Dino Spider](images/gallery/monsters/01.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **20000** | `0x93` |
| Treasure | item drop 0, gems no, gold tier 2 | `0x10` |
| AC | **20 (flag bit6)** | `0x53` |
| Damage | **100** | `0x29` |
| Speed (0x14) | low 2, high 5 | `0x41` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `01.anm` | `0x01` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 3) | `0x60` |
| Single attack | Poison | `0x23` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#161 Plant Golem</strong> — HP 250, XP 30000, AC 30, dmg 60</summary>

![Plant Golem](images/gallery/monsters/13.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **30000** | `0x9D` |
| Treasure | item drop 1, gems yes, gold tier 0 | `0x05` |
| AC | **30 (flag bit6, flag bit7)** | `0xDD` |
| Damage | **60** | `0x25` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **14** | `0x0D` |
| Sprite | `13.anm` | `0x0D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x87` |

</details>

<details><summary><strong>#162 Stone Golem</strong> — HP 250, XP 40000, AC 30, dmg 70</summary>

![Stone Golem](images/gallery/monsters/15.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **40000** | `0xA3` |
| Treasure | item drop 1, gems yes, gold tier 0 | `0x05` |
| AC | **30 (flag bit6, flag bit7)** | `0xDD` |
| Damage | **70** | `0x26` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `15.anm` | `0x0F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0xA7` |

</details>

<details><summary><strong>#163 War Eagle</strong> — HP 300, XP 25000, AC 21, dmg 70</summary>

![War Eagle](images/gallery/monsters/17.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **25000** | `0x98` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x11` |
| AC | **21 (flag bit6, flag bit7)** | `0xD4` |
| Damage | **70** | `0x66` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **28** | `0x5B` |
| Sprite | `17.anm` | `0x11` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#164 Guardian Hound</strong> — HP 200, XP 20000, AC 15, dmg 80</summary>

![Guardian Hound](images/gallery/monsters/18.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **20000** | `0x93` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **15 (flag bit6, flag bit7)** | `0xCE` |
| Damage | **80** | `0x27` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **32** | `0x1F` |
| Sprite | `18.anm` | `0x12` |
| Large | no | picture bit 7 |
| Group attack | breathes acid (chance tier 3) | `0x68` |
| Single attack | nothing | `0x00` |
| Adds friends | 6 (flee tier 3) | `0xE5` |
| Flags | multiplies | — |
| Magic resist | — | `0x42` |

</details>

<details><summary><strong>#165 Minotaur</strong> — HP 150, XP 30000, AC 30, dmg 80</summary>

![Minotaur](images/gallery/monsters/22.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **30000** | `0x9D` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **30 (flag bit6, flag bit7)** | `0xDD` |
| Damage | **80** | `0xE7` |
| Speed (0x14) | low 2, high 5 | `0x41` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `22.anm` | `0x96` |
| Large | yes | picture bit 7 |
| Group attack | fireballs (chance tier 3) | `0x72` |
| Single attack | Halves all Stats | `0x17` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#166 Fire Dragon</strong> — HP 300, XP 40000, AC 25, dmg 50</summary>

![Fire Dragon](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **40000** | `0xA3` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **25 (flag bit6, flag bit7)** | `0xD8` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 5, high 10 | `0x94` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `24.anm` | `0x18` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 5) | `0xA3` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#167 Shadow Rogue</strong> — HP 150, XP 25000, AC 23, dmg 30</summary>

![Shadow Rogue](images/gallery/monsters/38.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **25000** | `0x98` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **23 (flag bit6)** | `0x56` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 6, high 1 | `0x05` |
| Initiative (0x18) | **32** | `0x5F` |
| Sprite | `38.anm` | `0x26` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose all Gold | `0x71` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#168 Crusader</strong> — HP 200, XP 20000, AC 29, dmg 40</summary>

![Crusader](images/gallery/monsters/30.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **20000** | `0x93` |
| Treasure | item drop 2, gems no, gold tier 2 | `0xD2` |
| AC | **29 (flag bit6, flag bit7)** | `0xDC` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `30.anm` | `0x1E` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 5 (flee tier 2) | `0x44` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#169 Chancellor</strong> — HP 90, XP 30000, AC 20, dmg 20</summary>

![Chancellor](images/gallery/monsters/35.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **30000** | `0x9D` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0xF5` |
| AC | **20** | `0x13` |
| Damage | **20** | `0x13` |
| Speed (0x14) | low 1, high 16 | `0xF0` |
| Initiative (0x18) | **28** | `0x1B` |
| Sprite | `35.anm` | `0x23` |
| Large | no | picture bit 7 |
| Group attack | super shock (chance tier 5) | `0xB5` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 1) | `0x21` |
| Flags | — | — |
| Magic resist | — | `0xA2` |

</details>

<details><summary><strong>#170 Ghost</strong> — HP 200, XP 40000, AC 17, dmg 30</summary>

![Ghost](images/gallery/monsters/51.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **40000** | `0xA3` |
| Treasure | item drop 0, gems yes, gold tier 1 | `0x0C` |
| AC | **17 (flag bit6, flag bit7)** | `0xD0` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `51.anm` | `0x33` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Ages (PERM) | `0xB5` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x27` |

</details>

<details><summary><strong>#171 Dead Head</strong> — HP 250, XP 25000, AC 15, dmg 50</summary>

![Dead Head](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **25000** | `0x98` |
| Treasure | item drop 1, gems yes, gold tier 0 | `0x05` |
| AC | **15 (flag bit6, flag bit7)** | `0xCE` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **23** | `0x16` |
| Sprite | `54.anm` | `0x36` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose Experience | `0x1B` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#172 Enchantress</strong> — HP 100, XP 25000, AC 13, dmg 25</summary>

![Enchantress](images/gallery/monsters/58.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **25000** | `0x98` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **13** | `0x0C` |
| Damage | **25** | `0x58` |
| Speed (0x14) | low 1, high 10 | `0x90` |
| Initiative (0x18) | **50** | `0x64` |
| Sprite | `58.anm` | `0x3A` |
| Large | no | picture bit 7 |
| Group attack | dancing sword (chance tier 5) | `0xB6` |
| Single attack | Spell points loose all | `0x1D` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#173 Warbot</strong> — HP 300, XP 40000, AC 25, dmg 60</summary>

![Warbot](images/gallery/monsters/59.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **40000** | `0xA3` |
| Treasure | item drop 0, gems yes, gold tier 0 | `0x04` |
| AC | **25 (flag bit6)** | `0x58` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 3, high 16 | `0xF2` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `59.anm` | `0x3B` |
| Large | no | picture bit 7 |
| Group attack | disintegrate (chance tier 6) | `0xD4` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#174 Stalker</strong> — HP 140, XP 30000, AC 24, dmg 40</summary>

![Stalker](images/gallery/monsters/19.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **140** | `0x4D` |
| XP | **30000** | `0x9D` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **24 (flag bit7)** | `0x97` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `19.anm` | `0x13` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 8 (flee tier 2) | `0xC7` |
| Flags | multiplies | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#175 Hatchet Man</strong> — HP 200, XP 23000, AC 25, dmg 32</summary>

![Hatchet Man](images/gallery/monsters/43.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **23000** | `0x96` |
| Treasure | item drop 2, gems no, gold tier 3 | `0x1A` |
| AC | **25 (flag bit6)** | `0x58` |
| Damage | **32** | `0x1F` |
| Speed (0x14) | low 5, high 1 | `0x04` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `43.anm` | `0x2B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Assassinates | `0x5E` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#176 Dwarven Elder</strong> — HP 300, XP 70000, AC 24, dmg 80</summary>

![Dwarven Elder](images/gallery/monsters/06.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **24 (flag bit6, flag bit7)** | `0xD7` |
| Damage | **80** | `0x67` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **32** | `0x5F` |
| Sprite | `06.anm` | `0x06` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x62` |

</details>

<details><summary><strong>#177 Ooze Warrior</strong> — HP 350, XP 60000, AC 22, dmg 70</summary>

![Ooze Warrior](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **350** | `0x62` |
| XP | **60000** | `0xA5` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **22 (flag bit6, flag bit7)** | `0xD5` |
| Damage | **70** | `0xE6` |
| Speed (0x14) | low 3, high 10 | `0x92` |
| Initiative (0x18) | **24** | `0xD7` |
| Sprite | `14.anm` | `0x8E` |
| Large | yes | picture bit 7 |
| Group attack | sprays acid (chance tier 3) | `0x61` |
| Single attack | gives you Personality | `0x38` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#178 Roc</strong> — HP 400, XP 70000, AC 21, dmg 100</summary>

![Roc](images/gallery/monsters/17.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **400** | `0x67` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 2, gems no, gold tier 2 | `0xF2` |
| AC | **21 (flag bit6, flag bit7)** | `0xD4` |
| Damage | **100** | `0x29` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **60** | `0x25` |
| Sprite | `17.anm` | `0x11` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#179 Dagger Jaw</strong> — HP 300, XP 60000, AC 22, dmg 150</summary>

![Dagger Jaw](images/gallery/monsters/20.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **60000** | `0xA5` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x11` |
| AC | **22 (flag bit6, flag bit7)** | `0xD5` |
| Damage | **150** | `0x6E` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `20.anm` | `0x14` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x03` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#180 Armored Dragon</strong> — HP 400, XP 80000, AC 31, dmg 80</summary>

![Armored Dragon](images/gallery/monsters/23.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **400** | `0x67` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x9F` |
| AC | **31 (flag bit6, flag bit7)** | `0xDE` |
| Damage | **80** | `0x67` |
| Speed (0x14) | low 5, high 10 | `0x94` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `23.anm` | `0x17` |
| Large | no | picture bit 7 |
| Group attack | breathes gas (chance tier 6) | `0xC7` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 2) | `0x41` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#181 Tyrannosaurus</strong> — HP 500, XP 70000, AC 24, dmg 90</summary>

![Tyrannosaurus](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 0, gems yes, gold tier 2 | `0x14` |
| AC | **24 (flag bit6)** | `0x57` |
| Damage | **90** | `0x28` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **24** | `0x17` |
| Sprite | `26.anm` | `0x1A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#182 Valiant Knight</strong> — HP 300, XP 80000, AC 32, dmg 50</summary>

![Valiant Knight](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0xD7` |
| AC | **32 (flag bit6, flag bit7)** | `0xDF` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 6, high 1 | `0x05` |
| Initiative (0x18) | **60** | `0x65` |
| Sprite | `28.anm` | `0x1C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | archer | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#183 Endless Knight</strong> — HP 300, XP 80000, AC 50, dmg 50</summary>

![Endless Knight](images/gallery/monsters/29.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 3, gems yes, gold tier 0 | `0x07` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 8, high 1 | `0x07` |
| Initiative (0x18) | **50** | `0x64` |
| Sprite | `29.anm` | `0x1D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 10 (flee tier 3) | `0x69` |
| Flags | — | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#184 Archer</strong> — HP 250, XP 80000, AC 31, dmg 50</summary>

![Archer](images/gallery/monsters/33.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 2, gems no, gold tier 2 | `0xD2` |
| AC | **31** | `0x1E` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 6, high 6 | `0x55` |
| Initiative (0x18) | **50** | `0x24` |
| Sprite | `33.anm` | `0x21` |
| Large | no | picture bit 7 |
| Group attack | lightning bolts (chance tier 2) | `0x51` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 2) | `0x45` |
| Flags | archer | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#185 Wizard</strong> — HP 150, XP 70000, AC 22, dmg 25</summary>

![Wizard](images/gallery/monsters/37.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **22** | `0x15` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 1, high 12 | `0xB0` |
| Initiative (0x18) | **60** | `0x25` |
| Sprite | `37.anm` | `0x25` |
| Large | no | picture bit 7 |
| Group attack | incinerate (chance tier 6) | `0xD7` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x82` |

</details>

<details><summary><strong>#186 Crypt Fiend</strong> — HP 150, XP 80000, AC 32, dmg 40</summary>

![Crypt Fiend](images/gallery/monsters/49.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **32 (flag bit6, flag bit7)** | `0xDF` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 3, high 16 | `0xF2` |
| Initiative (0x18) | **24** | `0x57` |
| Sprite | `49.anm` | `0x31` |
| Large | no | picture bit 7 |
| Group attack | fingers of death (chance tier 6) | `0xD3` |
| Single attack | loose 1 level | `0x96` |
| Adds friends | 12 (flee tier 3) | `0x6B` |
| Flags | undead | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#187 Phase Spirit</strong> — HP 200, XP 60000, AC 60, dmg 40</summary>

![Phase Spirit](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **60000** | `0xA5` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x15` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 4, high 3 | `0x23` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | drains magic (chance tier 5) | `0xAB` |
| Single attack | Spell points loose all | `0x9D` |
| Adds friends | 20 (flee tier 3) | `0x71` |
| Flags | undead | — |
| Magic resist | — | `0x67` |

</details>

<details><summary><strong>#188 Sorceress</strong> — HP 150, XP 70000, AC 18, dmg 25</summary>

![Sorceress](images/gallery/monsters/58.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **150** | `0x4E` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **18** | `0x11` |
| Damage | **25** | `0x58` |
| Speed (0x14) | low 1, high 16 | `0xF0` |
| Initiative (0x18) | **50** | `0x64` |
| Sprite | `58.anm` | `0x3A` |
| Large | no | picture bit 7 |
| Group attack | incinerate (chance tier 5) | `0xB7` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#189 Mystic Clown</strong> — HP 100, XP 120000, AC 16, dmg 30</summary>

![Mystic Clown](images/gallery/monsters/60.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **120000** | `0xAB` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0xF7` |
| AC | **16 (flag bit6, flag bit7)** | `0xCF` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 3, high 8 | `0x72` |
| Initiative (0x18) | **32** | `0x5F` |
| Sprite | `60.anm` | `0x3C` |
| Large | no | picture bit 7 |
| Group attack | juggles party (chance tier 5) | `0xAE` |
| Single attack | Random Effect | `0x3F` |
| Adds friends | 4 (flee tier 2) | `0xC3` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#190 Spido Bug</strong> — HP 300, XP 70000, AC 22, dmg 70</summary>

![Spido Bug](images/gallery/monsters/01.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **70000** | `0xA6` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **22** | `0x15` |
| Damage | **70** | `0xA6` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **40** | `0xA3` |
| Sprite | `01.anm` | `0x81` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#191 Living Dead</strong> — HP 180, XP 60000, AC 50, dmg 70</summary>

![Living Dead](images/gallery/monsters/47.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **180** | `0x51` |
| XP | **60000** | `0xA5` |
| Treasure | item drop 1, gems yes, gold tier 1 | `0x0D` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **70** | `0xE6` |
| Speed (0x14) | low 4, high 10 | `0x93` |
| Initiative (0x18) | **32** | `0x9F` |
| Sprite | `47.anm` | `0xAF` |
| Large | yes | picture bit 7 |
| Group attack | fingers of death (chance tier 4) | `0x93` |
| Single attack | Kills | `0xAA` |
| Adds friends | 8 (flee tier 3) | `0x67` |
| Flags | undead, single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#192 Devil's Mouse</strong> — HP 500, XP 180000, AC 31, dmg 120</summary>

![Devil's Mouse](images/gallery/monsters/04.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **180000** | `0xB1` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x12` |
| AC | **31 (flag bit6, flag bit7)** | `0xDE` |
| Damage | **120** | `0x6B` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **32** | `0x5F` |
| Sprite | `04.anm` | `0x84` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Collapse | `0x29` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#193 Fire Elemental</strong> — HP 250, XP 180000, AC 26, dmg 50</summary>

![Fire Elemental](images/gallery/monsters/09.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **180000** | `0xB1` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **26 (flag bit6, flag bit7)** | `0xD9` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 6, high 8 | `0x75` |
| Initiative (0x18) | **30** | `0x9D` |
| Sprite | `09.anm` | `0x09` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 3) | `0x63` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#194 Air Elemental</strong> — HP 250, XP 180000, AC 26, dmg 50</summary>

![Air Elemental](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **180000** | `0xB1` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **26 (flag bit6, flag bit7)** | `0xD9` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 6, high 6 | `0x55` |
| Initiative (0x18) | **30** | `0x5D` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | breathes cold (chance tier 4) | `0x85` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#195 Mist Rider</strong> — HP 350, XP 230000, AC 50, dmg 30</summary>

![Mist Rider](images/gallery/monsters/21.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **350** | `0x62` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **30** | `0x9D` |
| Speed (0x14) | low 8, high 8 | `0x77` |
| Initiative (0x18) | **70** | `0xE6` |
| Sprite | `21.anm` | `0x15` |
| Large | no | picture bit 7 |
| Group attack | breathes cold (chance tier 3) | `0x65` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#196 Magic Serpent</strong> — HP 800, XP 250000, AC 40, dmg 120</summary>

![Magic Serpent](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **800** | `0x87` |
| XP | **250000** | `0xB8` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **120** | `0x6B` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **70** | `0x66` |
| Sprite | `24.anm` | `0x18` |
| Large | no | picture bit 7 |
| Group attack | breathes gas (chance tier 5) | `0xA7` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#197 Cron Man Trap</strong> — HP 400, XP 230000, AC 21, dmg 40</summary>

![Cron Man Trap](images/gallery/monsters/27.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **400** | `0x67` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 0, gems no, gold tier 3 | `0x38` |
| AC | **21** | `0x14` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **30** | `0x1D` |
| Sprite | `27.anm` | `0x1B` |
| Large | no | picture bit 7 |
| Group attack | explodes (chance tier 2) | `0x49` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x0B` |

</details>

<details><summary><strong>#198 Dark Knight</strong> — HP 700, XP 250000, AC 60, dmg 40</summary>

![Dark Knight](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **700** | `0x86` |
| XP | **250000** | `0xB8` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x12` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 10, high 1 | `0x09` |
| Initiative (0x18) | **80** | `0xE7` |
| Sprite | `28.anm` | `0x9C` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | halves experience level | `0x7A` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#199 Sorcerer</strong> — HP 300, XP 150000, AC 24, dmg 30</summary>

![Sorcerer](images/gallery/monsters/36.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **150000** | `0xAE` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **24** | `0x17` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 2, high 12 | `0xB1` |
| Initiative (0x18) | **70** | `0x66` |
| Sprite | `36.anm` | `0x24` |
| Large | no | picture bit 7 |
| Group attack | inferno (chance tier 6) | `0xDA` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 2) | `0x43` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#200 Kensai</strong> — HP 500, XP 190000, AC 40, dmg 32</summary>

![Kensai](images/gallery/monsters/40.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **190000** | `0xB2` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xF6` |
| AC | **40 (flag bit6)** | `0x63` |
| Damage | **32** | `0x1F` |
| Speed (0x14) | low 8, high 1 | `0x07` |
| Initiative (0x18) | **60** | `0x25` |
| Sprite | `40.anm` | `0x28` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#201 Jouster</strong> — HP 500, XP 210000, AC 50, dmg 80</summary>

![Jouster](images/gallery/monsters/44.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **210000** | `0xB4` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0xD7` |
| AC | **50 (flag bit6)** | `0x64` |
| Damage | **80** | `0x27` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `44.anm` | `0x2C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#202 Devil's Envoy</strong> — HP 500, XP 220000, AC 40, dmg 50</summary>

![Devil's Envoy](images/gallery/monsters/46.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **220000** | `0xB5` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x15` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 5, high 6 | `0x54` |
| Initiative (0x18) | **32** | `0x5F` |
| Sprite | `46.anm` | `0xAE` |
| Large | yes | picture bit 7 |
| Group attack | fireballs (chance tier 3) | `0x72` |
| Single attack | loose 1 level | `0x16` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#203 Ethereal Being</strong> — HP 250, XP 240000, AC 70, dmg 30</summary>

![Ethereal Being](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **240000** | `0xB7` |
| Treasure | item drop 1, gems yes, gold tier 2 | `0x15` |
| AC | **70 (flag bit6, flag bit7)** | `0xE6` |
| Damage | **30** | `0xDD` |
| Speed (0x14) | low 10, high 1 | `0x09` |
| Initiative (0x18) | **100** | `0xE9` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | halves experience level | `0x3A` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | single+ | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#204 Death's Agent</strong> — HP 600, XP 230000, AC 40, dmg 50</summary>

![Death's Agent](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **600** | `0x7B` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 9, high 16 | `0xF8` |
| Initiative (0x18) | **32** | `0xDF` |
| Sprite | `54.anm` | `0xB6` |
| Large | yes | picture bit 7 |
| Group attack | lightning bolts (chance tier 4) | `0x91` |
| Single attack | Ages (non perm) | `0x14` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#205 Alien Probe</strong> — HP 500, XP 230000, AC 31, dmg 50</summary>

![Alien Probe](images/gallery/monsters/59.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **31 (flag bit6)** | `0x5E` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `59.anm` | `0x3B` |
| Large | no | picture bit 7 |
| Group attack | incinerate (chance tier 6) | `0xD7` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#206 Element Hydra</strong> — HP 600, XP 230000, AC 40, dmg 40</summary>

![Element Hydra](images/gallery/monsters/25.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **600** | `0x7B` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0x0E` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 8, high 6 | `0x57` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `25.anm` | `0x19` |
| Large | no | picture bit 7 |
| Group attack | breathes energy (chance tier 3) | `0x66` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#207 Monster Masher</strong> — HP 500, XP 250000, AC 40, dmg 60</summary>

![Monster Masher](images/gallery/monsters/48.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x84` |
| XP | **250000** | `0xB8` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0xD6` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **60** | `0x25` |
| Speed (0x14) | low 6, high 4 | `0x35` |
| Initiative (0x18) | **50** | `0x24` |
| Sprite | `48.anm` | `0x30` |
| Large | no | picture bit 7 |
| Group attack | disintegrate (chance tier 3) | `0x74` |
| Single attack | Kills | `0x2A` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#208 Devil King</strong> — HP 5000, XP 30000000, AC 60, dmg 250</summary>

![Devil King](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **5000** | `0xB1` |
| XP | **30000000** | `0xFD` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **250** | `0xF8` |
| Speed (0x14) | low 6, high 16 | `0xF5` |
| Initiative (0x18) | **110** | `0xEA` |
| Sprite | `10.anm` | `0x8A` |
| Large | yes | picture bit 7 |
| Group attack | implosion (chance tier 1) | `0x39` |
| Single attack | Eradicates | `0x2C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0xE3` |

</details>

<details><summary><strong>#209 Titan</strong> — HP 2000, XP 1500000, AC 40, dmg 120</summary>

![Titan](images/gallery/monsters/15.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2000** | `0x93` |
| XP | **1500000** | `0xCE` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **120** | `0x6B` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **60** | `0x65` |
| Sprite | `15.anm` | `0x8F` |
| Large | yes | picture bit 7 |
| Group attack | dancing sword (chance tier 4) | `0x96` |
| Single attack | Collapse | `0x29` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#210 Ancient Dragon</strong> — HP 5000, XP 20000000, AC 50, dmg 200</summary>

![Ancient Dragon](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **5000** | `0xB1` |
| XP | **20000000** | `0xF3` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **200** | `0x73` |
| Speed (0x14) | low 8, high 16 | `0xF7` |
| Initiative (0x18) | **70** | `0x66` |
| Sprite | `24.anm` | `0x98` |
| Large | yes | picture bit 7 |
| Group attack | breathes energy (chance tier 5) | `0xA6` |
| Single attack | nothing | `0x00` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#211 Reptoid</strong> — HP 2500, XP 1000000, AC 32, dmg 50</summary>

![Reptoid](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2500** | `0x98` |
| XP | **1000000** | `0xE0` |
| Treasure | item drop 1, gems no, gold tier 2 | `0x31` |
| AC | **32 (flag bit6, flag bit7)** | `0xDF` |
| Damage | **50** | `0x64` |
| Speed (0x14) | low 10, high 1 | `0x09` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `26.anm` | `0x1A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | — | — |
| Magic resist | — | `0x23` |

</details>

<details><summary><strong>#212 Cuisinart</strong> — HP 1000, XP 20000000, AC 60, dmg 250</summary>

![Cuisinart](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **20000000** | `0xF3` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x5F` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **250** | `0x38` |
| Speed (0x14) | low 16, high 1 | `0x0F` |
| Initiative (0x18) | **160** | `0x2F` |
| Sprite | `28.anm` | `0x9C` |
| Large | yes | picture bit 7 |
| Group attack | frenzies (chance tier 1) | `0x3D` |
| Single attack | nothing | `0x00` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#213 Holy Warrior</strong> — HP 1000, XP 3000000, AC 80, dmg 60</summary>

![Holy Warrior](images/gallery/monsters/30.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **3000000** | `0xE2` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0xDF` |
| AC | **80 (flag bit6, flag bit7)** | `0xE7` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 12, high 1 | `0x0B` |
| Initiative (0x18) | **80** | `0xE7` |
| Sprite | `30.anm` | `0x1E` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#214 Elven Archer</strong> — HP 1000, XP 1500000, AC 40, dmg 40</summary>

![Elven Archer](images/gallery/monsters/32.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **1500000** | `0xCE` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0xDF` |
| AC | **40 (flag bit6)** | `0x63` |
| Damage | **40** | `0x63` |
| Speed (0x14) | low 14, high 1 | `0x0D` |
| Initiative (0x18) | **90** | `0x68` |
| Sprite | `32.anm` | `0x20` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | archer | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#215 High Priest</strong> — HP 1000, XP 3000000, AC 32, dmg 30</summary>

![High Priest](images/gallery/monsters/35.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **3000000** | `0xE2` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **32** | `0x1F` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 4, high 6 | `0x53` |
| Initiative (0x18) | **40** | `0x63` |
| Sprite | `35.anm` | `0x23` |
| Large | no | picture bit 7 |
| Group attack | invokes power (chance tier 3) | `0x78` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#216 Master Robber</strong> — HP 1000, XP 2000000, AC 40, dmg 40</summary>

![Master Robber](images/gallery/monsters/38.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **2000000** | `0xE1` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **40 (flag bit6)** | `0x63` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 8, high 16 | `0xF7` |
| Initiative (0x18) | **70** | `0x26` |
| Sprite | `38.anm` | `0x26` |
| Large | no | picture bit 7 |
| Group attack | vaporizes valuables (chance tier 5) | `0xAD` |
| Single attack | Loose all Valuables | `0x53` |
| Adds friends | 4 (flee tier 3) | `0x63` |
| Flags | archer | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#217 Master Ninja</strong> — HP 1000, XP 2000000, AC 60, dmg 40</summary>

![Master Ninja](images/gallery/monsters/40.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **2000000** | `0xE1` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **60 (flag bit6)** | `0x65` |
| Damage | **40** | `0x23` |
| Speed (0x14) | low 12, high 1 | `0x0B` |
| Initiative (0x18) | **110** | `0x2A` |
| Sprite | `40.anm` | `0x28` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Assassinates | `0x7E` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#218 Lich Lord</strong> — HP 2000, XP 6000000, AC 40, dmg 50</summary>

![Lich Lord](images/gallery/monsters/46.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2000** | `0x93` |
| XP | **6000000** | `0xE5` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **50** | `0x64` |
| Sprite | `46.anm` | `0xAE` |
| Large | yes | picture bit 7 |
| Group attack | implosion (chance tier 3) | `0x79` |
| Single attack | Eradicates | `0xAC` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | undead, single+ | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#219 Time Lord</strong> — HP 3000, XP 15000000, AC 110, dmg 150</summary>

![Time Lord](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **3000** | `0x9D` |
| XP | **15000000** | `0xEE` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **110 (flag bit7)** | `0xAA` |
| Damage | **150** | `0xEE` |
| Speed (0x14) | low 12, high 16 | `0xFB` |
| Initiative (0x18) | **210** | `0xF4` |
| Sprite | `52.anm` | `0xB4` |
| Large | yes | picture bit 7 |
| Group attack | invokes power (chance tier 3) | `0x78` |
| Single attack | Random Effect | `0x1F` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0xE3` |

</details>

<details><summary><strong>#220 Orc God</strong> — HP 50000, XP 15000000, AC 40, dmg 200</summary>

![Orc God](images/gallery/monsters/11.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50000** | `0xF1` |
| XP | **15000000** | `0xEE` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **200** | `0xF3` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **70** | `0xE6` |
| Sprite | `11.anm` | `0x8B` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#221 Death in a Box</strong> — HP 2000, XP 9000000, AC 40, dmg 100</summary>

![Death in a Box](images/gallery/monsters/59.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2000** | `0x93` |
| XP | **9000000** | `0xE8` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x1E` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **100** | `0x69` |
| Speed (0x14) | low 8, high 16 | `0xF7` |
| Initiative (0x18) | **60** | `0xE5` |
| Sprite | `59.anm` | `0x3B` |
| Large | no | picture bit 7 |
| Group attack | disintegrate (chance tier 5) | `0xB4` |
| Single attack | Eradicates | `0x2C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#222 Mega Troll</strong> — HP 2500, XP 4000000, AC 50, dmg 170</summary>

![Mega Troll](images/gallery/monsters/13.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2500** | `0x98` |
| XP | **4000000** | `0xE3` |
| Treasure | item drop 3, gems no, gold tier 3 | `0x1B` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **170** | `0xF0` |
| Speed (0x14) | low 8, high 1 | `0x07` |
| Initiative (0x18) | **60** | `0xE5` |
| Sprite | `13.anm` | `0x8D` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#223 Cat from Hell</strong> — HP 2000, XP 10000000, AC 40, dmg 100</summary>

![Cat from Hell](images/gallery/monsters/19.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2000** | `0x93` |
| XP | **10000000** | `0xE9` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0x3E` |
| AC | **40 (flag bit6, flag bit7)** | `0xE3` |
| Damage | **100** | `0xE9` |
| Speed (0x14) | low 6, high 7 | `0x65` |
| Initiative (0x18) | **70** | `0xA6` |
| Sprite | `19.anm` | `0x13` |
| Large | no | picture bit 7 |
| Group attack | invokes power (chance tier 3) | `0x78` |
| Single attack | loose Experience | `0x3B` |
| Adds friends | 3 (flee tier 3) | `0x62` |
| Flags | single+ | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#224 Earth Elementl</strong> — HP 250, XP 180000, AC 26, dmg 50</summary>

![Earth Elementl](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **180000** | `0xB1` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **26 (flag bit6, flag bit7)** | `0xD9` |
| Damage | **50** | `0xA4` |
| Speed (0x14) | low 6, high 8 | `0x75` |
| Initiative (0x18) | **30** | `0x9D` |
| Sprite | `54.anm` | `0x36` |
| Large | no | picture bit 7 |
| Group attack | breathes acid (chance tier 3) | `0x68` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 0) | `0x01` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#225 Water Elementl</strong> — HP 250, XP 180000, AC 26, dmg 50</summary>

![Water Elementl](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **180000** | `0xB1` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **26 (flag bit6, flag bit7)** | `0xD9` |
| Damage | **50** | `0xA4` |
| Speed (0x14) | low 6, high 8 | `0x75` |
| Initiative (0x18) | **30** | `0xDD` |
| Sprite | `14.anm` | `0x0E` |
| Large | no | picture bit 7 |
| Group attack | breathes cold (chance tier 3) | `0x65` |
| Single attack | nothing | `0x00` |
| Adds friends | 2 (flee tier 3) | `0x61` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#226 Gnasher</strong> — HP 25, XP 700, AC 8, dmg 10</summary>

![Gnasher](images/gallery/monsters/55.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **25** | `0x18` |
| XP | **700** | `0x46` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **8** | `0x07` |
| Damage | **10** | `0x49` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **22** | `0x15` |
| Sprite | `55.anm` | `0x37` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 12 (flee tier 2) | `0xCB` |
| Flags | multiplies | — |
| Magic resist | — | `0x02` |

</details>

<details><summary><strong>#227 Chomper</strong> — HP 50, XP 1200, AC 15, dmg 8</summary>

![Chomper](images/gallery/monsters/55.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **1200** | `0x4B` |
| Treasure | item drop 1, gems no, gold tier 0 | `0x21` |
| AC | **15 (flag bit6)** | `0x4E` |
| Damage | **8** | `0x47` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **26** | `0x19` |
| Sprite | `55.anm` | `0x37` |
| Large | no | picture bit 7 |
| Group attack | frenzies (chance tier 2) | `0x5D` |
| Single attack | nothing | `0x00` |
| Adds friends | 12 (flee tier 3) | `0xEB` |
| Flags | multiplies | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#228 Mutant Fish</strong> — HP 6, XP 200, AC 6, dmg 12</summary>

![Mutant Fish](images/gallery/monsters/55.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **6** | `0x05` |
| XP | **200** | `0x41` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x20` |
| AC | **6** | `0x05` |
| Damage | **12** | `0x4B` |
| Speed (0x14) | low 1, high 1 | `0x00` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `55.anm` | `0x37` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x23` |
| Adds friends | 14 (flee tier 2) | `0xCD` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x00` |

</details>

<details><summary><strong>#229 Sea Monster</strong> — HP 70, XP 4000, AC 16, dmg 30</summary>

![Sea Monster](images/gallery/monsters/55.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **4000** | `0x83` |
| Treasure | item drop 2, gems no, gold tier 1 | `0x2A` |
| AC | **16 (flag bit7)** | `0x8F` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 3, high 4 | `0x32` |
| Initiative (0x18) | **18** | `0x11` |
| Sprite | `55.anm` | `0xB7` |
| Large | yes | picture bit 7 |
| Group attack | gazes (chance tier 2) | `0x4A` |
| Single attack | nothing | `0x00` |
| Adds friends | 3 (flee tier 2) | `0x42` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#230 Aquasaurus</strong> — HP 160, XP 9000, AC 25, dmg 70</summary>

![Aquasaurus](images/gallery/monsters/55.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **160** | `0x4F` |
| XP | **9000** | `0x88` |
| Treasure | item drop 0, gems no, gold tier 2 | `0x10` |
| AC | **25 (flag bit6)** | `0x58` |
| Damage | **70** | `0x66` |
| Speed (0x14) | low 2, high 1 | `0x01` |
| Initiative (0x18) | **20** | `0x13` |
| Sprite | `55.anm` | `0x37` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 40 (flee tier 2) | `0x53` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#231 Cosmic Sludge</strong> — HP 130, XP 11000, AC 25, dmg 30</summary>

![Cosmic Sludge](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **130** | `0x4C` |
| XP | **11000** | `0x8A` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x52` |
| AC | **25 (flag bit6)** | `0x58` |
| Damage | **30** | `0x5D` |
| Speed (0x14) | low 3, high 1 | `0x02` |
| Initiative (0x18) | **20** | `0xD3` |
| Sprite | `14.anm` | `0x0E` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Disease | `0x24` |
| Adds friends | 6 (flee tier 3) | `0x65` |
| Flags | single+ | — |
| Magic resist | — | `0x07` |

</details>

<details><summary><strong>#232 Sarakin</strong> — HP 250, XP 150000, AC 25, dmg 40</summary>

![Sarakin](images/gallery/monsters/51.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **250** | `0x58` |
| XP | **150000** | `0xAE` |
| Treasure | item drop 2, gems yes, gold tier 3 | `0xDE` |
| AC | **25 (flag bit7)** | `0x98` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 2, high 5 | `0x41` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `51.anm` | `0x33` |
| Large | no | picture bit 7 |
| Group attack | gazes (chance tier 2) | `0x4A` |
| Single attack | Ages (PERM) | `0x35` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x67` |

</details>

<details><summary><strong>#233 The Long One</strong> — HP 300, XP 400000, AC 30, dmg 70</summary>

![The Long One](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **400000** | `0xC3` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x97` |
| AC | **30 (flag bit6, flag bit7)** | `0xDD` |
| Damage | **70** | `0xE6` |
| Speed (0x14) | low 3, high 4 | `0x32` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `24.anm` | `0x18` |
| Large | no | picture bit 7 |
| Group attack | invokes power (chance tier 3) | `0x78` |
| Single attack | Halves all Stats | `0x77` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x33` |

</details>

<details><summary><strong>#234 Spaz Twit</strong> — HP 50, XP 120000, AC 200, dmg 40</summary>

![Spaz Twit](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **50** | `0x31` |
| XP | **120000** | `0xAB` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x56` |
| AC | **200** | `0x33` |
| Damage | **40** | `0xE3` |
| Speed (0x14) | low 4, high 6 | `0x53` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `28.anm` | `0x1C` |
| Large | no | picture bit 7 |
| Group attack | disintegrate (chance tier 4) | `0x94` |
| Single attack | nothing | `0x40` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#235 The Snowbeast</strong> — HP 60, XP 3000, AC 16, dmg 25</summary>

![The Snowbeast](images/gallery/monsters/53.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **60** | `0x3B` |
| XP | **3000** | `0x82` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **16 (flag bit7)** | `0x8F` |
| Damage | **25** | `0x18` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **21** | `0x54` |
| Sprite | `53.anm` | `0xB5` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x00` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#236 Bozorc the Orc</strong> — HP 200, XP 20000, AC 25, dmg 40</summary>

![Bozorc the Orc](images/gallery/monsters/11.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **200** | `0x53` |
| XP | **20000** | `0x93` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0xDF` |
| AC | **25 (flag bit6)** | `0x58` |
| Damage | **40** | `0x63` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **28** | `0x5B` |
| Sprite | `11.anm` | `0x0B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | loose gold | `0x41` |
| Adds friends | 1 (flee tier 2) | `0x40` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#237 Brutal Bruno</strong> — HP 300, XP 60000, AC 30, dmg 50</summary>

![Brutal Bruno](images/gallery/monsters/43.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **60000** | `0xA5` |
| Treasure | item drop 2, gems no, gold tier 2 | `0x72` |
| AC | **30 (flag bit6)** | `0x5D` |
| Damage | **50** | `0x24` |
| Speed (0x14) | low 6, high 16 | `0xF5` |
| Initiative (0x18) | **40** | `0x23` |
| Sprite | `43.anm` | `0x2B` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0x43` |

</details>

<details><summary><strong>#238 Death Spider</strong> — HP 90, XP 10000, AC 19, dmg 23</summary>

![Death Spider](images/gallery/monsters/01.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **90** | `0x48` |
| XP | **10000** | `0x89` |
| Treasure | item drop 2, gems no, gold tier 1 | `0x0A` |
| AC | **19 (flag bit6)** | `0x52` |
| Damage | **23** | `0x96` |
| Speed (0x14) | low 4, high 6 | `0x53` |
| Initiative (0x18) | **23** | `0x56` |
| Sprite | `01.anm` | `0x81` |
| Large | yes | picture bit 7 |
| Group attack | sprays poison (chance tier 3) | `0x60` |
| Single attack | Poison | `0x23` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#239 Dread Knight</strong> — HP 300, XP 80000, AC 28, dmg 70</summary>

![Dread Knight](images/gallery/monsters/44.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 3, gems no, gold tier 2 | `0x13` |
| AC | **28 (flag bit6, flag bit7)** | `0xDB` |
| Damage | **70** | `0xE6` |
| Speed (0x14) | low 4, high 16 | `0xF3` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `44.anm` | `0x2C` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#240 Baron Wilfrey</strong> — HP 300, XP 90000, AC 50, dmg 60</summary>

![Baron Wilfrey](images/gallery/monsters/31.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x5D` |
| XP | **90000** | `0xA8` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x17` |
| AC | **50** | `0x24` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 5, high 16 | `0xF4` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `31.anm` | `0x1F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | nothing | `0x40` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#241 Mist Warrior</strong> — HP 350, XP 160000, AC 30, dmg 60</summary>

![Mist Warrior](images/gallery/monsters/28.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **350** | `0x62` |
| XP | **160000** | `0xAF` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **30 (flag bit6, flag bit7)** | `0xDD` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 6, high 16 | `0xF5` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `28.anm` | `0x1C` |
| Large | no | picture bit 7 |
| Group attack | dancing sword (chance tier 4) | `0x96` |
| Single attack | nothing | `0x00` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#242 Queen Beetle</strong> — HP 350, XP 230000, AC 50, dmg 80</summary>

![Queen Beetle](images/gallery/monsters/02.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **350** | `0x62` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 3, gems yes, gold tier 0 | `0x07` |
| AC | **50 (flag bit6, flag bit7)** | `0xE4` |
| Damage | **80** | `0xE7` |
| Speed (0x14) | low 4, high 9 | `0x83` |
| Initiative (0x18) | **30** | `0x9D` |
| Sprite | `02.anm` | `0x02` |
| Large | no | picture bit 7 |
| Group attack | breathes gas (chance tier 3) | `0x67` |
| Single attack | Paralyse | `0x08` |
| Adds friends | 1 (flee tier 0) | `0x00` |
| Flags | — | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#243 Serpent King</strong> — HP 400, XP 240000, AC 60, dmg 200</summary>

![Serpent King](images/gallery/monsters/24.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **400** | `0x67` |
| XP | **240000** | `0xB7` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x17` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **200** | `0xF3` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **31** | `0x9E` |
| Sprite | `24.anm` | `0x98` |
| Large | yes | picture bit 7 |
| Group attack | breathes acid (chance tier 4) | `0x88` |
| Single attack | Poison | `0x03` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#244 Dragon Lord</strong> — HP 340, XP 260000, AC 40, dmg 50</summary>

![Dragon Lord](images/gallery/monsters/23.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **340** | `0x61` |
| XP | **260000** | `0xB9` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **40 (flag bit7)** | `0xA3` |
| Damage | **50** | `0xE4` |
| Speed (0x14) | low 6, high 8 | `0x75` |
| Initiative (0x18) | **25** | `0xD8` |
| Sprite | `23.anm` | `0x17` |
| Large | no | picture bit 7 |
| Group attack | breathes lightning (chance tier 4) | `0x84` |
| Single attack | Stones | `0x0B` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#245 Mandagual</strong> — HP 100, XP 10000, AC 20, dmg 25</summary>

![Mandagual](images/gallery/monsters/29.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **100** | `0x49` |
| XP | **10000** | `0x89` |
| Treasure | item drop 2, gems yes, gold tier 2 | `0x16` |
| AC | **20 (flag bit6)** | `0x53` |
| Damage | **25** | `0xD8` |
| Speed (0x14) | low 4, high 1 | `0x03` |
| Initiative (0x18) | **21** | `0xD4` |
| Sprite | `29.anm` | `0x1D` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Poison | `0x43` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0x03` |

</details>

<details><summary><strong>#246 Lucky Dog</strong> — HP 70, XP 5000, AC 20, dmg 32</summary>

![Lucky Dog](images/gallery/monsters/18.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **70** | `0x46` |
| XP | **5000** | `0x84` |
| Treasure | item drop 2, gems yes, gold tier 1 | `0x2E` |
| AC | **20 (flag bit7)** | `0x93` |
| Damage | **32** | `0xDF` |
| Speed (0x14) | low 2, high 8 | `0x71` |
| Initiative (0x18) | **22** | `0xD5` |
| Sprite | `18.anm` | `0x92` |
| Large | yes | picture bit 7 |
| Group attack | juggles party (chance tier 3) | `0x6E` |
| Single attack | Random Effect | `0x3F` |
| Adds friends | 7 (flee tier 2) | `0xC6` |
| Flags | multiplies, single+ | — |
| Magic resist | — | `0x63` |

</details>

<details><summary><strong>#247 The Horvath</strong> — HP 400, XP 230000, AC 50, dmg 90</summary>

![The Horvath](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **400** | `0x67` |
| XP | **230000** | `0xB6` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0xD7` |
| AC | **50 (flag bit6)** | `0x64` |
| Damage | **90** | `0xE8` |
| Speed (0x14) | low 4, high 6 | `0x53` |
| Initiative (0x18) | **28** | `0xDB` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | gazes (chance tier 3) | `0x6A` |
| Single attack | Stones | `0x2B` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x40` |

</details>

<details><summary><strong>#248 Orb Guardian</strong> — HP 300, XP 80000, AC 32, dmg 100</summary>

![Orb Guardian](images/gallery/monsters/15.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x82` |
| XP | **80000** | `0xA7` |
| Treasure | item drop 0, gems no, gold tier 0 | `0x00` |
| AC | **32 (flag bit6, flag bit7)** | `0xDF` |
| Damage | **100** | `0xE9` |
| Speed (0x14) | low 6, high 1 | `0x05` |
| Initiative (0x18) | **50** | `0xE4` |
| Sprite | `15.anm` | `0x0F` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Spell points loose all | `0x3D` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#249 Dawn</strong> — HP 300, XP 200000, AC 25, dmg 70</summary>

![Dawn](images/gallery/monsters/58.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **300** | `0x82` |
| XP | **200000** | `0xB3` |
| Treasure | item drop 3, gems yes, gold tier 2 | `0x17` |
| AC | **25** | `0x18` |
| Damage | **70** | `0xE6` |
| Speed (0x14) | low 4, high 5 | `0x43` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `58.anm` | `0x3A` |
| Large | no | picture bit 7 |
| Group attack | breathes gas (chance tier 3) | `0x67` |
| Single attack | Assassinates | `0x7E` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x40` |

</details>

<details><summary><strong>#250 Mega Dragon</strong> — HP 64000, XP 32000000, AC 250, dmg 250</summary>

![Mega Dragon](images/gallery/monsters/26.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **64000** | `0xFF` |
| XP | **32000000** | `0xFF` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **250 (flag bit6, flag bit7)** | `0xF8` |
| Damage | **250** | `0xF8` |
| Speed (0x14) | low 16, high 16 | `0xFF` |
| Initiative (0x18) | **250** | `0xF8` |
| Sprite | `26.anm` | `0x9A` |
| Large | yes | picture bit 7 |
| Group attack | breathes energy (chance tier 4) | `0x86` |
| Single attack | Eradicates | `0x4C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer | — |
| Magic resist | — | `0xFF` |

</details>

<details><summary><strong>#251 Shalwend</strong> — HP 1000, XP 5000000, AC 70, dmg 80</summary>

![Shalwend](images/gallery/monsters/52.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1000** | `0x89` |
| XP | **5000000** | `0xE4` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **70 (flag bit6, flag bit7)** | `0xE6` |
| Damage | **80** | `0xA7` |
| Speed (0x14) | low 16, high 8 | `0x7F` |
| Initiative (0x18) | **60** | `0xE5` |
| Sprite | `52.anm` | `0x34` |
| Large | no | picture bit 7 |
| Group attack | invokes power (chance tier 4) | `0x98` |
| Single attack | Eradicates | `0x0C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0xA3` |

</details>

<details><summary><strong>#252 Pyrannaste</strong> — HP 1500, XP 6000000, AC 60, dmg 80</summary>

![Pyrannaste](images/gallery/monsters/09.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1500** | `0x8E` |
| XP | **6000000** | `0xE5` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **60 (flag bit7)** | `0xA5` |
| Damage | **80** | `0xE7` |
| Speed (0x14) | low 16, high 16 | `0xFF` |
| Initiative (0x18) | **50** | `0xA4` |
| Sprite | `09.anm` | `0x09` |
| Large | no | picture bit 7 |
| Group attack | breathes fire (chance tier 4) | `0x83` |
| Single attack | Eradicates | `0x0C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#253 Acwalandar</strong> — HP 2000, XP 8000000, AC 80, dmg 100</summary>

![Acwalandar](images/gallery/monsters/14.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **2000** | `0x93` |
| XP | **8000000** | `0xE7` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **80 (flag bit6, flag bit7)** | `0xE7` |
| Damage | **100** | `0xE9` |
| Speed (0x14) | low 16, high 16 | `0xFF` |
| Initiative (0x18) | **70** | `0xE6` |
| Sprite | `14.anm` | `0x8E` |
| Large | yes | picture bit 7 |
| Group attack | breathes cold (chance tier 4) | `0x85` |
| Single attack | Eradicates | `0x0C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | — | — |
| Magic resist | — | `0xC3` |

</details>

<details><summary><strong>#254 Gralkor</strong> — HP 1700, XP 7000000, AC 70, dmg 80</summary>

![Gralkor](images/gallery/monsters/54.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **1700** | `0x90` |
| XP | **7000000** | `0xE6` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **70 (flag bit6, flag bit7)** | `0xE6` |
| Damage | **80** | `0xE7` |
| Speed (0x14) | low 10, high 10 | `0x99` |
| Initiative (0x18) | **60** | `0x25` |
| Sprite | `54.anm` | `0x36` |
| Large | no | picture bit 7 |
| Group attack | breathes acid (chance tier 4) | `0x88` |
| Single attack | Eradicates | `0x2C` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | single+ | — |
| Magic resist | — | `0x83` |

</details>

<details><summary><strong>#255 Sheltem</strong> — HP 500, XP 500000, AC 60, dmg 60</summary>

![Sheltem](images/gallery/monsters/10.gif?v=14) *(animation — [Monster-Sprites](Monster-Sprites))*

| Stat | Decoded | Raw |
|------|---------|-----|
| HP | **500** | `0x71` |
| XP | **500000** | `0xC4` |
| Treasure | item drop 3, gems yes, gold tier 3 | `0x1F` |
| AC | **60 (flag bit6, flag bit7)** | `0xE5` |
| Damage | **60** | `0xE5` |
| Speed (0x14) | low 8, high 1 | `0x07` |
| Initiative (0x18) | **40** | `0xE3` |
| Sprite | `10.anm` | `0x0A` |
| Large | no | picture bit 7 |
| Group attack | sprays poison (chance tier 0) | `0x00` |
| Single attack | Collapse | `0x69` |
| Adds friends | 1 (flee tier 3) | `0x60` |
| Flags | archer, single+ | — |
| Magic resist | — | `0x23` |

</details>
