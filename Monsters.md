# Monsters (`monsters.dat`)

All named combat monsters from **`monsters.dat`** (256 × 26 bytes). Sprite animations: [Monster-Sprites](Monster-Sprites). Record layout: [monsters.dat Format](monsters-dat-Format).

## Monster index

| # | Name | Sprite | Large | Group attack | Single effect | Friends | Flags |
|---|------|--------|-------|--------------|---------------|---------|-------|
| 0 | Creepy Crawler | `01.anm` | no | sprays poison | Poison | 6 | single+ |
| 1 | Giant Beetle | `02.anm` | no | sprays poison | nothing | 6 | — |
| 2 | Sewer Rat | `04.anm` | no | sprays poison | Disease | 8 | multiplies, single+ |
| 3 | Kobold | `05.anm` | no | sprays poison | nothing | 10 | multiplies |
| 4 | Old Miser | `07.anm` | no | casts a curse | nothing | 4 | — |
| 5 | Goblin | `08.anm` | no | sprays poison | nothing | 12 | multiplies |
| 6 | Cripple | `12.anm` | no | sprays poison | Disease | 10 | single+ |
| 7 | Hungry Plant | `27.anm` | yes | sprays poison | Poison | 6 | single+ |
| 8 | Merchant | `34.anm` | no | sprays poison | nothing | 4 | multiplies |
| 9 | Mugger | `39.anm` | no | sprays poison | loose gold | 8 | multiplies |
| 10 | Skeleton | `45.anm` | no | sprays poison | nothing | 12 | undead |
| 11 | Flesh Eater | `53.anm` | no | sprays poison | Disease | 8 | undead, single+ |
| 12 | Poltergeist | `51.anm` | no | sprays poison | nothing | 10 | undead |
| 13 | Fool | `60.anm` | no | sleep | nothing | 6 | — |
| 14 | Witch's Cat | `19.anm` | no | sprays poison | nothing | 6 | — |
| 15 | Mini Rex | `26.anm` | no | sprays poison | nothing | 4 | — |
| 16 | Greedy Snitch | `08.anm` | no | sprays poison | Steals food | 8 | — |
| 17 | Orc | `11.anm` | no | sprays poison | nothing | 8 | archer, multiplies |
| 18 | Beggar | `12.anm` | no | sprays poison | loose gems | 12 | — |
| 19 | Sludge Beast | `14.anm` | yes | sprays acid | Poison | 6 | single+ |
| 20 | Blood Sucker | `16.anm` | no | sprays poison | loose 1 level | 10 | single+ |
| 21 | Venomous Snake | `20.anm` | no | sprays poison | Poison | 4 | single+ |
| 22 | Screaming Pods | `27.anm` | no | sprays poison | Paralyse | 4 | single+ |
| 23 | Man-at-arms | `29.anm` | no | sprays poison | nothing | 5 | archer |
| 24 | Conjurer | `36.anm` | no | energy blast | nothing | 5 | — |
| 25 | Neophyte Thief | `38.anm` | no | sprays poison | loose gold | 6 | — |
| 26 | Zombie | `47.anm` | no | sprays poison | Disease | 8 | undead, single+ |
| 27 | Brain Eater | `54.anm` | no | sleep | Sleep | 4 | undead, single+ |
| 28 | Inept Wizard | `37.anm` | no | lightning bolts | nothing | 4 | — |
| 29 | Phantasm | `10.anm` | no | sprays poison | nothing | 6 | undead |
| 30 | Sprite | `57.anm` | no | casts a curse | nothing | 6 | — |
| 31 | Thug Trainee | `39.anm` | no | sprays poison | nothing | 8 | archer, multiplies |
| 32 | Hypnobeetle | `02.anm` | no | sleep | Poison | 6 | single+ |
| 33 | Rabid Rodent | `04.anm` | no | sprays poison | Disease | 6 | single+ |
| 34 | Gnome Elder | `07.anm` | no | pain | nothing | 3 | — |
| 35 | Winged Steed | `21.anm` | no | breathes fire | nothing | 8 | — |
| 36 | Giant Lizard | `26.anm` | no | sprays poison | nothing | 12 | — |
| 37 | Foot Soldier | `29.anm` | no | sprays poison | nothing | 10 | — |
| 38 | Ranger | `32.anm` | no | sprays poison | nothing | 8 | archer |
| 39 | Soldier | `33.anm` | no | sprays poison | nothing | 12 | archer |
| 40 | Friar | `34.anm` | no | energy blast | nothing | 6 | — |
| 41 | Burglar | `38.anm` | no | sprays poison | loose all Gold | 4 | — |
| 42 | Killer Cadaver | `50.anm` | no | explodes | Disease | 6 | undead, single+ |
| 43 | Ghoul | `53.anm` | yes | sprays poison | Paralyse | 12 | undead, single+ |
| 44 | Juggler | `60.anm` | no | juggles party | nothing | 6 | archer |
| 45 | Carnage Spirit | `52.anm` | no | sprays poison | loose 1 level | 5 | undead, single+ |
| 46 | Kobold Captain | `05.anm` | no | sprays poison | nothing | 6 | archer, multiplies |
| 47 | Brainless One | `48.anm` | no | sprays poison | nothing | 8 | — |
| 48 | Arachnoid | `01.anm` | no | sprays poison | Poison | 6 | single+ |
| 49 | Insect Plague | `03.anm` | no | swarms | nothing | 4 | — |
| 50 | Crazed Dwarf | `06.anm` | no | frenzies | nothing | 8 | — |
| 51 | Hermit | `07.anm` | no | sprays poison | Steals an Item | 3 | single+ |
| 52 | Mutant Swine | `11.anm` | no | sprays poison | nothing | 10 | — |
| 53 | Swamp Dog | `18.anm` | no | sprays poison | Disease | 10 | single+ |
| 54 | Deadly Rattler | `20.anm` | no | sprays poison | Poison | 4 | single+ |
| 55 | Woodsman | `32.anm` | no | sprays poison | nothing | 20 | archer, multiplies |
| 56 | Ninja | `40.anm` | no | sprays poison | Assassinates | 4 | archer, single+ |
| 57 | Squire | `44.anm` | no | sprays poison | nothing | 4 | — |
| 58 | Dancing Bones | `45.anm` | no | sprays poison | nothing | 10 | undead |
| 59 | Dancing Dead | `49.anm` | yes | sprays poison | Disease | 6 | undead, single+ |
| 60 | Cursed Corpse | `50.anm` | no | sprays poison | Curse | 8 | undead, single+ |
| 61 | Nasty Witch | `58.anm` | no | pain | nothing | 2 | — |
| 62 | Super Sprite | `57.anm` | no | casts a curse | Curse | 6 | multiplies, single+ |
| 63 | Cat Corpse | `19.anm` | no | sprays poison | nothing | 6 | undead |
| 64 | Giant Scorpion | `02.anm` | no | sprays poison | Poison | 10 | single+ |
| 65 | Killer Bees | `03.anm` | no | swarms | Poison | 4 | single+ |
| 66 | Minor Demon | `09.anm` | no | energy blast | nothing | 8 | multiplies |
| 67 | Hunchback | `12.anm` | no | sprays poison | nothing | 20 | — |
| 68 | Giant Ogre | `15.anm` | no | sprays poison | nothing | 6 | — |
| 69 | Werebat | `16.anm` | yes | sprays poison | Disease | 15 | single+ |
| 70 | Wind Mare | `21.anm` | no | sprays poison | Sleep | 4 | — |
| 71 | Werebull | `22.anm` | yes | sprays poison | Disease | 4 | single+ |
| 72 | Snapping Spore | `27.anm` | no | explodes | nothing | 4 | — |
| 73 | Cavalier | `31.anm` | no | sprays poison | nothing | 3 | archer |
| 74 | Druid | `36.anm` | no | silence | nothing | 4 | — |
| 75 | Crazed Native | `42.anm` | no | frenzies | nothing | 30 | — |
| 76 | Coffin Creep | `49.anm` | no | drains magic | nothing | 10 | undead |
| 77 | Gargoyle | `53.anm` | no | sprays poison | Paralyse | 12 | single+ |
| 78 | Vampiric Rat | `04.anm` | no | sprays poison | nothing | 10 | multiplies |
| 79 | Cursed Slayer | `22.anm` | no | sprays poison | Curse | 6 | archer, single+ |
| 80 | Viking | `06.anm` | no | sprays poison | nothing | 6 | — |
| 81 | Gnome | `07.anm` | no | sprays poison | loose gold | 20 | multiplies |
| 82 | Minor Devil | `10.anm` | no | fireballs | nothing | 8 | — |
| 83 | Warrior Boar | `11.anm` | no | sprays poison | nothing | 6 | — |
| 84 | Cockatrice | `17.anm` | no | sprays poison | Stones | 4 | single+ |
| 85 | Killer Canine | `18.anm` | no | sprays poison | nothing | 10 | — |
| 86 | Killer Cobra | `20.anm` | no | sprays poison | Poison | 3 | single+ |
| 87 | Champion | `28.anm` | no | sprays poison | nothing | 4 | archer |
| 88 | Gate Keeper | `29.anm` | yes | sprays poison | nothing | 4 | — |
| 89 | Shaman | `34.anm` | no | paralyze | nothing | 4 | — |
| 90 | Illusionist | `37.anm` | no | drains spell level | loose gems | 8 | — |
| 91 | Mounted Patrol | `44.anm` | no | sprays poison | nothing | 12 | archer, multiplies |
| 92 | Night Stalker | `46.anm` | no | sprays poison | loose 1 level | 6 | undead, single+ |
| 93 | Wraith | `51.anm` | no | sprays poison | gives you Personality | 10 | undead, single+ |
| 94 | Mad Peasant | `12.anm` | no | frenzies | nothing | 12 | multiplies |
| 95 | Canine Creep | `05.anm` | no | sprays poison | nothing | 6 | multiplies |
| 96 | Dinobug | `02.anm` | no | sprays poison | nothing | 2 | — |
| 97 | Swarming Wasps | `03.anm` | no | swarms | Poison | 5 | single+ |
| 98 | Leprechaun | `08.anm` | no | vaporizes valuables | loose all Gold | 2 | — |
| 99 | Flaming Fear | `09.anm` | yes | breathes fire | nothing | 8 | — |
| 100 | Leper | `12.anm` | no | sprays poison | Disease | 100 | multiplies, single+ |
| 101 | Troll | `13.anm` | yes | sprays poison | nothing | 10 | — |
| 102 | Acidic Blob | `14.anm` | yes | sprays acid | nothing | 6 | — |
| 103 | Werewolf | `18.anm` | yes | sprays poison | Disease | 4 | single+ |
| 104 | Pyro Hydra | `25.anm` | no | breathes fire | nothing | 2 | — |
| 105 | Castle Guard | `33.anm` | no | sprays poison | nothing | 15 | archer, multiplies |
| 106 | Thief | `39.anm` | no | sprays poison | Loose all Gems | 6 | archer, multiplies, single+ |
| 107 | Warrior Maiden | `42.anm` | no | sprays poison | nothing | 15 | — |
| 108 | Swamp Thing | `50.anm` | yes | sprays poison | Disease | 4 | single+ |
| 109 | Iron Wizard | `59.anm` | no | fireballs | nothing | 3 | — |
| 110 | Mutant | `47.anm` | yes | energy blast | nothing | 8 | — |
| 111 | Strangler | `48.anm` | no | paralyze | Collapse | 4 | single+ |
| 112 | Dwarven Knight | `06.anm` | no | sprays poison | nothing | 4 | archer |
| 113 | Horned Fiend | `10.anm` | no | gazes | Halves all Stats | 8 | single+ |
| 114 | Swamp Beast | `13.anm` | yes | sprays acid | nothing | 4 | — |
| 115 | Hill Giant | `15.anm` | no | sprays poison | nothing | 6 | archer |
| 116 | Wyvern | `23.anm` | no | sprays poison | Poison | 12 | single+ |
| 117 | Earth Wyrm | `24.anm` | no | breathes fire | nothing | 4 | — |
| 118 | White Knight | `31.anm` | no | sprays poison | nothing | 3 | archer |
| 119 | Necromancer | `36.anm` | no | fingers of death | nothing | 3 | — |
| 120 | Mountain Man | `43.anm` | no | sprays poison | nothing | 20 | archer |
| 121 | Gravewalker | `50.anm` | no | sprays poison | loose experience levels | 6 | undead, single+ |
| 122 | Phantom | `51.anm` | no | drains magic | Spell points loose all | 4 | undead, single+ |
| 123 | Lost Soul | `52.anm` | no | drains spell level | Ages (non perm) | 2 | undead, single+ |
| 124 | Slasher | `53.anm` | yes | sprays poison | Assassinates | 8 | undead |
| 125 | Guardian | `54.anm` | no | breathes gas | nothing | 4 | — |
| 126 | Seductress | `58.anm` | no | paralyze | Paralyse | 2 | single+ |
| 127 | Pixie | `57.anm` | no | casts a curse | Loose all Gems | 6 | single+ |
| 128 | Lightning Bugs | `03.anm` | no | breathes lightning | nothing | 4 | — |
| 129 | Trickster | `08.anm` | no | sprays poison | Loose all Gems | 3 | — |
| 130 | Griffin | `17.anm` | no | sprays poison | Stones | 4 | single+ |
| 131 | Pegasus | `21.anm` | no | sprays poison | nothing | 8 | — |
| 132 | Gorgon | `22.anm` | no | gazes | nothing | 10 | — |
| 133 | Cloud Dragon | `23.anm` | no | breathes cold | nothing | 3 | — |
| 134 | Troubadour | `28.anm` | no | sprays poison | nothing | 3 | — |
| 135 | Paladin | `30.anm` | no | sprays poison | nothing | 4 | — |
| 136 | Elf Warrior | `32.anm` | no | sprays poison | nothing | 12 | archer |
| 137 | Priest | `34.anm` | no | paralyze | nothing | 4 | — |
| 138 | Assassin | `40.anm` | no | sprays poison | Assassinates | 3 | single+ |
| 139 | Amazon | `42.anm` | no | sprays poison | nothing | 10 | archer |
| 140 | Grim Reaper | `46.anm` | no | fingers of death | Kills | 4 | undead, single+ |
| 141 | Mummy | `49.anm` | no | sprays poison | Disease | 6 | undead, single+ |
| 142 | Bonehead | `45.anm` | yes | explodes | Curse | 6 | undead, single+ |
| 143 | Melting Man | `47.anm` | no | sprays poison | Paralyse | 6 | single+ |
| 144 | Demon Soldier | `05.anm` | no | sprays poison | nothing | 30 | archer |
| 145 | Fire Devil | `09.anm` | no | fireballs | nothing | 6 | archer |
| 146 | Apparition | `10.anm` | no | sprays poison | Ages (non perm) | 4 | undead, single+ |
| 147 | Vampire | `16.anm` | yes | lightning bolts | gives you Personality | 6 | undead, single+ |
| 148 | Frost Dragon | `23.anm` | no | breathes cold | nothing | 3 | — |
| 149 | Dinosaur | `26.anm` | no | sprays poison | nothing | 6 | — |
| 150 | Avenger | `31.anm` | no | sprays poison | nothing | 2 | archer |
| 151 | Court Bowman | `33.anm` | no | sprays poison | nothing | 12 | archer, multiplies |
| 152 | Holy Man | `35.anm` | no | invokes power | nothing | 2 | — |
| 153 | Court Mage | `37.anm` | no | super shock | nothing | 4 | — |
| 154 | Warlock | `37.anm` | no | disintegrate | nothing | 6 | — |
| 155 | Barbarian | `42.anm` | no | sprays poison | nothing | 30 | archer |
| 156 | Royal Horseman | `44.anm` | no | sprays poison | nothing | 6 | — |
| 157 | Court Jester | `60.anm` | no | juggles party | Items Scrambled | 2 | archer, multiplies, single+ |
| 158 | Fire Faery | `57.anm` | no | breathes fire | Loose all Gems | 6 | multiplies, single+ |
| 159 | Thug Leader | `39.anm` | no | sprays poison | Collapse | 8 | archer, multiplies, single+ |
| 160 | Dino Spider | `01.anm` | no | sprays poison | Poison | 4 | single+ |
| 161 | Plant Golem | `13.anm` | no | sprays poison | nothing | 4 | — |
| 162 | Stone Golem | `15.anm` | no | sprays poison | nothing | 2 | — |
| 163 | War Eagle | `17.anm` | no | sprays poison | nothing | 3 | — |
| 164 | Guardian Hound | `18.anm` | no | breathes acid | nothing | 6 | multiplies |
| 165 | Minotaur | `22.anm` | yes | fireballs | Halves all Stats | 2 | — |
| 166 | Fire Dragon | `24.anm` | no | breathes fire | nothing | 3 | — |
| 167 | Shadow Rogue | `38.anm` | no | sprays poison | loose all Gold | 4 | archer, single+ |
| 168 | Crusader | `30.anm` | no | sprays poison | nothing | 5 | — |
| 169 | Chancellor | `35.anm` | no | super shock | nothing | 2 | — |
| 170 | Ghost | `51.anm` | no | sprays poison | Ages (PERM) | 4 | undead, single+ |
| 171 | Dead Head | `54.anm` | no | sprays poison | loose Experience | 4 | — |
| 172 | Enchantress | `58.anm` | no | dancing sword | Spell points loose all | 2 | — |
| 173 | Warbot | `59.anm` | no | disintegrate | nothing | 8 | — |
| 174 | Stalker | `19.anm` | no | sprays poison | nothing | 8 | multiplies |
| 175 | Hatchet Man | `43.anm` | no | sprays poison | Assassinates | 4 | archer |
| 176 | Dwarven Elder | `06.anm` | no | sprays poison | nothing | 2 | — |
| 177 | Ooze Warrior | `14.anm` | yes | sprays acid | gives you Personality | 6 | single+ |
| 178 | Roc | `17.anm` | no | sprays poison | nothing | 2 | — |
| 179 | Dagger Jaw | `20.anm` | no | sprays poison | Poison | 2 | — |
| 180 | Armored Dragon | `23.anm` | no | breathes gas | nothing | 2 | — |
| 181 | Tyrannosaurus | `26.anm` | no | sprays poison | nothing | 4 | — |
| 182 | Valiant Knight | `28.anm` | no | sprays poison | nothing | 4 | archer |
| 183 | Endless Knight | `29.anm` | no | sprays poison | nothing | 10 | — |
| 184 | Archer | `33.anm` | no | lightning bolts | nothing | 6 | archer |
| 185 | Wizard | `37.anm` | no | incinerate | nothing | 3 | — |
| 186 | Crypt Fiend | `49.anm` | no | fingers of death | loose 1 level | 12 | undead |
| 187 | Phase Spirit | `52.anm` | no | drains magic | Spell points loose all | 20 | undead |
| 188 | Sorceress | `58.anm` | no | incinerate | nothing | 3 | — |
| 189 | Mystic Clown | `60.anm` | no | juggles party | Random Effect | 4 | multiplies, single+ |
| 190 | Spido Bug | `01.anm` | yes | sprays poison | Poison | 6 | single+ |
| 191 | Living Dead | `47.anm` | yes | fingers of death | Kills | 8 | undead, single+ |
| 192 | Devil's Mouse | `04.anm` | yes | sprays poison | Collapse | 1 | single+ |
| 193 | Fire Elemental | `09.anm` | no | breathes fire | nothing | 2 | — |
| 194 | Air Elemental | `52.anm` | no | breathes cold | nothing | 2 | — |
| 195 | Mist Rider | `21.anm` | no | breathes cold | nothing | 4 | — |
| 196 | Magic Serpent | `24.anm` | no | breathes gas | nothing | 2 | — |
| 197 | Cron Man Trap | `27.anm` | no | explodes | nothing | 4 | — |
| 198 | Dark Knight | `28.anm` | yes | sprays poison | halves experience level | 6 | archer, single+ |
| 199 | Sorcerer | `36.anm` | no | inferno | nothing | 4 | — |
| 200 | Kensai | `40.anm` | no | sprays poison | nothing | 6 | archer |
| 201 | Jouster | `44.anm` | no | sprays poison | nothing | 2 | — |
| 202 | Devil's Envoy | `46.anm` | yes | fireballs | loose 1 level | 4 | — |
| 203 | Ethereal Being | `52.anm` | no | sprays poison | halves experience level | 3 | single+ |
| 204 | Death's Agent | `54.anm` | yes | lightning bolts | Ages (non perm) | 4 | — |
| 205 | Alien Probe | `59.anm` | no | incinerate | nothing | 4 | — |
| 206 | Element Hydra | `25.anm` | no | breathes energy | nothing | 4 | — |
| 207 | Monster Masher | `48.anm` | no | disintegrate | Kills | 4 | single+ |
| 208 | Devil King | `10.anm` | yes | implosion | Eradicates | 1 | single+ |
| 209 | Titan | `15.anm` | yes | dancing sword | Collapse | 1 | single+ |
| 210 | Ancient Dragon | `24.anm` | yes | breathes energy | nothing | 1 | — |
| 211 | Reptoid | `26.anm` | no | sprays poison | nothing | 3 | — |
| 212 | Cuisinart | `28.anm` | yes | frenzies | nothing | 4 | — |
| 213 | Holy Warrior | `30.anm` | no | sprays poison | nothing | 2 | — |
| 214 | Elven Archer | `32.anm` | no | sprays poison | nothing | 3 | archer |
| 215 | High Priest | `35.anm` | no | invokes power | nothing | 2 | — |
| 216 | Master Robber | `38.anm` | no | vaporizes valuables | Loose all Valuables | 4 | archer |
| 217 | Master Ninja | `40.anm` | no | sprays poison | Assassinates | 3 | archer, single+ |
| 218 | Lich Lord | `46.anm` | yes | implosion | Eradicates | 1 | undead, single+ |
| 219 | Time Lord | `52.anm` | yes | invokes power | Random Effect | 2 | — |
| 220 | Orc God | `11.anm` | yes | sprays poison | nothing | 1 | — |
| 221 | Death in a Box | `59.anm` | no | disintegrate | Eradicates | 1 | single+ |
| 222 | Mega Troll | `13.anm` | yes | sprays poison | nothing | 2 | — |
| 223 | Cat from Hell | `19.anm` | no | invokes power | loose Experience | 3 | single+ |
| 224 | Earth Elementl | `54.anm` | no | breathes acid | nothing | 2 | — |
| 225 | Water Elementl | `14.anm` | no | breathes cold | nothing | 2 | — |
| 226 | Gnasher | `55.anm` | no | sprays poison | nothing | 12 | multiplies |
| 227 | Chomper | `55.anm` | no | frenzies | nothing | 12 | multiplies |
| 228 | Mutant Fish | `55.anm` | no | sprays poison | Poison | 14 | multiplies, single+ |
| 229 | Sea Monster | `55.anm` | yes | gazes | nothing | 3 | — |
| 230 | Aquasaurus | `55.anm` | no | sprays poison | nothing | 40 | — |
| 231 | Cosmic Sludge | `14.anm` | no | sprays poison | Disease | 6 | single+ |
| 232 | Sarakin | `51.anm` | no | gazes | Ages (PERM) | 1 | single+ |
| 233 | The Long One | `24.anm` | no | invokes power | Halves all Stats | 1 | archer, single+ |
| 234 | Spaz Twit | `28.anm` | no | disintegrate | nothing | 1 | archer |
| 235 | The Snowbeast | `53.anm` | yes | sprays poison | nothing | 1 | — |
| 236 | Bozorc the Orc | `11.anm` | no | sprays poison | loose gold | 1 | archer |
| 237 | Brutal Bruno | `43.anm` | no | sprays poison | nothing | 1 | archer |
| 238 | Death Spider | `01.anm` | yes | sprays poison | Poison | 1 | single+ |
| 239 | Dread Knight | `44.anm` | no | sprays poison | nothing | 1 | archer |
| 240 | Baron Wilfrey | `31.anm` | no | sprays poison | nothing | 1 | archer |
| 241 | Mist Warrior | `28.anm` | no | dancing sword | nothing | 1 | — |
| 242 | Queen Beetle | `02.anm` | no | breathes gas | Paralyse | 1 | — |
| 243 | Serpent King | `24.anm` | yes | breathes acid | Poison | 1 | — |
| 244 | Dragon Lord | `23.anm` | no | breathes lightning | Stones | 1 | — |
| 245 | Mandagual | `29.anm` | no | sprays poison | Poison | 1 | archer |
| 246 | Lucky Dog | `18.anm` | yes | juggles party | Random Effect | 7 | multiplies, single+ |
| 247 | The Horvath | `10.anm` | no | gazes | Stones | 1 | single+ |
| 248 | Orb Guardian | `15.anm` | no | sprays poison | Spell points loose all | 1 | single+ |
| 249 | Dawn | `58.anm` | no | breathes gas | Assassinates | 1 | archer, single+ |
| 250 | Mega Dragon | `26.anm` | yes | breathes energy | Eradicates | 1 | archer |
| 251 | Shalwend | `52.anm` | no | invokes power | Eradicates | 1 | — |
| 252 | Pyrannaste | `09.anm` | no | breathes fire | Eradicates | 1 | — |
| 253 | Acwalandar | `14.anm` | yes | breathes cold | Eradicates | 1 | — |
| 254 | Gralkor | `54.anm` | no | breathes acid | Eradicates | 1 | single+ |
| 255 | Sheltem | `10.anm` | no | sprays poison | Collapse | 1 | archer, single+ |

Raw HP/AC/damage fields are encoded bytes — see the format doc for decode formulas. **Large** = picture bit 7 (combat placement/size).

## Per-monster detail

<details><summary><strong>#0 Creepy Crawler</strong> — `01.anm` · sprays poison</summary>

![Creepy Crawler](images/gallery/monsters/01.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x04` |
| XP code | `0x2E` |
| Treasure | `0x00` |
| AC code | `0x03` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x01` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#1 Giant Beetle</strong> — `02.anm` · sprays poison</summary>

![Giant Beetle](images/gallery/monsters/02.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x33` |
| Treasure | `0x00` |
| AC code | `0x06` |
| Damage code | `0x09` |
| Speed | `0x00` / `0xCE` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x02` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#2 Sewer Rat</strong> — `04.anm` · sprays poison</summary>

![Sewer Rat](images/gallery/monsters/04.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x07` |
| XP code | `0x2E` |
| Treasure | `0x20` |
| AC code | `0x01` |
| Damage code | `0x0B` |
| Speed | `0x00` / `0x0B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 8 (flee tier 0) |
| Picture | `0x04` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#3 Kobold</strong> — `05.anm` · sprays poison</summary>

![Kobold](images/gallery/monsters/05.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x07` |
| XP code | `0x33` |
| Treasure | `0x49` |
| AC code | `0x45` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 0) |
| Picture | `0x05` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#4 Old Miser</strong> — `07.anm` · casts a curse</summary>

![Old Miser](images/gallery/monsters/07.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x00` |
| XP code | `0x25` |
| Treasure | `0x4C` |
| AC code | `0x03` |
| Damage code | `0x03` |
| Speed | `0x00` / `0x0B` |
| Group attack | casts a curse (chance tier 6) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 0) |
| Picture | `0x07` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#5 Goblin</strong> — `08.anm` · sprays poison</summary>

![Goblin](images/gallery/monsters/08.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x33` |
| Treasure | `0x49` |
| AC code | `0x05` |
| Damage code | `0x0B` |
| Speed | `0x00` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 1) |
| Picture | `0x08` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#6 Cripple</strong> — `12.anm` · sprays poison</summary>

![Cripple](images/gallery/monsters/12.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x00` |
| XP code | `0x25` |
| Treasure | `0xE0` |
| AC code | `0x00` |
| Damage code | `0x03` |
| Speed | `0x01` / `0x04` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 10 (flee tier 0) |
| Picture | `0x0C` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#7 Hungry Plant</strong> — `27.anm` · sprays poison</summary>

![Hungry Plant](images/gallery/monsters/27.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x3D` |
| Treasure | `0x20` |
| AC code | `0x03` |
| Damage code | `0x0E` |
| Speed | `0x00` / `0x0B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x9B` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#8 Merchant</strong> — `34.anm` · sprays poison</summary>

![Merchant](images/gallery/monsters/34.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x2B` |
| Treasure | `0xE9` |
| AC code | `0x04` |
| Damage code | `0x07` |
| Speed | `0x00` / `0x0C` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 0) |
| Picture | `0x22` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#9 Mugger</strong> — `39.anm` · sprays poison</summary>

![Mugger](images/gallery/monsters/39.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x3D` |
| Treasure | `0x4D` |
| AC code | `0x05` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose gold |
| Adds friends | 8 (flee tier 0) |
| Picture | `0x27` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#10 Skeleton</strong> — `45.anm` · sprays poison</summary>

![Skeleton](images/gallery/monsters/45.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x33` |
| Treasure | `0x08` |
| AC code | `0x44` |
| Damage code | `0xC7` |
| Speed | `0x00` / `0x4D` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 3) |
| Picture | `0x2D` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#11 Flesh Eater</strong> — `53.anm` · sprays poison</summary>

![Flesh Eater](images/gallery/monsters/53.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x33` |
| Treasure | `0x20` |
| AC code | `0x43` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x35` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#12 Poltergeist</strong> — `51.anm` · sprays poison</summary>

![Poltergeist](images/gallery/monsters/51.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x07` |
| XP code | `0x38` |
| Treasure | `0x00` |
| AC code | `0x45` |
| Damage code | `0x43` |
| Speed | `0x02` / `0xD8` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x33` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#13 Fool</strong> — `60.anm` · sleep</summary>

![Fool](images/gallery/monsters/60.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x2E` |
| Treasure | `0xE9` |
| AC code | `0x03` |
| Damage code | `0x05` |
| Speed | `0x00` / `0x0F` |
| Group attack | sleep (chance tier 4) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x3C` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#14 Witch's Cat</strong> — `19.anm` · sprays poison</summary>

![Witch's Cat](images/gallery/monsters/19.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x03` |
| XP code | `0x2E` |
| Treasure | `0x20` |
| AC code | `0x42` |
| Damage code | `0x05` |
| Speed | `0x00` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x13` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#15 Mini Rex</strong> — `26.anm` · sprays poison</summary>

![Mini Rex](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x38` |
| Treasure | `0x20` |
| AC code | `0x45` |
| Damage code | `0x0B` |
| Speed | `0x00` / `0x0B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x1A` |
| Magic resist | `0x01` |

</details>

<details><summary><strong>#16 Greedy Snitch</strong> — `08.anm` · sprays poison</summary>

![Greedy Snitch](images/gallery/monsters/08.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0B` |
| XP code | `0x2E` |
| Treasure | `0x4D` |
| AC code | `0x03` |
| Damage code | `0x07` |
| Speed | `0x00` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Steals food |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x08` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#17 Orc</strong> — `11.anm` · sprays poison</summary>

![Orc](images/gallery/monsters/11.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x38` |
| Treasure | `0xE9` |
| AC code | `0x05` |
| Damage code | `0x0E` |
| Speed | `0x00` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x0B` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#18 Beggar</strong> — `12.anm` · sprays poison</summary>

![Beggar](images/gallery/monsters/12.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x38` |
| Treasure | `0xE8` |
| AC code | `0x03` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x09` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose gems |
| Adds friends | 12 (flee tier 0) |
| Picture | `0x0C` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#19 Sludge Beast</strong> — `14.anm` · sprays acid</summary>

![Sludge Beast](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x43` |
| Treasure | `0x00` |
| AC code | `0x03` |
| Damage code | `0x05` |
| Speed | `0x31` / `0x51` |
| Group attack | sprays acid (chance tier 3) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x8E` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#20 Blood Sucker</strong> — `16.anm` · sprays poison</summary>

![Blood Sucker](images/gallery/monsters/16.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x00` |
| XP code | `0x3D` |
| Treasure | `0x20` |
| AC code | `0x09` |
| Damage code | `0x03` |
| Speed | `0x00` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose 1 level |
| Adds friends | 10 (flee tier 0) |
| Picture | `0x10` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#21 Venomous Snake</strong> — `20.anm` · sprays poison</summary>

![Venomous Snake](images/gallery/monsters/20.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0B` |
| XP code | `0x3D` |
| Treasure | `0x20` |
| AC code | `0x02` |
| Damage code | `0x09` |
| Speed | `0x00` / `0x12` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x14` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#22 Screaming Pods</strong> — `27.anm` · sprays poison</summary>

![Screaming Pods](images/gallery/monsters/27.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0E` |
| XP code | `0x43` |
| Treasure | `0x20` |
| AC code | `0x03` |
| Damage code | `0x07` |
| Speed | `0x01` / `0x0B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Paralyse |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x1B` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#23 Man-at-arms</strong> — `29.anm` · sprays poison</summary>

![Man-at-arms](images/gallery/monsters/29.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x43` |
| Treasure | `0x49` |
| AC code | `0x08` |
| Damage code | `0x0F` |
| Speed | `0x00` / `0x0D` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 5 (flee tier 1) |
| Picture | `0x1D` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#24 Conjurer</strong> — `36.anm` · energy blast</summary>

![Conjurer](images/gallery/monsters/36.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0B` |
| XP code | `0x38` |
| Treasure | `0x8C` |
| AC code | `0x02` |
| Damage code | `0x04` |
| Speed | `0x50` / `0x0F` |
| Group attack | energy blast (chance tier 6) |
| Single attack | nothing |
| Adds friends | 5 (flee tier 0) |
| Picture | `0x24` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#25 Neophyte Thief</strong> — `38.anm` · sprays poison</summary>

![Neophyte Thief](images/gallery/monsters/38.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0D` |
| XP code | `0x38` |
| Treasure | `0x4C` |
| AC code | `0x05` |
| Damage code | `0x05` |
| Speed | `0x00` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose gold |
| Adds friends | 6 (flee tier 0) |
| Picture | `0x26` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#26 Zombie</strong> — `47.anm` · sprays poison</summary>

![Zombie](images/gallery/monsters/47.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x43` |
| Treasure | `0x00` |
| AC code | `0x06` |
| Damage code | `0x07` |
| Speed | `0x01` / `0x01` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 8 (flee tier 3) |
| Picture | `0x2F` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#27 Brain Eater</strong> — `54.anm` · sleep</summary>

![Brain Eater](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x09` |
| XP code | `0x3D` |
| Treasure | `0x04` |
| AC code | `0x04` |
| Damage code | `0x09` |
| Speed | `0x00` / `0x11` |
| Group attack | sleep (chance tier 6) |
| Single attack | Sleep |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x36` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#28 Inept Wizard</strong> — `37.anm` · lightning bolts</summary>

![Inept Wizard](images/gallery/monsters/37.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x01` |
| XP code | `0x33` |
| Treasure | `0x88` |
| AC code | `0x01` |
| Damage code | `0x05` |
| Speed | `0x30` / `0x09` |
| Group attack | lightning bolts (chance tier 2) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 0) |
| Picture | `0x25` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#29 Phantasm</strong> — `10.anm` · sprays poison</summary>

![Phantasm](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0B` |
| XP code | `0x43` |
| Treasure | `0x00` |
| AC code | `0x06` |
| Damage code | `0x13` |
| Speed | `0x00` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x0A` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#30 Sprite</strong> — `57.anm` · casts a curse</summary>

![Sprite](images/gallery/monsters/57.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x0B` |
| XP code | `0x3D` |
| Treasure | `0x85` |
| AC code | `0x07` |
| Damage code | `0x05` |
| Speed | `0x30` / `0x12` |
| Group attack | casts a curse (chance tier 4) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x39` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#31 Thug Trainee</strong> — `39.anm` · sprays poison</summary>

![Thug Trainee](images/gallery/monsters/39.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x11` |
| XP code | `0x3D` |
| Treasure | `0xCD` |
| AC code | `0x46` |
| Damage code | `0x08` |
| Speed | `0x01` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x27` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#32 Hypnobeetle</strong> — `02.anm` · sleep</summary>

![Hypnobeetle](images/gallery/monsters/02.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x45` |
| Treasure | `0x20` |
| AC code | `0x07` |
| Damage code | `0x09` |
| Speed | `0x11` / `0x14` |
| Group attack | sleep (chance tier 3) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x02` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#33 Rabid Rodent</strong> — `04.anm` · sprays poison</summary>

![Rabid Rodent](images/gallery/monsters/04.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x43` |
| Treasure | `0x20` |
| AC code | `0x02` |
| Damage code | `0x09` |
| Speed | `0x01` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x04` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#34 Gnome Elder</strong> — `07.anm` · pain</summary>

![Gnome Elder](images/gallery/monsters/07.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x46` |
| Treasure | `0x95` |
| AC code | `0x03` |
| Damage code | `0x07` |
| Speed | `0x50` / `0x12` |
| Group attack | pain (chance tier 6) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 1) |
| Picture | `0x07` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#35 Winged Steed</strong> — `21.anm` · breathes fire</summary>

![Winged Steed](images/gallery/monsters/21.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1D` |
| XP code | `0x47` |
| Treasure | `0x4C` |
| AC code | `0x05` |
| Damage code | `0x47` |
| Speed | `0x12` / `0x11` |
| Group attack | breathes fire (chance tier 4) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x15` |
| Magic resist | `0x62` |

</details>

<details><summary><strong>#36 Giant Lizard</strong> — `26.anm` · sprays poison</summary>

![Giant Lizard](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x47` |
| Treasure | `0x20` |
| AC code | `0x07` |
| Damage code | `0x18` |
| Speed | `0x00` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x1A` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#37 Foot Soldier</strong> — `29.anm` · sprays poison</summary>

![Foot Soldier](images/gallery/monsters/29.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x44` |
| Treasure | `0x49` |
| AC code | `0x09` |
| Damage code | `0x0B` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x1D` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#38 Ranger</strong> — `32.anm` · sprays poison</summary>

![Ranger](images/gallery/monsters/32.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1B` |
| XP code | `0x45` |
| Treasure | `0x4A` |
| AC code | `0x06` |
| Damage code | `0x05` |
| Speed | `0x03` / `0x10` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x20` |
| Magic resist | `0x22` |

</details>

<details><summary><strong>#39 Soldier</strong> — `33.anm` · sprays poison</summary>

![Soldier](images/gallery/monsters/33.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x18` |
| XP code | `0x43` |
| Treasure | `0x4A` |
| AC code | `0x07` |
| Damage code | `0x09` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 1) |
| Picture | `0x21` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#40 Friar</strong> — `34.anm` · energy blast</summary>

![Friar](images/gallery/monsters/34.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x43` |
| Treasure | `0x20` |
| AC code | `0x02` |
| Damage code | `0x07` |
| Speed | `0x71` / `0x0C` |
| Group attack | energy blast (chance tier 4) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x22` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#41 Burglar</strong> — `38.anm` · sprays poison</summary>

![Burglar](images/gallery/monsters/38.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x15` |
| XP code | `0x45` |
| Treasure | `0xD5` |
| AC code | `0x04` |
| Damage code | `0x06` |
| Speed | `0x01` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose all Gold |
| Adds friends | 4 (flee tier 0) |
| Picture | `0x26` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#42 Killer Cadaver</strong> — `50.anm` · explodes</summary>

![Killer Cadaver](images/gallery/monsters/50.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1D` |
| XP code | `0x46` |
| Treasure | `0x04` |
| AC code | `0x45` |
| Damage code | `0x05` |
| Speed | `0x01` / `0x0C` |
| Group attack | explodes (chance tier 2) |
| Single attack | Disease |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x32` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#43 Ghoul</strong> — `53.anm` · sprays poison</summary>

![Ghoul](images/gallery/monsters/53.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x18` |
| XP code | `0x46` |
| Treasure | `0x00` |
| AC code | `0x46` |
| Damage code | `0x07` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Paralyse |
| Adds friends | 12 (flee tier 1) |
| Picture | `0xB5` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#44 Juggler</strong> — `60.anm` · juggles party</summary>

![Juggler](images/gallery/monsters/60.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x4E` |
| Treasure | `0x55` |
| AC code | `0x03` |
| Damage code | `0x05` |
| Speed | `0x12` / `0x19` |
| Group attack | juggles party (chance tier 5) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x3C` |
| Magic resist | `0x80` |

</details>

<details><summary><strong>#45 Carnage Spirit</strong> — `52.anm` · sprays poison</summary>

![Carnage Spirit](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x18` |
| XP code | `0x49` |
| Treasure | `0x00` |
| AC code | `0x47` |
| Damage code | `0x07` |
| Speed | `0x02` / `0x10` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose 1 level |
| Adds friends | 5 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0x2B` |

</details>

<details><summary><strong>#46 Kobold Captain</strong> — `05.anm` · sprays poison</summary>

![Kobold Captain](images/gallery/monsters/05.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1B` |
| XP code | `0x45` |
| Treasure | `0x49` |
| AC code | `0x47` |
| Damage code | `0x09` |
| Speed | `0x01` / `0x12` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x05` |
| Magic resist | `0x01` |

</details>

<details><summary><strong>#47 Brainless One</strong> — `48.anm` · sprays poison</summary>

![Brainless One](images/gallery/monsters/48.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x13` |
| XP code | `0x44` |
| Treasure | `0x20` |
| AC code | `0x05` |
| Damage code | `0x07` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x30` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#48 Arachnoid</strong> — `01.anm` · sprays poison</summary>

![Arachnoid](images/gallery/monsters/01.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x46` |
| Treasure | `0x00` |
| AC code | `0x47` |
| Damage code | `0x0E` |
| Speed | `0x01` / `0x55` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x01` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#49 Insect Plague</strong> — `03.anm` · swarms</summary>

![Insect Plague](images/gallery/monsters/03.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x46` |
| Treasure | `0x20` |
| AC code | `0x04` |
| Damage code | `0x01` |
| Speed | `0x4F` / `0x10` |
| Group attack | swarms (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x03` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#50 Crazed Dwarf</strong> — `06.anm` · frenzies</summary>

![Crazed Dwarf](images/gallery/monsters/06.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x4B` |
| Treasure | `0x4D` |
| AC code | `0x46` |
| Damage code | `0x13` |
| Speed | `0x01` / `0x0F` |
| Group attack | frenzies (chance tier 3) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x06` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#51 Hermit</strong> — `07.anm` · sprays poison</summary>

![Hermit](images/gallery/monsters/07.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1D` |
| XP code | `0x44` |
| Treasure | `0xF6` |
| AC code | `0x08` |
| Damage code | `0x0E` |
| Speed | `0x00` / `0x0D` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Steals an Item |
| Adds friends | 3 (flee tier 1) |
| Picture | `0x07` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#52 Mutant Swine</strong> — `11.anm` · sprays poison</summary>

![Mutant Swine](images/gallery/monsters/11.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x47` |
| Treasure | `0x20` |
| AC code | `0x47` |
| Damage code | `0x0E` |
| Speed | `0x01` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x0B` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#53 Swamp Dog</strong> — `18.anm` · sprays poison</summary>

![Swamp Dog](images/gallery/monsters/18.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x45` |
| Treasure | `0x20` |
| AC code | `0x46` |
| Damage code | `0x13` |
| Speed | `0x00` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x12` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#54 Deadly Rattler</strong> — `20.anm` · sprays poison</summary>

![Deadly Rattler](images/gallery/monsters/20.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x45` |
| Treasure | `0x20` |
| AC code | `0x04` |
| Damage code | `0x1D` |
| Speed | `0x00` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x14` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#55 Woodsman</strong> — `32.anm` · sprays poison</summary>

![Woodsman](images/gallery/monsters/32.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x80` |
| Treasure | `0xE9` |
| AC code | `0x09` |
| Damage code | `0x13` |
| Speed | `0x01` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 20 (flee tier 2) |
| Picture | `0x20` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#56 Ninja</strong> — `40.anm` · sprays poison</summary>

![Ninja](images/gallery/monsters/40.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x4B` |
| Treasure | `0x0E` |
| AC code | `0x4E` |
| Damage code | `0x0B` |
| Speed | `0x02` / `0x1A` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Assassinates |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x28` |
| Magic resist | `0x62` |

</details>

<details><summary><strong>#57 Squire</strong> — `44.anm` · sprays poison</summary>

![Squire](images/gallery/monsters/44.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x48` |
| Treasure | `0x09` |
| AC code | `0x49` |
| Damage code | `0x0E` |
| Speed | `0x01` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x2C` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#58 Dancing Bones</strong> — `45.anm` · sprays poison</summary>

![Dancing Bones](images/gallery/monsters/45.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x44` |
| Treasure | `0x08` |
| AC code | `0x03` |
| Damage code | `0x09` |
| Speed | `0x01` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 3) |
| Picture | `0x2D` |
| Magic resist | `0x2B` |

</details>

<details><summary><strong>#59 Dancing Dead</strong> — `49.anm` · sprays poison</summary>

![Dancing Dead](images/gallery/monsters/49.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x46` |
| Treasure | `0x00` |
| AC code | `0x45` |
| Damage code | `0x0F` |
| Speed | `0x00` / `0x0B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 6 (flee tier 3) |
| Picture | `0xB1` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#60 Cursed Corpse</strong> — `50.anm` · sprays poison</summary>

![Cursed Corpse](images/gallery/monsters/50.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x4B` |
| Treasure | `0x00` |
| AC code | `0x47` |
| Damage code | `0x09` |
| Speed | `0x01` / `0x0F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Curse |
| Adds friends | 8 (flee tier 3) |
| Picture | `0x32` |
| Magic resist | `0x33` |

</details>

<details><summary><strong>#61 Nasty Witch</strong> — `58.anm` · pain</summary>

![Nasty Witch](images/gallery/monsters/58.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x25` |
| XP code | `0x47` |
| Treasure | `0xCE` |
| AC code | `0x06` |
| Damage code | `0x0B` |
| Speed | `0x51` / `0x15` |
| Group attack | pain (chance tier 6) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x3A` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#62 Super Sprite</strong> — `57.anm` · casts a curse</summary>

![Super Sprite](images/gallery/monsters/57.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x49` |
| Treasure | `0xCD` |
| AC code | `0x09` |
| Damage code | `0x0E` |
| Speed | `0x51` / `0x15` |
| Group attack | casts a curse (chance tier 4) |
| Single attack | Curse |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x39` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#63 Cat Corpse</strong> — `19.anm` · sprays poison</summary>

![Cat Corpse](images/gallery/monsters/19.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x45` |
| Treasure | `0x00` |
| AC code | `0x09` |
| Damage code | `0x11` |
| Speed | `0x01` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x13` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#64 Giant Scorpion</strong> — `02.anm` · sprays poison</summary>

![Giant Scorpion](images/gallery/monsters/02.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x4C` |
| Treasure | `0x00` |
| AC code | `0x4A` |
| Damage code | `0x13` |
| Speed | `0x02` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 10 (flee tier 2) |
| Picture | `0x02` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#65 Killer Bees</strong> — `03.anm` · swarms</summary>

![Killer Bees](images/gallery/monsters/03.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x4C` |
| Treasure | `0x00` |
| AC code | `0x48` |
| Damage code | `0x03` |
| Speed | `0x3F` / `0x13` |
| Group attack | swarms (chance tier 3) |
| Single attack | Poison |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x03` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#66 Minor Demon</strong> — `09.anm` · energy blast</summary>

![Minor Demon](images/gallery/monsters/09.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4B` |
| Treasure | `0x0D` |
| AC code | `0xCC` |
| Damage code | `0x53` |
| Speed | `0x51` / `0x11` |
| Group attack | energy blast (chance tier 3) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x09` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#67 Hunchback</strong> — `12.anm` · sprays poison</summary>

![Hunchback](images/gallery/monsters/12.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x48` |
| Treasure | `0xE8` |
| AC code | `0x82` |
| Damage code | `0x0B` |
| Speed | `0x01` / `0x09` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 20 (flee tier 1) |
| Picture | `0x0C` |
| Magic resist | `0x10` |

</details>

<details><summary><strong>#68 Giant Ogre</strong> — `15.anm` · sprays poison</summary>

![Giant Ogre](images/gallery/monsters/15.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x4E` |
| Treasure | `0x52` |
| AC code | `0x47` |
| Damage code | `0x24` |
| Speed | `0x01` / `0x10` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x0F` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#69 Werebat</strong> — `16.anm` · sprays poison</summary>

![Werebat](images/gallery/monsters/16.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x22` |
| XP code | `0x47` |
| Treasure | `0x00` |
| AC code | `0x4C` |
| Damage code | `0x09` |
| Speed | `0x02` / `0x17` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 15 (flee tier 1) |
| Picture | `0x90` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#70 Wind Mare</strong> — `21.anm` · sprays poison</summary>

![Wind Mare](images/gallery/monsters/21.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x80` |
| Treasure | `0x14` |
| AC code | `0xCE` |
| Damage code | `0x0B` |
| Speed | `0x02` / `0x5B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Sleep |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x15` |
| Magic resist | `0x62` |

</details>

<details><summary><strong>#71 Werebull</strong> — `22.anm` · sprays poison</summary>

![Werebull](images/gallery/monsters/22.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3D` |
| XP code | `0x4A` |
| Treasure | `0x8D` |
| AC code | `0x49` |
| Damage code | `0x24` |
| Speed | `0x00` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x96` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#72 Snapping Spore</strong> — `27.anm` · explodes</summary>

![Snapping Spore](images/gallery/monsters/27.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x48` |
| Treasure | `0x28` |
| AC code | `0x45` |
| Damage code | `0x18` |
| Speed | `0x01` / `0x0F` |
| Group attack | explodes (chance tier 2) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x1B` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#73 Cavalier</strong> — `31.anm` · sprays poison</summary>

![Cavalier](images/gallery/monsters/31.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x4D` |
| Treasure | `0x52` |
| AC code | `0x50` |
| Damage code | `0x13` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x1F` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#74 Druid</strong> — `36.anm` · silence</summary>

![Druid](images/gallery/monsters/36.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x47` |
| Treasure | `0x8D` |
| AC code | `0x08` |
| Damage code | `0x0B` |
| Speed | `0x11` / `0x15` |
| Group attack | silence (chance tier 5) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 1) |
| Picture | `0x24` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#75 Crazed Native</strong> — `42.anm` · frenzies</summary>

![Crazed Native](images/gallery/monsters/42.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x1D` |
| XP code | `0x80` |
| Treasure | `0x28` |
| AC code | `0x47` |
| Damage code | `0x0E` |
| Speed | `0x03` / `0x13` |
| Group attack | frenzies (chance tier 3) |
| Single attack | nothing |
| Adds friends | 30 (flee tier 2) |
| Picture | `0x2A` |
| Magic resist | `0x80` |

</details>

<details><summary><strong>#76 Coffin Creep</strong> — `49.anm` · drains magic</summary>

![Coffin Creep](images/gallery/monsters/49.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4A` |
| Treasure | `0x0D` |
| AC code | `0xC5` |
| Damage code | `0xC9` |
| Speed | `0x11` / `0xC5` |
| Group attack | drains magic (chance tier 3) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 3) |
| Picture | `0x31` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#77 Gargoyle</strong> — `53.anm` · sprays poison</summary>

![Gargoyle](images/gallery/monsters/53.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4B` |
| Treasure | `0x0D` |
| AC code | `0xC9` |
| Damage code | `0x4C` |
| Speed | `0x02` / `0x53` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Paralyse |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x35` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#78 Vampiric Rat</strong> — `04.anm` · sprays poison</summary>

![Vampiric Rat](images/gallery/monsters/04.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x4A` |
| Treasure | `0x20` |
| AC code | `0x48` |
| Damage code | `0x0D` |
| Speed | `0x01` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 3) |
| Picture | `0x04` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#79 Cursed Slayer</strong> — `22.anm` · sprays poison</summary>

![Cursed Slayer](images/gallery/monsters/22.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4B` |
| Treasure | `0x09` |
| AC code | `0x4C` |
| Damage code | `0x11` |
| Speed | `0x02` / `0x17` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Curse |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x16` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#80 Viking</strong> — `06.anm` · sprays poison</summary>

![Viking](images/gallery/monsters/06.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x54` |
| Treasure | `0x4D` |
| AC code | `0x4D` |
| Damage code | `0x1D` |
| Speed | `0x02` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x06` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#81 Gnome</strong> — `07.anm` · sprays poison</summary>

![Gnome](images/gallery/monsters/07.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x4C` |
| Treasure | `0xF5` |
| AC code | `0x09` |
| Damage code | `0x0B` |
| Speed | `0x01` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose gold |
| Adds friends | 20 (flee tier 0) |
| Picture | `0x07` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#82 Minor Devil</strong> — `10.anm` · fireballs</summary>

![Minor Devil](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x57` |
| Treasure | `0x0D` |
| AC code | `0xCF` |
| Damage code | `0x63` |
| Speed | `0x11` / `0x52` |
| Group attack | fireballs (chance tier 3) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x0A` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#83 Warrior Boar</strong> — `11.anm` · sprays poison</summary>

![Warrior Boar](images/gallery/monsters/11.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x52` |
| Treasure | `0x20` |
| AC code | `0x4A` |
| Damage code | `0x1D` |
| Speed | `0x01` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x0B` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#84 Cockatrice</strong> — `17.anm` · sprays poison</summary>

![Cockatrice](images/gallery/monsters/17.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x55` |
| Treasure | `0xCE` |
| AC code | `0xC9` |
| Damage code | `0x53` |
| Speed | `0x02` / `0x51` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Stones |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x11` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#85 Killer Canine</strong> — `18.anm` · sprays poison</summary>

![Killer Canine](images/gallery/monsters/18.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x53` |
| Treasure | `0x20` |
| AC code | `0x4C` |
| Damage code | `0x24` |
| Speed | `0x01` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x12` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#86 Killer Cobra</strong> — `20.anm` · sprays poison</summary>

![Killer Cobra](images/gallery/monsters/20.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4F` |
| Treasure | `0x20` |
| AC code | `0x49` |
| Damage code | `0x27` |
| Speed | `0x00` / `0x12` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x14` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#87 Champion</strong> — `28.anm` · sprays poison</summary>

![Champion](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x5A` |
| Treasure | `0x52` |
| AC code | `0x13` |
| Damage code | `0xDD` |
| Speed | `0x02` / `0x55` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x1C` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#88 Gate Keeper</strong> — `29.anm` · sprays poison</summary>

![Gate Keeper](images/gallery/monsters/29.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x54` |
| Treasure | `0xED` |
| AC code | `0x4E` |
| Damage code | `0xE3` |
| Speed | `0x00` / `0xCC` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x9D` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#89 Shaman</strong> — `34.anm` · paralyze</summary>

![Shaman](images/gallery/monsters/34.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x51` |
| Treasure | `0x0D` |
| AC code | `0x07` |
| Damage code | `0x0B` |
| Speed | `0x30` / `0x10` |
| Group attack | paralyze (chance tier 4) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 1) |
| Picture | `0x22` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#90 Illusionist</strong> — `37.anm` · drains spell level</summary>

![Illusionist](images/gallery/monsters/37.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x2C` |
| XP code | `0x54` |
| Treasure | `0x0E` |
| AC code | `0x0A` |
| Damage code | `0xC9` |
| Speed | `0xB0` / `0xD4` |
| Group attack | drains spell level (chance tier 3) |
| Single attack | loose gems |
| Adds friends | 8 (flee tier 1) |
| Picture | `0x25` |
| Magic resist | `0x22` |

</details>

<details><summary><strong>#91 Mounted Patrol</strong> — `44.anm` · sprays poison</summary>

![Mounted Patrol](images/gallery/monsters/44.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x5B` |
| Treasure | `0x56` |
| AC code | `0x55` |
| Damage code | `0x18` |
| Speed | `0x03` / `0x12` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x2C` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#92 Night Stalker</strong> — `46.anm` · sprays poison</summary>

![Night Stalker](images/gallery/monsters/46.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x52` |
| Treasure | `0x14` |
| AC code | `0xCD` |
| Damage code | `0x1D` |
| Speed | `0x01` / `0x0E` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose 1 level |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x2E` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#93 Wraith</strong> — `51.anm` · sprays poison</summary>

![Wraith](images/gallery/monsters/51.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x82` |
| Treasure | `0x00` |
| AC code | `0xC9` |
| Damage code | `0x11` |
| Speed | `0x04` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | gives you Personality |
| Adds friends | 10 (flee tier 3) |
| Picture | `0x33` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#94 Mad Peasant</strong> — `12.anm` · frenzies</summary>

![Mad Peasant](images/gallery/monsters/12.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x58` |
| Treasure | `0x68` |
| AC code | `0x0C` |
| Damage code | `0x1D` |
| Speed | `0x01` / `0x12` |
| Group attack | frenzies (chance tier 2) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x0C` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#95 Canine Creep</strong> — `05.anm` · sprays poison</summary>

![Canine Creep](images/gallery/monsters/05.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3F` |
| XP code | `0x57` |
| Treasure | `0x51` |
| AC code | `0x4E` |
| Damage code | `0x13` |
| Speed | `0x02` / `0x17` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x05` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#96 Dinobug</strong> — `02.anm` · sprays poison</summary>

![Dinobug](images/gallery/monsters/02.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x81` |
| Treasure | `0x28` |
| AC code | `0x49` |
| Damage code | `0x27` |
| Speed | `0x00` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x02` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#97 Swarming Wasps</strong> — `03.anm` · swarms</summary>

![Swarming Wasps](images/gallery/monsters/03.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x5D` |
| Treasure | `0x00` |
| AC code | `0x4E` |
| Damage code | `0x04` |
| Speed | `0x3F` / `0x14` |
| Group attack | swarms (chance tier 3) |
| Single attack | Poison |
| Adds friends | 5 (flee tier 3) |
| Picture | `0x03` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#98 Leprechaun</strong> — `08.anm` · vaporizes valuables</summary>

![Leprechaun](images/gallery/monsters/08.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x83` |
| Treasure | `0xDE` |
| AC code | `0xDB` |
| Damage code | `0x13` |
| Speed | `0x10` / `0x15` |
| Group attack | vaporizes valuables (chance tier 4) |
| Single attack | loose all Gold |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x08` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#99 Flaming Fear</strong> — `09.anm` · breathes fire</summary>

![Flaming Fear](images/gallery/monsters/09.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x5F` |
| Treasure | `0x05` |
| AC code | `0xD1` |
| Damage code | `0xD3` |
| Speed | `0x51` / `0x91` |
| Group attack | breathes fire (chance tier 5) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 3) |
| Picture | `0x89` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#100 Leper</strong> — `12.anm` · sprays poison</summary>

![Leper](images/gallery/monsters/12.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x27` |
| XP code | `0x4E` |
| Treasure | `0xE8` |
| AC code | `0x04` |
| Damage code | `0x09` |
| Speed | `0x00` / `0x07` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 100 (flee tier 1) |
| Picture | `0x0C` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#101 Troll</strong> — `13.anm` · sprays poison</summary>

![Troll](images/gallery/monsters/13.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x83` |
| Treasure | `0xD6` |
| AC code | `0xCC` |
| Damage code | `0x1D` |
| Speed | `0x03` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 2) |
| Picture | `0x8D` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#102 Acidic Blob</strong> — `14.anm` · sprays acid</summary>

![Acidic Blob](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x54` |
| Treasure | `0x04` |
| AC code | `0x4E` |
| Damage code | `0xDD` |
| Speed | `0x41` / `0xC6` |
| Group attack | sprays acid (chance tier 3) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x8E` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#103 Werewolf</strong> — `18.anm` · sprays poison</summary>

![Werewolf](images/gallery/monsters/18.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x5F` |
| Treasure | `0x11` |
| AC code | `0xD0` |
| Damage code | `0x18` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x92` |
| Magic resist | `0x22` |

</details>

<details><summary><strong>#104 Pyro Hydra</strong> — `25.anm` · breathes fire</summary>

![Pyro Hydra](images/gallery/monsters/25.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x84` |
| Treasure | `0x1E` |
| AC code | `0x4E` |
| Damage code | `0x64` |
| Speed | `0x42` / `0x13` |
| Group attack | breathes fire (chance tier 4) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x19` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#105 Castle Guard</strong> — `33.anm` · sprays poison</summary>

![Castle Guard](images/gallery/monsters/33.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x59` |
| Treasure | `0xD1` |
| AC code | `0x10` |
| Damage code | `0x1F` |
| Speed | `0x01` / `0x12` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 15 (flee tier 1) |
| Picture | `0x21` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#106 Thief</strong> — `39.anm` · sprays poison</summary>

![Thief](images/gallery/monsters/39.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x5B` |
| Treasure | `0xD6` |
| AC code | `0x4F` |
| Damage code | `0x0F` |
| Speed | `0x02` / `0x19` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Loose all Gems |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x27` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#107 Warrior Maiden</strong> — `42.anm` · sprays poison</summary>

![Warrior Maiden](images/gallery/monsters/42.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x84` |
| Treasure | `0xE8` |
| AC code | `0xD2` |
| Damage code | `0x13` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 15 (flee tier 1) |
| Picture | `0x2A` |
| Magic resist | `0x88` |

</details>

<details><summary><strong>#108 Swamp Thing</strong> — `50.anm` · sprays poison</summary>

![Swamp Thing](images/gallery/monsters/50.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x83` |
| Treasure | `0xF4` |
| AC code | `0xCA` |
| Damage code | `0xA3` |
| Speed | `0x11` / `0xD0` |
| Group attack | sprays poison (chance tier 3) |
| Single attack | Disease |
| Adds friends | 4 (flee tier 3) |
| Picture | `0xB2` |
| Magic resist | `0x01` |

</details>

<details><summary><strong>#109 Iron Wizard</strong> — `59.anm` · fireballs</summary>

![Iron Wizard](images/gallery/monsters/59.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x84` |
| Treasure | `0x04` |
| AC code | `0x54` |
| Damage code | `0x1D` |
| Speed | `0x91` / `0x13` |
| Group attack | fireballs (chance tier 3) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x3B` |
| Magic resist | `0x07` |

</details>

<details><summary><strong>#110 Mutant</strong> — `47.anm` · energy blast</summary>

![Mutant](images/gallery/monsters/47.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x5F` |
| Treasure | `0x52` |
| AC code | `0xCF` |
| Damage code | `0xDD` |
| Speed | `0x31` / `0x8F` |
| Group attack | energy blast (chance tier 2) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 3) |
| Picture | `0xAF` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#111 Strangler</strong> — `48.anm` · paralyze</summary>

![Strangler](images/gallery/monsters/48.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x83` |
| Treasure | `0x12` |
| AC code | `0x51` |
| Damage code | `0x18` |
| Speed | `0x32` / `0x18` |
| Group attack | paralyze (chance tier 3) |
| Single attack | Collapse |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x30` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#112 Dwarven Knight</strong> — `06.anm` · sprays poison</summary>

![Dwarven Knight](images/gallery/monsters/06.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x84` |
| Treasure | `0x9E` |
| AC code | `0x56` |
| Damage code | `0x5D` |
| Speed | `0x03` / `0x57` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x06` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#113 Horned Fiend</strong> — `10.anm` · gazes</summary>

![Horned Fiend](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x85` |
| Treasure | `0x14` |
| AC code | `0xD1` |
| Damage code | `0x53` |
| Speed | `0x12` / `0x52` |
| Group attack | gazes (chance tier 2) |
| Single attack | Halves all Stats |
| Adds friends | 8 (flee tier 3) |
| Picture | `0x0A` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#114 Swamp Beast</strong> — `13.anm` · sprays acid</summary>

![Swamp Beast](images/gallery/monsters/13.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x84` |
| Treasure | `0xF4` |
| AC code | `0x4A` |
| Damage code | `0x12` |
| Speed | `0x23` / `0x90` |
| Group attack | sprays acid (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x8D` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#115 Hill Giant</strong> — `15.anm` · sprays poison</summary>

![Hill Giant](images/gallery/monsters/15.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4B` |
| XP code | `0x84` |
| Treasure | `0x52` |
| AC code | `0x50` |
| Damage code | `0x66` |
| Speed | `0x01` / `0x54` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x0F` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#116 Wyvern</strong> — `23.anm` · sprays poison</summary>

![Wyvern](images/gallery/monsters/23.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x84` |
| Treasure | `0x5E` |
| AC code | `0x4E` |
| Damage code | `0x23` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x17` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#117 Earth Wyrm</strong> — `24.anm` · breathes fire</summary>

![Earth Wyrm](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4C` |
| XP code | `0x86` |
| Treasure | `0x1E` |
| AC code | `0xD2` |
| Damage code | `0x65` |
| Speed | `0x42` / `0x56` |
| Group attack | breathes fire (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x18` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#118 White Knight</strong> — `31.anm` · sprays poison</summary>

![White Knight](images/gallery/monsters/31.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x87` |
| Treasure | `0x52` |
| AC code | `0x51` |
| Damage code | `0x5F` |
| Speed | `0x03` / `0x5A` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x1F` |
| Magic resist | `0xB3` |

</details>

<details><summary><strong>#119 Necromancer</strong> — `36.anm` · fingers of death</summary>

![Necromancer](images/gallery/monsters/36.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x84` |
| Treasure | `0xD6` |
| AC code | `0x0C` |
| Damage code | `0x0E` |
| Speed | `0x40` / `0x1E` |
| Group attack | fingers of death (chance tier 5) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 1) |
| Picture | `0x24` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#120 Mountain Man</strong> — `43.anm` · sprays poison</summary>

![Mountain Man](images/gallery/monsters/43.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x83` |
| Treasure | `0xE9` |
| AC code | `0x4A` |
| Damage code | `0x16` |
| Speed | `0x02` / `0x54` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 20 (flee tier 1) |
| Picture | `0x2B` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#121 Gravewalker</strong> — `50.anm` · sprays poison</summary>

![Gravewalker](images/gallery/monsters/50.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x84` |
| Treasure | `0x04` |
| AC code | `0xCE` |
| Damage code | `0x53` |
| Speed | `0x01` / `0x56` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose experience levels |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x32` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#122 Phantom</strong> — `51.anm` · drains magic</summary>

![Phantom](images/gallery/monsters/51.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3F` |
| XP code | `0x85` |
| Treasure | `0x04` |
| AC code | `0xD2` |
| Damage code | `0xDD` |
| Speed | `0x81` / `0xD4` |
| Group attack | drains magic (chance tier 1) |
| Single attack | Spell points loose all |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x33` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#123 Lost Soul</strong> — `52.anm` · drains spell level</summary>

![Lost Soul](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x85` |
| Treasure | `0x0C` |
| AC code | `0xD1` |
| Damage code | `0xD8` |
| Speed | `0xF1` / `0xD8` |
| Group attack | drains spell level (chance tier 5) |
| Single attack | Ages (non perm) |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#124 Slasher</strong> — `53.anm` · sprays poison</summary>

![Slasher](images/gallery/monsters/53.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x85` |
| Treasure | `0x0D` |
| AC code | `0xCA` |
| Damage code | `0x13` |
| Speed | `0x03` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Assassinates |
| Adds friends | 8 (flee tier 3) |
| Picture | `0xB5` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#125 Guardian</strong> — `54.anm` · breathes gas</summary>

![Guardian](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x87` |
| Treasure | `0x04` |
| AC code | `0xCC` |
| Damage code | `0xE4` |
| Speed | `0x20` / `0xCE` |
| Group attack | breathes gas (chance tier 1) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x36` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#126 Seductress</strong> — `58.anm` · paralyze</summary>

![Seductress](images/gallery/monsters/58.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x87` |
| Treasure | `0xD6` |
| AC code | `0x08` |
| Damage code | `0x09` |
| Speed | `0x90` / `0x19` |
| Group attack | paralyze (chance tier 3) |
| Single attack | Paralyse |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x3A` |
| Magic resist | `0x6B` |

</details>

<details><summary><strong>#127 Pixie</strong> — `57.anm` · casts a curse</summary>

![Pixie](images/gallery/monsters/57.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x85` |
| Treasure | `0x8E` |
| AC code | `0x93` |
| Damage code | `0x1D` |
| Speed | `0x11` / `0x57` |
| Group attack | casts a curse (chance tier 2) |
| Single attack | Loose all Gems |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x39` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#128 Lightning Bugs</strong> — `03.anm` · breathes lightning</summary>

![Lightning Bugs](images/gallery/monsters/03.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x88` |
| Treasure | `0x00` |
| AC code | `0x52` |
| Damage code | `0x89` |
| Speed | `0x49` / `0x58` |
| Group attack | breathes lightning (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x03` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#129 Trickster</strong> — `08.anm` · sprays poison</summary>

![Trickster](images/gallery/monsters/08.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x86` |
| Treasure | `0xD6` |
| AC code | `0x52` |
| Damage code | `0x13` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Loose all Gems |
| Adds friends | 3 (flee tier 1) |
| Picture | `0x08` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#130 Griffin</strong> — `17.anm` · sprays poison</summary>

![Griffin](images/gallery/monsters/17.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x8C` |
| Treasure | `0xD6` |
| AC code | `0xD3` |
| Damage code | `0x58` |
| Speed | `0x04` / `0x55` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Stones |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x11` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#131 Pegasus</strong> — `21.anm` · sprays poison</summary>

![Pegasus](images/gallery/monsters/21.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4B` |
| XP code | `0x8A` |
| Treasure | `0xFE` |
| AC code | `0xD9` |
| Damage code | `0xE3` |
| Speed | `0x02` / `0xDC` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x15` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#132 Gorgon</strong> — `22.anm` · gazes</summary>

![Gorgon](images/gallery/monsters/22.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x8C` |
| Treasure | `0x52` |
| AC code | `0x4D` |
| Damage code | `0x5D` |
| Speed | `0x52` / `0x56` |
| Group attack | gazes (chance tier 3) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 2) |
| Picture | `0x16` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#133 Cloud Dragon</strong> — `23.anm` · breathes cold</summary>

![Cloud Dragon](images/gallery/monsters/23.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4F` |
| XP code | `0x8C` |
| Treasure | `0xDE` |
| AC code | `0xD2` |
| Damage code | `0x9D` |
| Speed | `0x54` / `0x59` |
| Group attack | breathes cold (chance tier 4) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x17` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#134 Troubadour</strong> — `28.anm` · sprays poison</summary>

![Troubadour](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4B` |
| XP code | `0x86` |
| Treasure | `0xD6` |
| AC code | `0x4F` |
| Damage code | `0xDD` |
| Speed | `0x01` / `0xD1` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x1C` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#135 Paladin</strong> — `30.anm` · sprays poison</summary>

![Paladin](images/gallery/monsters/30.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4B` |
| XP code | `0x8A` |
| Treasure | `0xD6` |
| AC code | `0x57` |
| Damage code | `0xDD` |
| Speed | `0x04` / `0x59` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x1E` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#136 Elf Warrior</strong> — `32.anm` · sprays poison</summary>

![Elf Warrior](images/gallery/monsters/32.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4B` |
| XP code | `0x85` |
| Treasure | `0xD2` |
| AC code | `0x15` |
| Damage code | `0x13` |
| Speed | `0x03` / `0x1F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x20` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#137 Priest</strong> — `34.anm` · paralyze</summary>

![Priest](images/gallery/monsters/34.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x85` |
| Treasure | `0xD6` |
| AC code | `0x13` |
| Damage code | `0x0B` |
| Speed | `0x71` / `0x14` |
| Group attack | paralyze (chance tier 5) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 1) |
| Picture | `0x22` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#138 Assassin</strong> — `40.anm` · sprays poison</summary>

![Assassin](images/gallery/monsters/40.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x89` |
| Treasure | `0x12` |
| AC code | `0x55` |
| Damage code | `0x27` |
| Speed | `0x01` / `0x1B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Assassinates |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x28` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#139 Amazon</strong> — `42.anm` · sprays poison</summary>

![Amazon](images/gallery/monsters/42.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x84` |
| Treasure | `0xE8` |
| AC code | `0x4B` |
| Damage code | `0x1D` |
| Speed | `0x01` / `0x17` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 1) |
| Picture | `0x2A` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#140 Grim Reaper</strong> — `46.anm` · fingers of death</summary>

![Grim Reaper](images/gallery/monsters/46.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x89` |
| Treasure | `0x16` |
| AC code | `0xCF` |
| Damage code | `0xD8` |
| Speed | `0xF1` / `0x4D` |
| Group attack | fingers of death (chance tier 3) |
| Single attack | Kills |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x2E` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#141 Mummy</strong> — `49.anm` · sprays poison</summary>

![Mummy](images/gallery/monsters/49.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x87` |
| Treasure | `0x04` |
| AC code | `0xCA` |
| Damage code | `0xA4` |
| Speed | `0x01` / `0x49` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x31` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#142 Bonehead</strong> — `45.anm` · explodes</summary>

![Bonehead](images/gallery/monsters/45.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x86` |
| Treasure | `0x15` |
| AC code | `0xD3` |
| Damage code | `0x1D` |
| Speed | `0x02` / `0x0F` |
| Group attack | explodes (chance tier 2) |
| Single attack | Curse |
| Adds friends | 6 (flee tier 3) |
| Picture | `0xAD` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#143 Melting Man</strong> — `47.anm` · sprays poison</summary>

![Melting Man](images/gallery/monsters/47.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4C` |
| XP code | `0x88` |
| Treasure | `0x12` |
| AC code | `0x55` |
| Damage code | `0xDD` |
| Speed | `0x02` / `0x93` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Paralyse |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x2F` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#144 Demon Soldier</strong> — `05.anm` · sprays poison</summary>

![Demon Soldier](images/gallery/monsters/05.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x91` |
| Treasure | `0x1E` |
| AC code | `0xD5` |
| Damage code | `0x64` |
| Speed | `0x04` / `0x52` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 30 (flee tier 2) |
| Picture | `0x05` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#145 Fire Devil</strong> — `09.anm` · fireballs</summary>

![Fire Devil](images/gallery/monsters/09.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x91` |
| Treasure | `0x15` |
| AC code | `0xD5` |
| Damage code | `0x65` |
| Speed | `0x72` / `0x52` |
| Group attack | fireballs (chance tier 4) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x09` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#146 Apparition</strong> — `10.anm` · sprays poison</summary>

![Apparition](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x8A` |
| Treasure | `0x14` |
| AC code | `0xD3` |
| Damage code | `0x1D` |
| Speed | `0x02` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Ages (non perm) |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x0A` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#147 Vampire</strong> — `16.anm` · lightning bolts</summary>

![Vampire](images/gallery/monsters/16.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x98` |
| Treasure | `0x1E` |
| AC code | `0xD7` |
| Damage code | `0xE5` |
| Speed | `0x92` / `0xCF` |
| Group attack | lightning bolts (chance tier 3) |
| Single attack | gives you Personality |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x90` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#148 Frost Dragon</strong> — `23.anm` · breathes cold</summary>

![Frost Dragon](images/gallery/monsters/23.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x95` |
| Treasure | `0x5F` |
| AC code | `0xD5` |
| Damage code | `0x23` |
| Speed | `0x74` / `0xCF` |
| Group attack | breathes cold (chance tier 4) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x17` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#149 Dinosaur</strong> — `26.anm` · sprays poison</summary>

![Dinosaur](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x8F` |
| Treasure | `0x10` |
| AC code | `0x4F` |
| Damage code | `0x29` |
| Speed | `0x01` / `0x14` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 1) |
| Picture | `0x1A` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#150 Avenger</strong> — `31.anm` · sprays poison</summary>

![Avenger](images/gallery/monsters/31.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4F` |
| XP code | `0x8E` |
| Treasure | `0x11` |
| AC code | `0x56` |
| Damage code | `0x18` |
| Speed | `0x03` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x1F` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#151 Court Bowman</strong> — `33.anm` · sprays poison</summary>

![Court Bowman](images/gallery/monsters/33.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x93` |
| Treasure | `0xD2` |
| AC code | `0x18` |
| Damage code | `0x23` |
| Speed | `0x05` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x21` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#152 Holy Man</strong> — `35.anm` · invokes power</summary>

![Holy Man](images/gallery/monsters/35.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x93` |
| Treasure | `0xD6` |
| AC code | `0x13` |
| Damage code | `0x0E` |
| Speed | `0x11` / `0x15` |
| Group attack | invokes power (chance tier 3) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x23` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#153 Court Mage</strong> — `37.anm` · super shock</summary>

![Court Mage](images/gallery/monsters/37.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x95` |
| Treasure | `0xD5` |
| AC code | `0x12` |
| Damage code | `0x53` |
| Speed | `0xF0` / `0x63` |
| Group attack | super shock (chance tier 6) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x25` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#154 Warlock</strong> — `37.anm` · disintegrate</summary>

![Warlock](images/gallery/monsters/37.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x94` |
| Treasure | `0xD5` |
| AC code | `0x13` |
| Damage code | `0xD2` |
| Speed | `0xB1` / `0x1F` |
| Group attack | disintegrate (chance tier 5) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x25` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#155 Barbarian</strong> — `42.anm` · sprays poison</summary>

![Barbarian](images/gallery/monsters/42.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x8F` |
| Treasure | `0xF1` |
| AC code | `0x4F` |
| Damage code | `0x5D` |
| Speed | `0x04` / `0x56` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 30 (flee tier 2) |
| Picture | `0x2A` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#156 Royal Horseman</strong> — `44.anm` · sprays poison</summary>

![Royal Horseman](images/gallery/monsters/44.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x97` |
| Treasure | `0x16` |
| AC code | `0x5F` |
| Damage code | `0x23` |
| Speed | `0x05` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x2C` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#157 Court Jester</strong> — `60.anm` · juggles party</summary>

![Court Jester](images/gallery/monsters/60.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x47` |
| XP code | `0x98` |
| Treasure | `0x97` |
| AC code | `0xD0` |
| Damage code | `0x13` |
| Speed | `0x42` / `0x17` |
| Group attack | juggles party (chance tier 5) |
| Single attack | Items Scrambled |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x3C` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#158 Fire Faery</strong> — `57.anm` · breathes fire</summary>

![Fire Faery](images/gallery/monsters/57.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x56` |
| XP code | `0x93` |
| Treasure | `0x97` |
| AC code | `0x95` |
| Damage code | `0xE3` |
| Speed | `0x72` / `0x1B` |
| Group attack | breathes fire (chance tier 4) |
| Single attack | Loose all Gems |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x39` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#159 Thug Leader</strong> — `39.anm` · sprays poison</summary>

![Thug Leader](images/gallery/monsters/39.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x55` |
| XP code | `0x93` |
| Treasure | `0x52` |
| AC code | `0x55` |
| Damage code | `0x1D` |
| Speed | `0x03` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Collapse |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x27` |
| Magic resist | `0x01` |

</details>

<details><summary><strong>#160 Dino Spider</strong> — `01.anm` · sprays poison</summary>

![Dino Spider](images/gallery/monsters/01.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x93` |
| Treasure | `0x10` |
| AC code | `0x53` |
| Damage code | `0x29` |
| Speed | `0x41` / `0x13` |
| Group attack | sprays poison (chance tier 3) |
| Single attack | Poison |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x01` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#161 Plant Golem</strong> — `13.anm` · sprays poison</summary>

![Plant Golem](images/gallery/monsters/13.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x9D` |
| Treasure | `0x05` |
| AC code | `0xDD` |
| Damage code | `0x25` |
| Speed | `0x01` / `0x0D` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x0D` |
| Magic resist | `0x87` |

</details>

<details><summary><strong>#162 Stone Golem</strong> — `15.anm` · sprays poison</summary>

![Stone Golem](images/gallery/monsters/15.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xA3` |
| Treasure | `0x05` |
| AC code | `0xDD` |
| Damage code | `0x26` |
| Speed | `0x01` / `0x11` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x0F` |
| Magic resist | `0xA7` |

</details>

<details><summary><strong>#163 War Eagle</strong> — `17.anm` · sprays poison</summary>

![War Eagle](images/gallery/monsters/17.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0x98` |
| Treasure | `0x11` |
| AC code | `0xD4` |
| Damage code | `0x66` |
| Speed | `0x02` / `0x5B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x11` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#164 Guardian Hound</strong> — `18.anm` · breathes acid</summary>

![Guardian Hound](images/gallery/monsters/18.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x93` |
| Treasure | `0x00` |
| AC code | `0xCE` |
| Damage code | `0x27` |
| Speed | `0x71` / `0x1F` |
| Group attack | breathes acid (chance tier 3) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x12` |
| Magic resist | `0x42` |

</details>

<details><summary><strong>#165 Minotaur</strong> — `22.anm` · fireballs</summary>

![Minotaur](images/gallery/monsters/22.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x9D` |
| Treasure | `0x1E` |
| AC code | `0xDD` |
| Damage code | `0xE7` |
| Speed | `0x41` / `0x63` |
| Group attack | fireballs (chance tier 3) |
| Single attack | Halves all Stats |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x96` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#166 Fire Dragon</strong> — `24.anm` · breathes fire</summary>

![Fire Dragon](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA3` |
| Treasure | `0x1F` |
| AC code | `0xD8` |
| Damage code | `0xE4` |
| Speed | `0x94` / `0x23` |
| Group attack | breathes fire (chance tier 5) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x18` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#167 Shadow Rogue</strong> — `38.anm` · sprays poison</summary>

![Shadow Rogue](images/gallery/monsters/38.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0x98` |
| Treasure | `0xD6` |
| AC code | `0x56` |
| Damage code | `0x5D` |
| Speed | `0x05` / `0x5F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose all Gold |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x26` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#168 Crusader</strong> — `30.anm` · sprays poison</summary>

![Crusader](images/gallery/monsters/30.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x93` |
| Treasure | `0xD2` |
| AC code | `0xDC` |
| Damage code | `0x23` |
| Speed | `0x04` / `0x23` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 5 (flee tier 2) |
| Picture | `0x1E` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#169 Chancellor</strong> — `35.anm` · super shock</summary>

![Chancellor](images/gallery/monsters/35.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x9D` |
| Treasure | `0xF5` |
| AC code | `0x13` |
| Damage code | `0x13` |
| Speed | `0xF0` / `0x1B` |
| Group attack | super shock (chance tier 5) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 1) |
| Picture | `0x23` |
| Magic resist | `0xA2` |

</details>

<details><summary><strong>#170 Ghost</strong> — `51.anm` · sprays poison</summary>

![Ghost](images/gallery/monsters/51.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0xA3` |
| Treasure | `0x0C` |
| AC code | `0xD0` |
| Damage code | `0x5D` |
| Speed | `0x01` / `0xE3` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Ages (PERM) |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x33` |
| Magic resist | `0x27` |

</details>

<details><summary><strong>#171 Dead Head</strong> — `54.anm` · sprays poison</summary>

![Dead Head](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0x98` |
| Treasure | `0x05` |
| AC code | `0xCE` |
| Damage code | `0x24` |
| Speed | `0x01` / `0x16` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose Experience |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x36` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#172 Enchantress</strong> — `58.anm` · dancing sword</summary>

![Enchantress](images/gallery/monsters/58.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x98` |
| Treasure | `0xD6` |
| AC code | `0x0C` |
| Damage code | `0x58` |
| Speed | `0x90` / `0x64` |
| Group attack | dancing sword (chance tier 5) |
| Single attack | Spell points loose all |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x3A` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#173 Warbot</strong> — `59.anm` · disintegrate</summary>

![Warbot](images/gallery/monsters/59.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA3` |
| Treasure | `0x04` |
| AC code | `0x58` |
| Damage code | `0xE5` |
| Speed | `0xF2` / `0xE4` |
| Group attack | disintegrate (chance tier 6) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 3) |
| Picture | `0x3B` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#174 Stalker</strong> — `19.anm` · sprays poison</summary>

![Stalker](images/gallery/monsters/19.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4D` |
| XP code | `0x9D` |
| Treasure | `0x20` |
| AC code | `0x97` |
| Damage code | `0x23` |
| Speed | `0x02` / `0x23` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 8 (flee tier 2) |
| Picture | `0x13` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#175 Hatchet Man</strong> — `43.anm` · sprays poison</summary>

![Hatchet Man](images/gallery/monsters/43.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x96` |
| Treasure | `0x1A` |
| AC code | `0x58` |
| Damage code | `0x1F` |
| Speed | `0x04` / `0x23` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Assassinates |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x2B` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#176 Dwarven Elder</strong> — `06.anm` · sprays poison</summary>

![Dwarven Elder](images/gallery/monsters/06.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA6` |
| Treasure | `0xDE` |
| AC code | `0xD7` |
| Damage code | `0x67` |
| Speed | `0x03` / `0x5F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x06` |
| Magic resist | `0x62` |

</details>

<details><summary><strong>#177 Ooze Warrior</strong> — `14.anm` · sprays acid</summary>

![Ooze Warrior](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x62` |
| XP code | `0xA5` |
| Treasure | `0x00` |
| AC code | `0xD5` |
| Damage code | `0xE6` |
| Speed | `0x92` / `0xD7` |
| Group attack | sprays acid (chance tier 3) |
| Single attack | gives you Personality |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x8E` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#178 Roc</strong> — `17.anm` · sprays poison</summary>

![Roc](images/gallery/monsters/17.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x67` |
| XP code | `0xA6` |
| Treasure | `0xF2` |
| AC code | `0xD4` |
| Damage code | `0x29` |
| Speed | `0x02` / `0x25` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x11` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#179 Dagger Jaw</strong> — `20.anm` · sprays poison</summary>

![Dagger Jaw](images/gallery/monsters/20.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA5` |
| Treasure | `0x11` |
| AC code | `0xD5` |
| Damage code | `0x6E` |
| Speed | `0x01` / `0x63` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x14` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#180 Armored Dragon</strong> — `23.anm` · breathes gas</summary>

![Armored Dragon](images/gallery/monsters/23.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x67` |
| XP code | `0xA7` |
| Treasure | `0x9F` |
| AC code | `0xDE` |
| Damage code | `0x67` |
| Speed | `0x94` / `0x63` |
| Group attack | breathes gas (chance tier 6) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 2) |
| Picture | `0x17` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#181 Tyrannosaurus</strong> — `26.anm` · sprays poison</summary>

![Tyrannosaurus](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xA6` |
| Treasure | `0x14` |
| AC code | `0x57` |
| Damage code | `0x28` |
| Speed | `0x02` / `0x17` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x1A` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#182 Valiant Knight</strong> — `28.anm` · sprays poison</summary>

![Valiant Knight](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA7` |
| Treasure | `0xD7` |
| AC code | `0xDF` |
| Damage code | `0x64` |
| Speed | `0x05` / `0x65` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x1C` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#183 Endless Knight</strong> — `29.anm` · sprays poison</summary>

![Endless Knight](images/gallery/monsters/29.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA7` |
| Treasure | `0x07` |
| AC code | `0xE4` |
| Damage code | `0x64` |
| Speed | `0x07` / `0x64` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 10 (flee tier 3) |
| Picture | `0x1D` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#184 Archer</strong> — `33.anm` · lightning bolts</summary>

![Archer](images/gallery/monsters/33.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xA7` |
| Treasure | `0xD2` |
| AC code | `0x1E` |
| Damage code | `0x24` |
| Speed | `0x55` / `0x24` |
| Group attack | lightning bolts (chance tier 2) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 2) |
| Picture | `0x21` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#185 Wizard</strong> — `37.anm` · incinerate</summary>

![Wizard](images/gallery/monsters/37.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0xA6` |
| Treasure | `0xD6` |
| AC code | `0x15` |
| Damage code | `0x18` |
| Speed | `0xB0` / `0x25` |
| Group attack | incinerate (chance tier 6) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x25` |
| Magic resist | `0x82` |

</details>

<details><summary><strong>#186 Crypt Fiend</strong> — `49.anm` · fingers of death</summary>

![Crypt Fiend](images/gallery/monsters/49.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0xA7` |
| Treasure | `0x16` |
| AC code | `0xDF` |
| Damage code | `0xE3` |
| Speed | `0xF2` / `0x57` |
| Group attack | fingers of death (chance tier 6) |
| Single attack | loose 1 level |
| Adds friends | 12 (flee tier 3) |
| Picture | `0x31` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#187 Phase Spirit</strong> — `52.anm` · drains magic</summary>

![Phase Spirit](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0xA5` |
| Treasure | `0x15` |
| AC code | `0xE5` |
| Damage code | `0xE3` |
| Speed | `0x23` / `0xE3` |
| Group attack | drains magic (chance tier 5) |
| Single attack | Spell points loose all |
| Adds friends | 20 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0x67` |

</details>

<details><summary><strong>#188 Sorceress</strong> — `58.anm` · incinerate</summary>

![Sorceress](images/gallery/monsters/58.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4E` |
| XP code | `0xA6` |
| Treasure | `0xDE` |
| AC code | `0x11` |
| Damage code | `0x58` |
| Speed | `0xF0` / `0x64` |
| Group attack | incinerate (chance tier 5) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0x3A` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#189 Mystic Clown</strong> — `60.anm` · juggles party</summary>

![Mystic Clown](images/gallery/monsters/60.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0xAB` |
| Treasure | `0xF7` |
| AC code | `0xCF` |
| Damage code | `0x5D` |
| Speed | `0x72` / `0x5F` |
| Group attack | juggles party (chance tier 5) |
| Single attack | Random Effect |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x3C` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#190 Spido Bug</strong> — `01.anm` · sprays poison</summary>

![Spido Bug](images/gallery/monsters/01.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA6` |
| Treasure | `0x00` |
| AC code | `0x15` |
| Damage code | `0xA6` |
| Speed | `0x02` / `0xA3` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x81` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#191 Living Dead</strong> — `47.anm` · fingers of death</summary>

![Living Dead](images/gallery/monsters/47.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x51` |
| XP code | `0xA5` |
| Treasure | `0x0D` |
| AC code | `0xE4` |
| Damage code | `0xE6` |
| Speed | `0x93` / `0x9F` |
| Group attack | fingers of death (chance tier 4) |
| Single attack | Kills |
| Adds friends | 8 (flee tier 3) |
| Picture | `0xAF` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#192 Devil's Mouse</strong> — `04.anm` · sprays poison</summary>

![Devil's Mouse](images/gallery/monsters/04.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xB1` |
| Treasure | `0x12` |
| AC code | `0xDE` |
| Damage code | `0x6B` |
| Speed | `0x02` / `0x5F` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Collapse |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x84` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#193 Fire Elemental</strong> — `09.anm` · breathes fire</summary>

![Fire Elemental](images/gallery/monsters/09.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xB1` |
| Treasure | `0x16` |
| AC code | `0xD9` |
| Damage code | `0xE4` |
| Speed | `0x75` / `0x9D` |
| Group attack | breathes fire (chance tier 3) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x09` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#194 Air Elemental</strong> — `52.anm` · breathes cold</summary>

![Air Elemental](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xB1` |
| Treasure | `0x16` |
| AC code | `0xD9` |
| Damage code | `0x24` |
| Speed | `0x55` / `0x5D` |
| Group attack | breathes cold (chance tier 4) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#195 Mist Rider</strong> — `21.anm` · breathes cold</summary>

![Mist Rider](images/gallery/monsters/21.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x62` |
| XP code | `0xB6` |
| Treasure | `0xD6` |
| AC code | `0xE4` |
| Damage code | `0x9D` |
| Speed | `0x77` / `0xE6` |
| Group attack | breathes cold (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x15` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#196 Magic Serpent</strong> — `24.anm` · breathes gas</summary>

![Magic Serpent](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x87` |
| XP code | `0xB8` |
| Treasure | `0x1F` |
| AC code | `0xE3` |
| Damage code | `0x6B` |
| Speed | `0x71` / `0x66` |
| Group attack | breathes gas (chance tier 5) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x18` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#197 Cron Man Trap</strong> — `27.anm` · explodes</summary>

![Cron Man Trap](images/gallery/monsters/27.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x67` |
| XP code | `0xB6` |
| Treasure | `0x38` |
| AC code | `0x14` |
| Damage code | `0x23` |
| Speed | `0x03` / `0x1D` |
| Group attack | explodes (chance tier 2) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x1B` |
| Magic resist | `0x0B` |

</details>

<details><summary><strong>#198 Dark Knight</strong> — `28.anm` · sprays poison</summary>

![Dark Knight](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x86` |
| XP code | `0xB8` |
| Treasure | `0x12` |
| AC code | `0xE5` |
| Damage code | `0xE3` |
| Speed | `0x09` / `0xE7` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | halves experience level |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x9C` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#199 Sorcerer</strong> — `36.anm` · inferno</summary>

![Sorcerer](images/gallery/monsters/36.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xAE` |
| Treasure | `0xDE` |
| AC code | `0x17` |
| Damage code | `0x5D` |
| Speed | `0xB1` / `0x66` |
| Group attack | inferno (chance tier 6) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 2) |
| Picture | `0x24` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#200 Kensai</strong> — `40.anm` · sprays poison</summary>

![Kensai](images/gallery/monsters/40.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xB2` |
| Treasure | `0xF6` |
| AC code | `0x63` |
| Damage code | `0x1F` |
| Speed | `0x07` / `0x25` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x28` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#201 Jouster</strong> — `44.anm` · sprays poison</summary>

![Jouster](images/gallery/monsters/44.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xB4` |
| Treasure | `0xD7` |
| AC code | `0x64` |
| Damage code | `0x27` |
| Speed | `0x03` / `0x23` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x2C` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#202 Devil's Envoy</strong> — `46.anm` · fireballs</summary>

![Devil's Envoy](images/gallery/monsters/46.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xB5` |
| Treasure | `0x15` |
| AC code | `0xE3` |
| Damage code | `0x64` |
| Speed | `0x54` / `0x5F` |
| Group attack | fireballs (chance tier 3) |
| Single attack | loose 1 level |
| Adds friends | 4 (flee tier 3) |
| Picture | `0xAE` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#203 Ethereal Being</strong> — `52.anm` · sprays poison</summary>

![Ethereal Being](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xB7` |
| Treasure | `0x15` |
| AC code | `0xE6` |
| Damage code | `0xDD` |
| Speed | `0x09` / `0xE9` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | halves experience level |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#204 Death's Agent</strong> — `54.anm` · lightning bolts</summary>

![Death's Agent](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x7B` |
| XP code | `0xB6` |
| Treasure | `0x16` |
| AC code | `0xE3` |
| Damage code | `0xE4` |
| Speed | `0xF8` / `0xDF` |
| Group attack | lightning bolts (chance tier 4) |
| Single attack | Ages (non perm) |
| Adds friends | 4 (flee tier 3) |
| Picture | `0xB6` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#205 Alien Probe</strong> — `59.anm` · incinerate</summary>

![Alien Probe](images/gallery/monsters/59.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xB6` |
| Treasure | `0x00` |
| AC code | `0x5E` |
| Damage code | `0xE4` |
| Speed | `0xF3` / `0x63` |
| Group attack | incinerate (chance tier 6) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x3B` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#206 Element Hydra</strong> — `25.anm` · breathes energy</summary>

![Element Hydra](images/gallery/monsters/25.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x7B` |
| XP code | `0xB6` |
| Treasure | `0x0E` |
| AC code | `0xE3` |
| Damage code | `0xE3` |
| Speed | `0x57` / `0xE4` |
| Group attack | breathes energy (chance tier 3) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x19` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#207 Monster Masher</strong> — `48.anm` · disintegrate</summary>

![Monster Masher](images/gallery/monsters/48.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x84` |
| XP code | `0xB8` |
| Treasure | `0xD6` |
| AC code | `0xE3` |
| Damage code | `0x25` |
| Speed | `0x35` / `0x24` |
| Group attack | disintegrate (chance tier 3) |
| Single attack | Kills |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x30` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#208 Devil King</strong> — `10.anm` · implosion</summary>

![Devil King](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0xB1` |
| XP code | `0xFD` |
| Treasure | `0x1F` |
| AC code | `0xE5` |
| Damage code | `0xF8` |
| Speed | `0xF5` / `0xEA` |
| Group attack | implosion (chance tier 1) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x8A` |
| Magic resist | `0xE3` |

</details>

<details><summary><strong>#209 Titan</strong> — `15.anm` · dancing sword</summary>

![Titan](images/gallery/monsters/15.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x93` |
| XP code | `0xCE` |
| Treasure | `0x1F` |
| AC code | `0xE3` |
| Damage code | `0x6B` |
| Speed | `0xF3` / `0x65` |
| Group attack | dancing sword (chance tier 4) |
| Single attack | Collapse |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x8F` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#210 Ancient Dragon</strong> — `24.anm` · breathes energy</summary>

![Ancient Dragon](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0xB1` |
| XP code | `0xF3` |
| Treasure | `0x1F` |
| AC code | `0xE4` |
| Damage code | `0x73` |
| Speed | `0xF7` / `0x66` |
| Group attack | breathes energy (chance tier 5) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x98` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#211 Reptoid</strong> — `26.anm` · sprays poison</summary>

![Reptoid](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x98` |
| XP code | `0xE0` |
| Treasure | `0x31` |
| AC code | `0xDF` |
| Damage code | `0x64` |
| Speed | `0x09` / `0x63` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x1A` |
| Magic resist | `0x23` |

</details>

<details><summary><strong>#212 Cuisinart</strong> — `28.anm` · frenzies</summary>

![Cuisinart](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xF3` |
| Treasure | `0x5F` |
| AC code | `0xE5` |
| Damage code | `0x38` |
| Speed | `0x0F` / `0x2F` |
| Group attack | frenzies (chance tier 1) |
| Single attack | nothing |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x9C` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#213 Holy Warrior</strong> — `30.anm` · sprays poison</summary>

![Holy Warrior](images/gallery/monsters/30.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xE2` |
| Treasure | `0xDF` |
| AC code | `0xE7` |
| Damage code | `0xE5` |
| Speed | `0x0B` / `0xE7` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x1E` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#214 Elven Archer</strong> — `32.anm` · sprays poison</summary>

![Elven Archer](images/gallery/monsters/32.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xCE` |
| Treasure | `0xDF` |
| AC code | `0x63` |
| Damage code | `0x63` |
| Speed | `0x0D` / `0x68` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x20` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#215 High Priest</strong> — `35.anm` · invokes power</summary>

![High Priest](images/gallery/monsters/35.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xE2` |
| Treasure | `0xDE` |
| AC code | `0x1F` |
| Damage code | `0x5D` |
| Speed | `0x53` / `0x63` |
| Group attack | invokes power (chance tier 3) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x23` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#216 Master Robber</strong> — `38.anm` · vaporizes valuables</summary>

![Master Robber](images/gallery/monsters/38.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xE1` |
| Treasure | `0xDE` |
| AC code | `0x63` |
| Damage code | `0x23` |
| Speed | `0xF7` / `0x26` |
| Group attack | vaporizes valuables (chance tier 5) |
| Single attack | Loose all Valuables |
| Adds friends | 4 (flee tier 3) |
| Picture | `0x26` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#217 Master Ninja</strong> — `40.anm` · sprays poison</summary>

![Master Ninja](images/gallery/monsters/40.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xE1` |
| Treasure | `0x16` |
| AC code | `0x65` |
| Damage code | `0x23` |
| Speed | `0x0B` / `0x2A` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Assassinates |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x28` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#218 Lich Lord</strong> — `46.anm` · implosion</summary>

![Lich Lord](images/gallery/monsters/46.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x93` |
| XP code | `0xE5` |
| Treasure | `0x1F` |
| AC code | `0xE3` |
| Damage code | `0xE4` |
| Speed | `0xF3` / `0x64` |
| Group attack | implosion (chance tier 3) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0xAE` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#219 Time Lord</strong> — `52.anm` · invokes power</summary>

![Time Lord](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x9D` |
| XP code | `0xEE` |
| Treasure | `0x1F` |
| AC code | `0xAA` |
| Damage code | `0xEE` |
| Speed | `0xFB` / `0xF4` |
| Group attack | invokes power (chance tier 3) |
| Single attack | Random Effect |
| Adds friends | 2 (flee tier 3) |
| Picture | `0xB4` |
| Magic resist | `0xE3` |

</details>

<details><summary><strong>#220 Orc God</strong> — `11.anm` · sprays poison</summary>

![Orc God](images/gallery/monsters/11.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0xF1` |
| XP code | `0xEE` |
| Treasure | `0x1F` |
| AC code | `0xE3` |
| Damage code | `0xF3` |
| Speed | `0x03` / `0xE6` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x8B` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#221 Death in a Box</strong> — `59.anm` · disintegrate</summary>

![Death in a Box](images/gallery/monsters/59.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x93` |
| XP code | `0xE8` |
| Treasure | `0x1E` |
| AC code | `0xE3` |
| Damage code | `0x69` |
| Speed | `0xF7` / `0xE5` |
| Group attack | disintegrate (chance tier 5) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x3B` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#222 Mega Troll</strong> — `13.anm` · sprays poison</summary>

![Mega Troll](images/gallery/monsters/13.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x98` |
| XP code | `0xE3` |
| Treasure | `0x1B` |
| AC code | `0xE4` |
| Damage code | `0xF0` |
| Speed | `0x07` / `0xE5` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x8D` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#223 Cat from Hell</strong> — `19.anm` · invokes power</summary>

![Cat from Hell](images/gallery/monsters/19.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x93` |
| XP code | `0xE9` |
| Treasure | `0x3E` |
| AC code | `0xE3` |
| Damage code | `0xE9` |
| Speed | `0x65` / `0xA6` |
| Group attack | invokes power (chance tier 3) |
| Single attack | loose Experience |
| Adds friends | 3 (flee tier 3) |
| Picture | `0x13` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#224 Earth Elementl</strong> — `54.anm` · breathes acid</summary>

![Earth Elementl](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xB1` |
| Treasure | `0x16` |
| AC code | `0xD9` |
| Damage code | `0xA4` |
| Speed | `0x75` / `0x9D` |
| Group attack | breathes acid (chance tier 3) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 0) |
| Picture | `0x36` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#225 Water Elementl</strong> — `14.anm` · breathes cold</summary>

![Water Elementl](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xB1` |
| Treasure | `0x16` |
| AC code | `0xD9` |
| Damage code | `0xA4` |
| Speed | `0x75` / `0xDD` |
| Group attack | breathes cold (chance tier 3) |
| Single attack | nothing |
| Adds friends | 2 (flee tier 3) |
| Picture | `0x0E` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#226 Gnasher</strong> — `55.anm` · sprays poison</summary>

![Gnasher](images/gallery/monsters/55.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x18` |
| XP code | `0x46` |
| Treasure | `0x20` |
| AC code | `0x07` |
| Damage code | `0x49` |
| Speed | `0x01` / `0x15` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 2) |
| Picture | `0x37` |
| Magic resist | `0x02` |

</details>

<details><summary><strong>#227 Chomper</strong> — `55.anm` · frenzies</summary>

![Chomper](images/gallery/monsters/55.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0x4B` |
| Treasure | `0x21` |
| AC code | `0x4E` |
| Damage code | `0x47` |
| Speed | `0x03` / `0x19` |
| Group attack | frenzies (chance tier 2) |
| Single attack | nothing |
| Adds friends | 12 (flee tier 3) |
| Picture | `0x37` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#228 Mutant Fish</strong> — `55.anm` · sprays poison</summary>

![Mutant Fish](images/gallery/monsters/55.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x05` |
| XP code | `0x41` |
| Treasure | `0x20` |
| AC code | `0x05` |
| Damage code | `0x4B` |
| Speed | `0x00` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 14 (flee tier 2) |
| Picture | `0x37` |
| Magic resist | `0x00` |

</details>

<details><summary><strong>#229 Sea Monster</strong> — `55.anm` · gazes</summary>

![Sea Monster](images/gallery/monsters/55.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x83` |
| Treasure | `0x2A` |
| AC code | `0x8F` |
| Damage code | `0x5D` |
| Speed | `0x32` / `0x11` |
| Group attack | gazes (chance tier 2) |
| Single attack | nothing |
| Adds friends | 3 (flee tier 2) |
| Picture | `0xB7` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#230 Aquasaurus</strong> — `55.anm` · sprays poison</summary>

![Aquasaurus](images/gallery/monsters/55.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4F` |
| XP code | `0x88` |
| Treasure | `0x10` |
| AC code | `0x58` |
| Damage code | `0x66` |
| Speed | `0x01` / `0x13` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 40 (flee tier 2) |
| Picture | `0x37` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#231 Cosmic Sludge</strong> — `14.anm` · sprays poison</summary>

![Cosmic Sludge](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x4C` |
| XP code | `0x8A` |
| Treasure | `0x52` |
| AC code | `0x58` |
| Damage code | `0x5D` |
| Speed | `0x02` / `0xD3` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Disease |
| Adds friends | 6 (flee tier 3) |
| Picture | `0x0E` |
| Magic resist | `0x07` |

</details>

<details><summary><strong>#232 Sarakin</strong> — `51.anm` · gazes</summary>

![Sarakin](images/gallery/monsters/51.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x58` |
| XP code | `0xAE` |
| Treasure | `0xDE` |
| AC code | `0x98` |
| Damage code | `0xE3` |
| Speed | `0x41` / `0xE3` |
| Group attack | gazes (chance tier 2) |
| Single attack | Ages (PERM) |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x33` |
| Magic resist | `0x67` |

</details>

<details><summary><strong>#233 The Long One</strong> — `24.anm` · invokes power</summary>

![The Long One](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xC3` |
| Treasure | `0x97` |
| AC code | `0xDD` |
| Damage code | `0xE6` |
| Speed | `0x32` / `0xE4` |
| Group attack | invokes power (chance tier 3) |
| Single attack | Halves all Stats |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x18` |
| Magic resist | `0x33` |

</details>

<details><summary><strong>#234 Spaz Twit</strong> — `28.anm` · disintegrate</summary>

![Spaz Twit](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x31` |
| XP code | `0xAB` |
| Treasure | `0x56` |
| AC code | `0x33` |
| Damage code | `0xE3` |
| Speed | `0x53` / `0xE3` |
| Group attack | disintegrate (chance tier 4) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x1C` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#235 The Snowbeast</strong> — `53.anm` · sprays poison</summary>

![The Snowbeast](images/gallery/monsters/53.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x3B` |
| XP code | `0x82` |
| Treasure | `0x16` |
| AC code | `0x8F` |
| Damage code | `0x18` |
| Speed | `0xF3` / `0x54` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0xB5` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#236 Bozorc the Orc</strong> — `11.anm` · sprays poison</summary>

![Bozorc the Orc](images/gallery/monsters/11.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x53` |
| XP code | `0x93` |
| Treasure | `0xDF` |
| AC code | `0x58` |
| Damage code | `0x63` |
| Speed | `0xF3` / `0x5B` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | loose gold |
| Adds friends | 1 (flee tier 2) |
| Picture | `0x0B` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#237 Brutal Bruno</strong> — `43.anm` · sprays poison</summary>

![Brutal Bruno](images/gallery/monsters/43.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA5` |
| Treasure | `0x72` |
| AC code | `0x5D` |
| Damage code | `0x24` |
| Speed | `0xF5` / `0x23` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x2B` |
| Magic resist | `0x43` |

</details>

<details><summary><strong>#238 Death Spider</strong> — `01.anm` · sprays poison</summary>

![Death Spider](images/gallery/monsters/01.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x48` |
| XP code | `0x89` |
| Treasure | `0x0A` |
| AC code | `0x52` |
| Damage code | `0x96` |
| Speed | `0x53` / `0x56` |
| Group attack | sprays poison (chance tier 3) |
| Single attack | Poison |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x81` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#239 Dread Knight</strong> — `44.anm` · sprays poison</summary>

![Dread Knight](images/gallery/monsters/44.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA7` |
| Treasure | `0x13` |
| AC code | `0xDB` |
| Damage code | `0xE6` |
| Speed | `0xF3` / `0xE4` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x2C` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#240 Baron Wilfrey</strong> — `31.anm` · sprays poison</summary>

![Baron Wilfrey](images/gallery/monsters/31.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x5D` |
| XP code | `0xA8` |
| Treasure | `0x17` |
| AC code | `0x24` |
| Damage code | `0xE5` |
| Speed | `0xF4` / `0xE4` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x1F` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#241 Mist Warrior</strong> — `28.anm` · dancing sword</summary>

![Mist Warrior](images/gallery/monsters/28.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x62` |
| XP code | `0xAF` |
| Treasure | `0x16` |
| AC code | `0xDD` |
| Damage code | `0xE5` |
| Speed | `0xF5` / `0xE4` |
| Group attack | dancing sword (chance tier 4) |
| Single attack | nothing |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x1C` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#242 Queen Beetle</strong> — `02.anm` · breathes gas</summary>

![Queen Beetle](images/gallery/monsters/02.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x62` |
| XP code | `0xB6` |
| Treasure | `0x07` |
| AC code | `0xE4` |
| Damage code | `0xE7` |
| Speed | `0x83` / `0x9D` |
| Group attack | breathes gas (chance tier 3) |
| Single attack | Paralyse |
| Adds friends | 1 (flee tier 0) |
| Picture | `0x02` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#243 Serpent King</strong> — `24.anm` · breathes acid</summary>

![Serpent King](images/gallery/monsters/24.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x67` |
| XP code | `0xB7` |
| Treasure | `0x17` |
| AC code | `0xE5` |
| Damage code | `0xF3` |
| Speed | `0x71` / `0x9E` |
| Group attack | breathes acid (chance tier 4) |
| Single attack | Poison |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x98` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#244 Dragon Lord</strong> — `23.anm` · breathes lightning</summary>

![Dragon Lord](images/gallery/monsters/23.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x61` |
| XP code | `0xB9` |
| Treasure | `0x1F` |
| AC code | `0xA3` |
| Damage code | `0xE4` |
| Speed | `0x75` / `0xD8` |
| Group attack | breathes lightning (chance tier 4) |
| Single attack | Stones |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x17` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#245 Mandagual</strong> — `29.anm` · sprays poison</summary>

![Mandagual](images/gallery/monsters/29.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x49` |
| XP code | `0x89` |
| Treasure | `0x16` |
| AC code | `0x53` |
| Damage code | `0xD8` |
| Speed | `0x03` / `0xD4` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Poison |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x1D` |
| Magic resist | `0x03` |

</details>

<details><summary><strong>#246 Lucky Dog</strong> — `18.anm` · juggles party</summary>

![Lucky Dog](images/gallery/monsters/18.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x46` |
| XP code | `0x84` |
| Treasure | `0x2E` |
| AC code | `0x93` |
| Damage code | `0xDF` |
| Speed | `0x71` / `0xD5` |
| Group attack | juggles party (chance tier 3) |
| Single attack | Random Effect |
| Adds friends | 7 (flee tier 2) |
| Picture | `0x92` |
| Magic resist | `0x63` |

</details>

<details><summary><strong>#247 The Horvath</strong> — `10.anm` · gazes</summary>

![The Horvath](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x67` |
| XP code | `0xB6` |
| Treasure | `0xD7` |
| AC code | `0x64` |
| Damage code | `0xE8` |
| Speed | `0x53` / `0xDB` |
| Group attack | gazes (chance tier 3) |
| Single attack | Stones |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x0A` |
| Magic resist | `0x40` |

</details>

<details><summary><strong>#248 Orb Guardian</strong> — `15.anm` · sprays poison</summary>

![Orb Guardian](images/gallery/monsters/15.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x82` |
| XP code | `0xA7` |
| Treasure | `0x00` |
| AC code | `0xDF` |
| Damage code | `0xE9` |
| Speed | `0x05` / `0xE4` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Spell points loose all |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x0F` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#249 Dawn</strong> — `58.anm` · breathes gas</summary>

![Dawn](images/gallery/monsters/58.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x82` |
| XP code | `0xB3` |
| Treasure | `0x17` |
| AC code | `0x18` |
| Damage code | `0xE6` |
| Speed | `0x43` / `0xE3` |
| Group attack | breathes gas (chance tier 3) |
| Single attack | Assassinates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x3A` |
| Magic resist | `0x40` |

</details>

<details><summary><strong>#250 Mega Dragon</strong> — `26.anm` · breathes energy</summary>

![Mega Dragon](images/gallery/monsters/26.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0xFF` |
| XP code | `0xFF` |
| Treasure | `0x1F` |
| AC code | `0xF8` |
| Damage code | `0xF8` |
| Speed | `0xFF` / `0xF8` |
| Group attack | breathes energy (chance tier 4) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x9A` |
| Magic resist | `0xFF` |

</details>

<details><summary><strong>#251 Shalwend</strong> — `52.anm` · invokes power</summary>

![Shalwend](images/gallery/monsters/52.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x89` |
| XP code | `0xE4` |
| Treasure | `0x1F` |
| AC code | `0xE6` |
| Damage code | `0xA7` |
| Speed | `0x7F` / `0xE5` |
| Group attack | invokes power (chance tier 4) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x34` |
| Magic resist | `0xA3` |

</details>

<details><summary><strong>#252 Pyrannaste</strong> — `09.anm` · breathes fire</summary>

![Pyrannaste](images/gallery/monsters/09.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x8E` |
| XP code | `0xE5` |
| Treasure | `0x1F` |
| AC code | `0xA5` |
| Damage code | `0xE7` |
| Speed | `0xFF` / `0xA4` |
| Group attack | breathes fire (chance tier 4) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x09` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#253 Acwalandar</strong> — `14.anm` · breathes cold</summary>

![Acwalandar](images/gallery/monsters/14.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x93` |
| XP code | `0xE7` |
| Treasure | `0x1F` |
| AC code | `0xE7` |
| Damage code | `0xE9` |
| Speed | `0xFF` / `0xE6` |
| Group attack | breathes cold (chance tier 4) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x8E` |
| Magic resist | `0xC3` |

</details>

<details><summary><strong>#254 Gralkor</strong> — `54.anm` · breathes acid</summary>

![Gralkor](images/gallery/monsters/54.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x90` |
| XP code | `0xE6` |
| Treasure | `0x1F` |
| AC code | `0xE6` |
| Damage code | `0xE7` |
| Speed | `0x99` / `0x25` |
| Group attack | breathes acid (chance tier 4) |
| Single attack | Eradicates |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x36` |
| Magic resist | `0x83` |

</details>

<details><summary><strong>#255 Sheltem</strong> — `10.anm` · sprays poison</summary>

![Sheltem](images/gallery/monsters/10.gif?v=13) *(animation — [Monster-Sprites](Monster-Sprites))*

| Field | Value |
|-------|-------|
| HP code | `0x71` |
| XP code | `0xC4` |
| Treasure | `0x1F` |
| AC code | `0xE5` |
| Damage code | `0xE5` |
| Speed | `0x07` / `0xE3` |
| Group attack | sprays poison (chance tier 0) |
| Single attack | Collapse |
| Adds friends | 1 (flee tier 3) |
| Picture | `0x0A` |
| Magic resist | `0x23` |

</details>
