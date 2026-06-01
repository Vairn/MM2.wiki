# Items catalog

All **256** `items.dat` records (20 bytes each). Use-power bytes map to spells via
[Spells and Item Use](Spells-and-Item-Use); record layout in [items.dat Format](items-dat-Format).

## Item index

| # | Name | Gold | Dmg | Equipped bonus | Use power | Forbidden classes |
|---|------|------|-----|----------------|-----------|-------------------|
| 0 | BLANK | 0 | 0 | — | none | — |
| 1 | Small Club | 1 | 2 | — | none | — |
| 2 | Small Knife | 5 | 3 | — | none | Cleric |
| 3 | Large Club | 4 | 4 | — | none | — |
| 4 | Dagger | 8 | 4 | — | none | Cleric |
| 5 | Large Knife | 10 | 5 | — | none | Cleric |
| 6 | Hand Axe | 10 | 5 | — | none | Cleric, Sorcerer |
| 7 | Cudgel | 15 | 5 | — | none | Sorcerer, Ninja |
| 8 | Spiked Club | 15 | 6 | — | none | Cleric |
| 9 | Bull Whip | 25 | 6 | — | none | Paladin, Archer |
| 10 | Long Dagger | 20 | 6 | — | none | Cleric |
| 11 | Maul | 30 | 6 | — | none | Sorcerer, Ninja |
| 12 | Short Sword | 15 | 6 | — | none | Cleric, Sorcerer, Barbarian |
| 13 | Nunchakas | 30 | 6 | — | none | Paladin, Archer, Cleric (+3) |
| 14 | Mace | 50 | 7 | — | none | Sorcerer, Ninja |
| 15 | Spear | 15 | 7 | — | none | Cleric, Sorcerer |
| 16 | Cutlass | 40 | 7 | — | none | Cleric, Sorcerer, Ninja (+1) |
| 17 | Flail | 100 | 8 | — | none | Sorcerer, Ninja, Barbarian |
| 18 | Sabre | 60 | 8 | — | none | Cleric, Sorcerer, Ninja (+1) |
| 19 | Long Sword | 50 | 8 | — | none | Cleric, Sorcerer, Ninja (+1) |
| 20 | Wakizashi | 60 | 8 | — | none | Paladin, Archer, Cleric (+3) |
| 21 | Scimitar | 80 | 9 | — | none | Cleric, Sorcerer, Ninja (+1) |
| 22 | Battle Axe | 60 | 10 | — | none | Cleric, Sorcerer, Ninja |
| 23 | Broad Sword | 100 | 10 | — | none | Cleric, Sorcerer, Ninja (+1) |
| 24 | Katana | 150 | 10 | — | none | Paladin, Archer, Cleric (+3) |
| 25 | Slumber Club | 100 | 4 | Sleep resist +15 | S1/7 Sleep | — |
| 26 | Power Club | 200 | 6 | Might +3 | none | — |
| 27 | Lucky Knife | 250 | 5 | Luck +10 | none | Cleric |
| 28 | Looter Knife | 400 | 6 | Thievery +15 | none | Cleric |
| 29 | Power Cudgel | 300 | 5 | Might +3 | none | Sorcerer, Ninja |
| 30 | Energy Whip | 500 | 6 | Energy resist +15 | S1/3 Energy Blast | Paladin, Archer |
| 31 | Sonic Whip | 500 | 6 | Max HP +15 | C2/4 Pain | Paladin, Archer |
| 32 | Mighty Whip | 400 | 6 | Might +3 | none | Paladin, Archer |
| 33 | Scorch Maul | 400 | 6 | Fire resist +15 | none | Sorcerer, Ninja |
| 34 | Mauler Mace | 600 | 7 | Might +6 | none | Sorcerer, Ninja |
| 35 | Exacto Spear | 800 | 7 | Accuracy +6 | none | Cleric, Sorcerer |
| 36 | Fiery Spear | 1200 | 7 | Fire resist +15 | S4/3 Fire Ball | Cleric, Sorcerer |
| 37 | Fast Cutlass | 1000 | 7 | Speed +4 | none | Cleric, Sorcerer, Ninja (+1) |
| 38 | Quick Flail | 1200 | 8 | Speed +5 | none | Sorcerer, Ninja, Barbarian |
| 39 | Shock Flail | 1200 | 8 | Elec resist +15 | S2/2 Electric Arrow | Sorcerer, Ninja, Barbarian |
| 40 | Sharp Sabre | 1500 | 8 | Accuracy +5 | none | Cleric, Sorcerer, Ninja (+1) |
| 41 | Ego Scimitar | 2000 | 9 | Personality +12 | none | Cleric, Sorcerer, Ninja (+1) |
| 42 | True Axe | 1800 | 10 | Accuracy +5 | none | Cleric, Sorcerer, Ninja |
| 43 | Blazing Axe | 1500 | 10 | Fire resist +15 | none | Cleric, Sorcerer, Ninja |
| 44 | Electric Axe | 2500 | 10 | Elec resist +15 | S3/4 Lightning Bolt | Cleric, Sorcerer, Ninja |
| 45 | Rapid Katana | 3000 | 10 | Speed +6 | none | Paladin, Archer, Cleric (+3) |
| 46 | Accurate Swd | 4000 | 10 | Accuracy +10 | none | Cleric, Sorcerer, Ninja (+1) |
| 47 | Chance Sword | 4000 | 10 | Luck +15 | none | Cleric, Sorcerer, Ninja (+1) |
| 48 | Speedy Sword | 4000 | 10 | Speed +10 | none | Cleric, Sorcerer, Ninja (+1) |
| 49 | Flash Sword | 4000 | 10 | Energy resist +15 | S3/4 Lightning Bolt | Cleric, Sorcerer, Ninja (+1) |
| 50 | Flaming Swd | 4000 | 10 | Fire resist +15 | S4/3 Fire Ball | Cleric, Sorcerer, Ninja (+1) |
| 51 | Electric Swd | 4000 | 10 | Elec resist +15 | S6/5 Super Shock | Cleric, Sorcerer, Ninja (+1) |
| 52 | Acidic Sword | 4000 | 10 | Acid resist +15 | S3/1 Acid Stream | Cleric, Sorcerer, Ninja (+1) |
| 53 | Cold Blade | 4000 | 10 | Cold resist +15 | S4/1 Cold Beam | Cleric, Sorcerer, Ninja (+1) |
| 54 | Sage Dagger | 20000 | 8 | Intellect +15 | Level +15 | Knight, Paladin, Cleric (+3) |
| 55 | Holy Cudgel | 20000 | 10 | Personality +15 | C9/2 Holy Word | Knight, Archer, Sorcerer (+3) |
| 56 | Divine Mace | 30000 | 14 | Armor Class +10 | C9/1 Divine Intervention | Sorcerer, Ninja |
| 57 | Ice Scimitar | 20000 | 18 | Cold resist +15 | S6/3 Fantastic Freeze | Cleric, Sorcerer, Ninja (+1) |
| 58 | Grand Axe | 20000 | 20 | Might +15 | Might +15 | Cleric, Sorcerer, Ninja |
| 59 | Swift Axe | 20000 | 20 | Speed +15 | Speed +15 | Cleric, Sorcerer, Ninja |
| 60 | Dyno Katana | 20000 | 20 | Elec resist +15 | Level +15 | Paladin, Archer, Cleric (+3) |
| 61 | Force Sword | 30000 | 20 | Might +15 | Might +15 | Cleric, Sorcerer, Ninja (+1) |
| 62 | Magic Sword | 30000 | 20 | Magic resist +15 | Level +15 | Cleric, Sorcerer, Ninja (+1) |
| 63 | Thunder Swd | 30000 | 20 | Might +15 | S3/4 Lightning Bolt | Cleric, Sorcerer, Ninja (+1) |
| 64 | Energy Blade | 30000 | 20 | Energy resist +15 | S6/1 Disintegration | Cleric, Sorcerer, Ninja (+1) |
| 65 | Photon Blade | 50000 | 25 | Might +15 | S9/1 Implosion | Paladin, Archer, Cleric (+4) |
| 66 | Staff | 40 | 8 | — | none | Robber |
| 67 | Sickle | 30 | 8 | — | none | Cleric, Sorcerer, Robber (+1) |
| 68 | Scythe | 50 | 9 | — | none | Cleric, Sorcerer, Robber (+1) |
| 69 | Glaive | 80 | 10 | — | none | Cleric, Sorcerer, Robber (+1) |
| 70 | War Hammer | 120 | 10 | — | none | Sorcerer, Robber, Ninja |
| 71 | Trident | 100 | 11 | — | none | Cleric, Sorcerer, Robber (+1) |
| 72 | Pike | 150 | 12 | — | none | Cleric, Sorcerer, Robber (+1) |
| 73 | Naginata | 300 | 12 | — | none | Paladin, Archer, Cleric (+3) |
| 74 | Bardiche | 200 | 13 | — | none | Cleric, Sorcerer, Robber (+1) |
| 75 | Great Hammer | 300 | 14 | — | none | Sorcerer, Robber, Ninja |
| 76 | Halberd | 250 | 14 | — | none | Cleric, Sorcerer, Robber (+1) |
| 77 | Great Axe | 300 | 15 | — | none | Cleric, Sorcerer, Robber (+1) |
| 78 | Flamberge | 400 | 16 | — | none | Cleric, Sorcerer, Robber (+2) |
| 79 | Wind Staff | 1500 | 8 | Speed +5 | C5/1 Air Encasement | Robber |
| 80 | Tri-Sickle | 2000 | 24 | — | none | Cleric, Sorcerer, Robber (+1) |
| 81 | Ice Sickle | 3000 | 16 | Cold resist +15 | S4/1 Cold Beam | Cleric, Sorcerer, Robber (+1) |
| 82 | Fire Glaive | 3000 | 10 | Fire resist +15 | S4/3 Fire Ball | Cleric, Sorcerer, Robber (+1) |
| 83 | Harsh Hammer | 1500 | 15 | Might +3 | none | Sorcerer, Robber, Ninja |
| 84 | Stone Hammer | 3000 | 18 | Magic resist +15 | none | Sorcerer, Robber, Ninja |
| 85 | Genius Staff | 30000 | 16 | Intellect +10 | Level +15 | Robber, Barbarian |
| 86 | Wizard Staff | 30000 | 16 | Intellect +15 | S7/4 Prismatic Light | Knight, Paladin, Archer (+4) |
| 87 | Soul Scythe | 40000 | 18 | Magic resist +15 | S5/2 Fingers of Death | Cleric, Sorcerer, Robber (+1) |
| 88 | Dark Trident | 50000 | 30 | Armor Class +5 | none | Cleric, Sorcerer, Robber (+1) |
| 89 | Titan's Pike | 50000 | 40 | Might +15 | Might +15 | Cleric, Sorcerer, Robber (+1) |
| 90 | Moon Halberd | 50000 | 30 | Luck +15 | C7/3 Moon Ray | Cleric, Sorcerer, Robber (+1) |
| 91 | Sun Naginata | 40000 | 25 | Armor Class +10 | Level +15 | Paladin, Archer, Cleric (+3) |
| 92 | Blowpipe | 10 | 4 | — | none | Cleric |
| 93 | Sling | 15 | 5 | — | none | Cleric, Sorcerer |
| 94 | Short Bow | 25 | 6 | — | none | Cleric, Sorcerer, Robber (+1) |
| 95 | Crossbow | 50 | 8 | — | none | Cleric, Sorcerer, Barbarian |
| 96 | Long Bow | 100 | 10 | — | none | Cleric, Sorcerer, Robber (+1) |
| 97 | Great Bow | 200 | 12 | — | none | Cleric, Sorcerer, Robber (+2) |
| 98 | Shaman Pipe | 1500 | 4 | Magic resist +10 | Spell Level +1 | Cleric |
| 99 | Cinder Pipe | 2500 | 4 | Fire resist +10 | S4/3 Fire Ball | Cleric |
| 100 | Quiet Sling | 1500 | 5 | Sleep resist +15 | C2/6 Silence | Cleric, Sorcerer |
| 101 | Pirates xBow | 3000 | 8 | Thievery +10 | Accuracy +15 | Cleric, Sorcerer, Barbarian |
| 102 | Burning xBow | 2500 | 8 | Fire resist +10 | C3/5 Lasting Light | Cleric, Sorcerer, Barbarian |
| 103 | Fireball Bow | 4000 | 10 | Fire resist +15 | S4/3 Fire Ball | Cleric, Sorcerer, Robber (+1) |
| 104 | Voltage Bow | 4000 | 10 | Elec resist +10 | S3/4 Lightning Bolt | Cleric, Sorcerer, Robber (+1) |
| 105 | Giant Sling | 20000 | 15 | Max HP +15 | Might +15 | Cleric, Sorcerer |
| 106 | Energy Sling | 15000 | 10 | Energy resist +15 | S1/3 Energy Blast | Cleric, Sorcerer |
| 107 | Death Bow | 40000 | 24 | Luck +15 | Level +15 | Cleric, Sorcerer, Robber (+2) |
| 108 | Star Bow | 34464 | 24 | Energy resist +15 | S9/3 Star Burst | Cleric, Sorcerer, Robber (+2) |
| 109 | Meteor Bow | 34464 | 24 | Armor Class +5 | S8/3 Meteor Shower | Cleric, Sorcerer, Robber (+2) |
| 110 | Ancient Bow | 3392 | 35 | Accuracy +15 | Accuracy +15 | Cleric, Sorcerer, Robber (+2) |
| 111 | Green Key | 100 | 0 | — | none | — |
| 112 | Yellow Key | 200 | 0 | — | none | — |
| 113 | Red Key | 500 | 0 | — | none | — |
| 114 | Black Key | 1000 | 0 | — | none | — |
| 115 | Small Shield | 15 | 1 | — | none | Archer, Sorcerer, Ninja |
| 116 | Large Shield | 60 | 2 | — | none | Archer, Sorcerer, Ninja |
| 117 | Great Shield | 150 | 3 | — | none | Archer, Sorcerer, Ninja |
| 118 | Fire Shield | 2000 | 3 | Fire resist +15 | none | Archer, Sorcerer, Ninja |
| 119 | Electric Shd | 2000 | 3 | Elec resist +15 | none | Archer, Sorcerer, Ninja |
| 120 | Acid Shield | 2000 | 3 | Acid resist +15 | none | Archer, Sorcerer, Ninja |
| 121 | Cold Shield | 2000 | 3 | Cold resist +15 | none | Archer, Sorcerer, Ninja |
| 122 | Silver Shld | 2000 | 3 | Energy resist +15 | none | Archer, Sorcerer, Ninja |
| 123 | Bronze Shld | 2000 | 3 | Max HP +15 | none | Archer, Sorcerer, Ninja |
| 124 | Iron Shield | 2000 | 3 | Sleep resist +15 | none | Archer, Sorcerer, Ninja |
| 125 | Magic Shield | 5000 | 5 | Magic resist +15 | none | Archer, Sorcerer, Ninja |
| 126 | Gold Shield | 10000 | 7 | Luck +15 | none | Archer, Sorcerer, Ninja |
| 127 | Padded Armor | 20 | 2 | — | none | — |
| 128 | Leather Suit | 40 | 3 | — | none | Sorcerer |
| 129 | Scale Armor | 100 | 4 | — | none | Sorcerer |
| 130 | Ring Mail | 200 | 5 | — | none | Sorcerer, Barbarian |
| 131 | Chain Mail | 400 | 6 | — | none | Sorcerer, Ninja, Barbarian |
| 132 | Splint Mail | 600 | 7 | — | none | Archer, Sorcerer, Robber (+2) |
| 133 | Plate Mail | 1000 | 8 | — | none | Archer, Cleric, Sorcerer (+3) |
| 134 | Plate Armor | 2000 | 10 | — | none | Archer, Cleric, Sorcerer (+3) |
| 135 | I Scale Mail | 3000 | 4 | Sleep resist +15 | none | Sorcerer |
| 136 | B Scale Mail | 4000 | 4 | Max HP +15 | none | Sorcerer |
| 137 | S Scale Mail | 5000 | 4 | Energy resist +15 | none | Sorcerer |
| 138 | I Ring Mail | 4000 | 5 | Sleep resist +15 | none | Sorcerer, Barbarian |
| 139 | B Ring Mail | 5000 | 5 | Max HP +15 | none | Sorcerer, Barbarian |
| 140 | S Ring Mail | 6000 | 5 | Energy resist +15 | none | Sorcerer, Barbarian |
| 141 | I Chain Mail | 6000 | 6 | Sleep resist +15 | none | Sorcerer, Ninja, Barbarian |
| 142 | B Chain Mail | 7000 | 6 | Max HP +15 | none | Sorcerer, Ninja, Barbarian |
| 143 | S Chain Mail | 8000 | 6 | Energy resist +15 | none | Sorcerer, Ninja, Barbarian |
| 144 | I Splintmail | 8000 | 7 | Sleep resist +15 | none | Archer, Sorcerer, Robber (+2) |
| 145 | B Splintmail | 9000 | 7 | Max HP +15 | none | Archer, Sorcerer, Robber (+2) |
| 146 | S Splintmail | 10000 | 7 | Energy resist +15 | none | Archer, Sorcerer, Robber (+2) |
| 147 | I Plate Mail | 12000 | 8 | Sleep resist +15 | none | Archer, Cleric, Sorcerer (+3) |
| 148 | B Plate Mail | 13000 | 8 | Max HP +15 | none | Archer, Cleric, Sorcerer (+3) |
| 149 | S Plate Mail | 14000 | 8 | Energy resist +15 | none | Archer, Cleric, Sorcerer (+3) |
| 150 | G Scale Mail | 10000 | 6 | Luck +15 | Level +10 | Sorcerer |
| 151 | G Ring Mail | 20000 | 7 | Luck +15 | Level +10 | Sorcerer, Barbarian |
| 152 | G Chain Mail | 40000 | 8 | Luck +15 | Level +10 | Sorcerer, Ninja, Barbarian |
| 153 | G Splintmail | 60000 | 9 | Luck +15 | Level +12 | Archer, Sorcerer, Robber (+2) |
| 154 | G Plate Mail | 3392 | 12 | Luck +15 | Level +15 | Archer, Cleric, Sorcerer (+3) |
| 155 | Helm | 30 | 2 | — | none | Archer, Sorcerer, Robber (+1) |
| 156 | Iron Helm | 1000 | 2 | Sleep resist +15 | none | Archer, Sorcerer, Robber (+1) |
| 157 | Bronze Helm | 2000 | 2 | Max HP +15 | none | Archer, Sorcerer, Robber (+1) |
| 158 | Silver Helm | 5000 | 3 | Energy resist +15 | none | Archer, Sorcerer, Robber (+1) |
| 159 | Gold Helm | 20000 | 4 | Luck +15 | Level +5 | Archer, Sorcerer, Robber (+1) |
| 160 | Magic Herbs | 50 | 0 | — | C1/4 First Aid | — |
| 161 | Torch | 1 | 0 | — | S1/5 Light | — |
| 162 | Lantern | 20 | 0 | — | S1/5 Light | — |
| 163 | Thief's Pick | 200 | 0 | Thievery +15 | none | Knight, Paladin, Archer (+3) |
| 164 | Rope'n'Hooks | 10 | 0 | — | S2/4 Jump | — |
| 165 | Wakeup Horn | 50 | 0 | — | S1/1 Awaken | — |
| 166 | Compass | 200 | 0 | — | S1/6 Location | — |
| 167 | Sextant | 500 | 0 | — | S1/6 Location | — |
| 168 | Force Potion | 100 | 0 | — | Might +10 | — |
| 169 | Skill Potion | 500 | 0 | — | Level +5 | — |
| 170 | MaxHP Potion | 4000 | 0 | — | Max HP +2 | — |
| 171 | Holy Charm | 200 | 0 | — | C1/7 Turn Undead | — |
| 172 | Herbal Patch | 400 | 0 | — | C2/1 Cure Wounds | — |
| 173 | Hero Medal | 800 | 0 | Personality +4 | C2/2 Heroism | — |
| 174 | Silent Horn | 800 | 0 | Max HP +10 | C2/6 Silence | — |
| 175 | Magic Meal | 1000 | 0 | — | C3/2 Create Food | — |
| 176 | Antidote Ale | 1000 | 0 | — | C3/3 Cure Poison | — |
| 177 | Super Flare | 1000 | 0 | — | C3/5 Lasting Light | — |
| 178 | Dove's Blood | 2000 | 0 | — | C4/3 Cure Disease | — |
| 179 | Ray Gun | 400 | 0 | Accuracy +5 | S1/3 Energy Blast | — |
| 180 | Magic Charm | 800 | 0 | Magic resist +10 | S2/7 Protection from Magic | — |
| 181 | Witch Broom | 1000 | 0 | — | S3/2 Fly | — |
| 182 | Invisocloak | 2000 | 0 | Armor Class +6 | S3/3 Invisibility | — |
| 183 | Storm Wand | 2000 | 0 | Elec resist +10 | S3/4 Lightning Bolt | — |
| 184 | Lava Grenade | 2000 | 0 | — | S4/3 Fire Ball | — |
| 185 | Hourglass | 2000 | 0 | — | S4/6 Time Distortion | — |
| 186 | Instant Keep | 5000 | 0 | — | S5/4 Shelter | — |
| 187 | Teleport Orb | 5000 | 0 | — | S5/5 Teleport | — |
| 188 | Skeleton Key | 800 | 0 | Thievery +10 | none | Knight, Paladin, Archer (+3) |
| 189 | Defense Ring | 4000 | 0 | Armor Class +2 | S4/5 Shield | — |
| 190 | Mgt Gauntlet | 4000 | 0 | Might +6 | Might +10 | Sorcerer, Ninja |
| 191 | Acy Gauntlet | 4000 | 0 | Accuracy +6 | Accuracy +10 | Sorcerer |
| 192 | Stealth Cape | 4000 | 0 | Thievery +10 | Speed +15 | Knight, Paladin, Archer (+3) |
| 193 | Admit 8 Pass | 200 | 0 | — | none | — |
| 194 | Speed Boots | 15000 | 0 | Speed +15 | C5/3 Frenzy | — |
| 195 | Cureall Wand | 15000 | 0 | Max HP +15 | C5/5 Remove Condition | — |
| 196 | Moon Rock | 12000 | 0 | — | C7/3 Moon Ray | — |
| 197 | Ruby Ankh | 30000 | 0 | Luck +10 | C7/4 Raise Dead | — |
| 198 | Disruptor | 20000 | 0 | Energy resist +15 | S5/1 Disrupt | — |
| 199 | Lich Hand | 10000 | 0 | — | S5/2 Fingers of Death | Paladin, Archer, Cleric (+2) |
| 200 | Phaser | 20000 | 0 | Accuracy +5 | S6/1 Disintegration | — |
| 201 | Freeze Wand | 25000 | 0 | Cold resist +15 | S6/3 Fantastic Freeze | — |
| 202 | Energizer | 10000 | 0 | — | S6/4 Recharge Item | — |
| 203 | Magic Mirror | 30000 | 0 | — | S7/2 Duplication | — |
| 204 | Elven Cloak | 15000 | 0 | Armor Class +5 | S3/3 Invisibility | Knight, Paladin, Cleric (+3) |
| 205 | Elven Boots | 10000 | 0 | Speed +5 | none | Knight, Paladin, Cleric (+3) |
| 206 | Sage Robe | 25000 | 0 | Intellect +6 | Level +10 | Knight, Paladin, Archer (+4) |
| 207 | Enchanted Id | 25000 | 0 | Personality +15 | Level +15 | — |
| 208 | Green Ticket | 10 | 0 | — | none | — |
| 209 | Yellow Tickt | 50 | 0 | — | none | — |
| 210 | Red Ticket | 250 | 0 | — | none | — |
| 211 | Black Ticket | 1000 | 0 | — | none | — |
| 212 | Fe Farthing | 10 | 0 | — | none | — |
| 213 | Castle Key | 200 | 0 | Thievery +5 | none | Knight, Paladin, Archer (+3) |
| 214 | Mark's Keys | 1 | 0 | — | none | — |
| 215 | Dog Whistle | 50 | 0 | Luck +1 | S4/4 Guard Dog | — |
| 216 | Web Caster | 100 | 0 | — | S3/5 Web | — |
| 217 | Monster Tome | 2000 | 0 | — | S2/3 Identify Monster | — |
| 218 | Cupie Doll | 1 | 0 | — | none | — |
| 219 | Water Talon | 50000 | 0 | — | C6/4 Water Encasement | — |
| 220 | Air Talon | 50000 | 0 | — | C5/1 Air Encasement | — |
| 221 | Fire Talon | 50000 | 0 | — | C8/1 Fire Encasement | — |
| 222 | Earth Talon | 50000 | 0 | — | C7/1 Earth Encasement | — |
| 223 | Element Orb | 34464 | 0 | — | S9/3 Star Burst | — |
| 224 | Gold Goblet | 250 | 0 | — | none | — |
| 225 | +7 Loincloth | 5000 | 0 | Personality +10 | none | — |
| 226 | Valor Sword | 10000 | 0 | — | none | — |
| 227 | Honor Sword | 5000 | 0 | — | none | — |
| 228 | Noble Sword | 5000 | 0 | — | none | — |
| 229 | Corak's Soul | 1 | 0 | — | none | — |
| 230 | Emerald Ring | 1000 | 0 | Armor Class +15 | none | — |
| 231 | Water Disc | 10000 | 0 | — | C6/5 Water Transmutation | — |
| 232 | Air Disc | 10000 | 0 | — | C4/2 Air Transmutation | — |
| 233 | Fire Disc | 10000 | 0 | — | C8/2 Fire Transmutation | — |
| 234 | Earth Disc | 10000 | 0 | — | C6/1 Earth Transmutation | — |
| 235 | Sapphire Pin | 10000 | 0 | Luck +15 | none | Knight, Paladin, Archer (+4) |
| 236 | Amethyst Box | 10000 | 0 | Luck +15 | none | Knight, Paladin, Archer (+4) |
| 237 | Coral Broach | 10000 | 0 | Might +15 | none | Knight, Paladin, Archer (+4) |
| 238 | Lapis Scarab | 10000 | 0 | Might +15 | none | Knight, Paladin, Archer (+4) |
| 239 | Amber Skull | 10000 | 0 | Intellect +15 | none | Knight, Paladin, Archer (+4) |
| 240 | Quartz Skull | 10000 | 0 | Intellect +15 | none | Knight, Paladin, Archer (+4) |
| 241 | Agate Grail | 10000 | 0 | Personality +15 | none | Knight, Archer, Cleric (+4) |
| 242 | Opal Pendant | 10000 | 0 | Might +15 | none | Knight, Archer, Cleric (+4) |
| 243 | Crystal Vial | 10000 | 0 | Speed +15 | none | Knight, Paladin, Archer (+4) |
| 244 | Ruby Amulet | 10000 | 0 | Luck +15 | none | Knight, Paladin, Archer (+4) |
| 245 | Ivory Cameo | 10000 | 0 | Might +15 | none | Paladin, Archer, Cleric (+4) |
| 246 | Ruby Tiara | 10000 | 0 | Accuracy +15 | none | Paladin, Archer, Cleric (+4) |
| 247 | Onyx Effigy | 10000 | 0 | Personality +15 | none | Knight, Paladin, Archer (+4) |
| 248 | Pearl Choker | 10000 | 0 | Personality +15 | none | Knight, Paladin, Archer (+4) |
| 249 | Topaz Shard | 10000 | 0 | Accuracy +15 | none | Knight, Paladin, Cleric (+4) |
| 250 | Sun Crown | 10000 | 0 | Intellect +15 | none | Knight, Paladin, Cleric (+4) |
| 251 | J-26 Fluxer | 1 | 0 | — | none | — |
| 252 | M-27 Radicon | 1 | 0 | — | none | — |
| 253 | A-1 Todilor | 1 | 0 | — | none | — |
| 254 | N-19 Capitor | 1 | 0 | — | none | — |
| 255 | Useless Item | 1 | 0 | — | none | — |

## Per-item detail

<details><summary><strong>#0 BLANK</strong> — 0 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 0 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#1 Small Club</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 2 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#2 Small Knife</strong> — 5 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5 |
| Damage | 3 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#3 Large Club</strong> — 4 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4 |
| Damage | 4 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#4 Dagger</strong> — 8 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 8 |
| Damage | 4 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#5 Large Knife</strong> — 10 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 5 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#6 Hand Axe</strong> — 10 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 5 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#7 Cudgel</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 5 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#8 Spiked Club</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#9 Bull Whip</strong> — 25 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 25 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Paladin, Archer |

</details>

<details><summary><strong>#10 Long Dagger</strong> — 20 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 20 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#11 Maul</strong> — 30 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 30 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#12 Short Sword</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja |
| Forbidden | Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#13 Nunchakas</strong> — 30 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 30 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#14 Mace</strong> — 50 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 7 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#15 Spear</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 7 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#16 Cutlass</strong> — 40 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 40 |
| Damage | 7 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#17 Flail</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#18 Sabre</strong> — 60 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 60 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#19 Long Sword</strong> — 50 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#20 Wakizashi</strong> — 60 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 60 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#21 Scimitar</strong> — 80 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 80 |
| Damage | 9 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#22 Battle Axe</strong> — 60 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 60 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#23 Broad Sword</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#24 Katana</strong> — 150 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 150 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#25 Slumber Club</strong> — 100 gp · S1/7 Sleep</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 4 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | S1/7 Sleep (`0x87`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#26 Power Club</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 6 |
| Equipped bonus | Might +3 (`0x03`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#27 Lucky Knife</strong> — 250 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 250 |
| Damage | 5 |
| Equipped bonus | Luck +10 (`0x5A`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#28 Looter Knife</strong> — 400 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 6 |
| Equipped bonus | Thievery +15 (`0xEF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#29 Power Cudgel</strong> — 300 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 300 |
| Damage | 5 |
| Equipped bonus | Might +3 (`0x03`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#30 Energy Whip</strong> — 500 gp · S1/3 Energy Blast</summary>

| Field | Value |
|-------|-------|
| Gold | 500 |
| Damage | 6 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S1/3 Energy Blast (`0x83`) |
| Usable by | Knight, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Paladin, Archer |

</details>

<details><summary><strong>#31 Sonic Whip</strong> — 500 gp · C2/4 Pain</summary>

| Field | Value |
|-------|-------|
| Gold | 500 |
| Damage | 6 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | C2/4 Pain (`0xBB`) |
| Usable by | Knight, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Paladin, Archer |

</details>

<details><summary><strong>#32 Mighty Whip</strong> — 400 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 6 |
| Equipped bonus | Might +3 (`0x03`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Paladin, Archer |

</details>

<details><summary><strong>#33 Scorch Maul</strong> — 400 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 6 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#34 Mauler Mace</strong> — 600 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 600 |
| Damage | 7 |
| Equipped bonus | Might +6 (`0x06`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#35 Exacto Spear</strong> — 800 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 800 |
| Damage | 7 |
| Equipped bonus | Accuracy +6 (`0x46`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#36 Fiery Spear</strong> — 1200 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 1200 |
| Damage | 7 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#37 Fast Cutlass</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 7 |
| Equipped bonus | Speed +4 (`0x34`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#38 Quick Flail</strong> — 1200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1200 |
| Damage | 8 |
| Equipped bonus | Speed +5 (`0x35`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#39 Shock Flail</strong> — 1200 gp · S2/2 Electric Arrow</summary>

| Field | Value |
|-------|-------|
| Gold | 1200 |
| Damage | 8 |
| Equipped bonus | Elec resist +15 (`0x8F`) |
| Use power | S2/2 Electric Arrow (`0x89`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#40 Sharp Sabre</strong> — 1500 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 8 |
| Equipped bonus | Accuracy +5 (`0x45`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#41 Ego Scimitar</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 9 |
| Equipped bonus | Personality +12 (`0x2C`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#42 True Axe</strong> — 1800 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1800 |
| Damage | 10 |
| Equipped bonus | Accuracy +5 (`0x45`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#43 Blazing Axe</strong> — 1500 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 10 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#44 Electric Axe</strong> — 2500 gp · S3/4 Lightning Bolt</summary>

| Field | Value |
|-------|-------|
| Gold | 2500 |
| Damage | 10 |
| Equipped bonus | Elec resist +15 (`0x8F`) |
| Use power | S3/4 Lightning Bolt (`0x92`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#45 Rapid Katana</strong> — 3000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 10 |
| Equipped bonus | Speed +6 (`0x36`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#46 Accurate Swd</strong> — 4000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Accuracy +10 (`0x4A`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#47 Chance Sword</strong> — 4000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#48 Speedy Sword</strong> — 4000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Speed +10 (`0x3A`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#49 Flash Sword</strong> — 4000 gp · S3/4 Lightning Bolt</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S3/4 Lightning Bolt (`0x92`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#50 Flaming Swd</strong> — 4000 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#51 Electric Swd</strong> — 4000 gp · S6/5 Super Shock</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Elec resist +15 (`0x8F`) |
| Use power | S6/5 Super Shock (`0xA4`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#52 Acidic Sword</strong> — 4000 gp · S3/1 Acid Stream</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Acid resist +15 (`0xDF`) |
| Use power | S3/1 Acid Stream (`0x8F`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#53 Cold Blade</strong> — 4000 gp · S4/1 Cold Beam</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Cold resist +15 (`0x9F`) |
| Use power | S4/1 Cold Beam (`0x95`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#54 Sage Dagger</strong> — 20000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 8 |
| Equipped bonus | Intellect +15 (`0x1F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Archer, Sorcerer |
| Forbidden | Knight, Paladin, Cleric, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#55 Holy Cudgel</strong> — 20000 gp · C9/2 Holy Word</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 10 |
| Equipped bonus | Personality +15 (`0x2F`) |
| Use power | C9/2 Holy Word (`0xDE`) |
| Usable by | Paladin, Cleric |
| Forbidden | Knight, Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#56 Divine Mace</strong> — 30000 gp · C9/1 Divine Intervention</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 14 |
| Equipped bonus | Armor Class +10 (`0xFA`) |
| Use power | C9/1 Divine Intervention (`0xDD`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#57 Ice Scimitar</strong> — 20000 gp · S6/3 Fantastic Freeze</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 18 |
| Equipped bonus | Cold resist +15 (`0x9F`) |
| Use power | S6/3 Fantastic Freeze (`0xA2`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#58 Grand Axe</strong> — 20000 gp · Might +15</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 20 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | Might +15 (`0x1F`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#59 Swift Axe</strong> — 20000 gp · Speed +15</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 20 |
| Equipped bonus | Speed +15 (`0x3F`) |
| Use power | Speed +15 (`0x2F`) |
| Usable by | Knight, Paladin, Archer, Robber, Barbarian |
| Forbidden | Cleric, Sorcerer, Ninja |

</details>

<details><summary><strong>#60 Dyno Katana</strong> — 20000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 20 |
| Equipped bonus | Elec resist +15 (`0x8F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#61 Force Sword</strong> — 30000 gp · Might +15</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 20 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | Might +15 (`0x1F`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#62 Magic Sword</strong> — 30000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 20 |
| Equipped bonus | Magic resist +15 (`0x6F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#63 Thunder Swd</strong> — 30000 gp · S3/4 Lightning Bolt</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 20 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | S3/4 Lightning Bolt (`0x92`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#64 Energy Blade</strong> — 30000 gp · S6/1 Disintegration</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 20 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S6/1 Disintegration (`0xA0`) |
| Usable by | Knight, Paladin, Archer, Robber |
| Forbidden | Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#65 Photon Blade</strong> — 50000 gp · S9/1 Implosion</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 25 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | S9/1 Implosion (`0xAD`) |
| Usable by | Knight |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#66 Staff</strong> — 40 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 40 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Ninja, Barbarian |
| Forbidden | Robber |

</details>

<details><summary><strong>#67 Sickle</strong> — 30 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 30 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#68 Scythe</strong> — 50 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 9 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#69 Glaive</strong> — 80 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 80 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#70 War Hammer</strong> — 120 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 120 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Barbarian |
| Forbidden | Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#71 Trident</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 11 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#72 Pike</strong> — 150 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 150 |
| Damage | 12 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#73 Naginata</strong> — 300 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 300 |
| Damage | 12 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#74 Bardiche</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 13 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#75 Great Hammer</strong> — 300 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 300 |
| Damage | 14 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Barbarian |
| Forbidden | Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#76 Halberd</strong> — 250 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 250 |
| Damage | 14 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#77 Great Axe</strong> — 300 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 300 |
| Damage | 15 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#78 Flamberge</strong> — 400 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 16 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#79 Wind Staff</strong> — 1500 gp · C5/1 Air Encasement</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 8 |
| Equipped bonus | Speed +5 (`0x35`) |
| Use power | C5/1 Air Encasement (`0xCB`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Ninja, Barbarian |
| Forbidden | Robber |

</details>

<details><summary><strong>#80 Tri-Sickle</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 24 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#81 Ice Sickle</strong> — 3000 gp · S4/1 Cold Beam</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 16 |
| Equipped bonus | Cold resist +15 (`0x9F`) |
| Use power | S4/1 Cold Beam (`0x95`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#82 Fire Glaive</strong> — 3000 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 10 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#83 Harsh Hammer</strong> — 1500 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 15 |
| Equipped bonus | Might +3 (`0x03`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Barbarian |
| Forbidden | Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#84 Stone Hammer</strong> — 3000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 18 |
| Equipped bonus | Magic resist +15 (`0x6F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Barbarian |
| Forbidden | Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#85 Genius Staff</strong> — 30000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 16 |
| Equipped bonus | Intellect +10 (`0x1A`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Ninja |
| Forbidden | Robber, Barbarian |

</details>

<details><summary><strong>#86 Wizard Staff</strong> — 30000 gp · S7/4 Prismatic Light</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 16 |
| Equipped bonus | Intellect +15 (`0x1F`) |
| Use power | S7/4 Prismatic Light (`0xA8`) |
| Usable by | Sorcerer |
| Forbidden | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#87 Soul Scythe</strong> — 40000 gp · S5/2 Fingers of Death</summary>

| Field | Value |
|-------|-------|
| Gold | 40000 |
| Damage | 18 |
| Equipped bonus | Magic resist +15 (`0x6F`) |
| Use power | S5/2 Fingers of Death (`0x9C`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#88 Dark Trident</strong> — 50000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 30 |
| Equipped bonus | Armor Class +5 (`0xF5`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#89 Titan's Pike</strong> — 50000 gp · Might +15</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 40 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | Might +15 (`0x1F`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#90 Moon Halberd</strong> — 50000 gp · C7/3 Moon Ray</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 30 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | C7/3 Moon Ray (`0xD7`) |
| Usable by | Knight, Paladin, Archer, Barbarian |
| Forbidden | Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#91 Sun Naginata</strong> — 40000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 40000 |
| Damage | 25 |
| Equipped bonus | Armor Class +10 (`0xFA`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Ninja |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#92 Blowpipe</strong> — 10 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 4 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#93 Sling</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 5 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#94 Short Bow</strong> — 25 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 25 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Ninja |
| Forbidden | Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#95 Crossbow</strong> — 50 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja |
| Forbidden | Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#96 Long Bow</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Ninja |
| Forbidden | Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#97 Great Bow</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 12 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#98 Shaman Pipe</strong> — 1500 gp · Spell Level +1</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 4 |
| Equipped bonus | Magic resist +10 (`0x6A`) |
| Use power | Spell Level +1 (`0x61`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#99 Cinder Pipe</strong> — 2500 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 2500 |
| Damage | 4 |
| Equipped bonus | Fire resist +10 (`0x7A`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | Cleric |

</details>

<details><summary><strong>#100 Quiet Sling</strong> — 1500 gp · C2/6 Silence</summary>

| Field | Value |
|-------|-------|
| Gold | 1500 |
| Damage | 5 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | C2/6 Silence (`0xBD`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#101 Pirates xBow</strong> — 3000 gp · Accuracy +15</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 8 |
| Equipped bonus | Thievery +10 (`0xEA`) |
| Use power | Accuracy +15 (`0x3F`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja |
| Forbidden | Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#102 Burning xBow</strong> — 2500 gp · C3/5 Lasting Light</summary>

| Field | Value |
|-------|-------|
| Gold | 2500 |
| Damage | 8 |
| Equipped bonus | Fire resist +10 (`0x7A`) |
| Use power | C3/5 Lasting Light (`0xC3`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja |
| Forbidden | Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#103 Fireball Bow</strong> — 4000 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Ninja |
| Forbidden | Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#104 Voltage Bow</strong> — 4000 gp · S3/4 Lightning Bolt</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 10 |
| Equipped bonus | Elec resist +10 (`0x8A`) |
| Use power | S3/4 Lightning Bolt (`0x92`) |
| Usable by | Knight, Paladin, Archer, Ninja |
| Forbidden | Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#105 Giant Sling</strong> — 20000 gp · Might +15</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 15 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | Might +15 (`0x1F`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#106 Energy Sling</strong> — 15000 gp · S1/3 Energy Blast</summary>

| Field | Value |
|-------|-------|
| Gold | 15000 |
| Damage | 10 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S1/3 Energy Blast (`0x83`) |
| Usable by | Knight, Paladin, Archer, Robber, Ninja, Barbarian |
| Forbidden | Cleric, Sorcerer |

</details>

<details><summary><strong>#107 Death Bow</strong> — 40000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 40000 |
| Damage | 24 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#108 Star Bow</strong> — 34464 gp · S9/3 Star Burst</summary>

| Field | Value |
|-------|-------|
| Gold | 34464 |
| Damage | 24 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S9/3 Star Burst (`0xAF`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#109 Meteor Bow</strong> — 34464 gp · S8/3 Meteor Shower</summary>

| Field | Value |
|-------|-------|
| Gold | 34464 |
| Damage | 24 |
| Equipped bonus | Armor Class +5 (`0xF5`) |
| Use power | S8/3 Meteor Shower (`0xAB`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#110 Ancient Bow</strong> — 3392 gp · Accuracy +15</summary>

| Field | Value |
|-------|-------|
| Gold | 3392 |
| Damage | 35 |
| Equipped bonus | Accuracy +15 (`0x4F`) |
| Use power | Accuracy +15 (`0x3F`) |
| Usable by | Knight, Paladin, Archer |
| Forbidden | Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#111 Green Key</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#112 Yellow Key</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#113 Red Key</strong> — 500 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 500 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#114 Black Key</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#115 Small Shield</strong> — 15 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 15 |
| Damage | 1 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#116 Large Shield</strong> — 60 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 60 |
| Damage | 2 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#117 Great Shield</strong> — 150 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 150 |
| Damage | 3 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#118 Fire Shield</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Fire resist +15 (`0x7F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#119 Electric Shd</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Elec resist +15 (`0x8F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#120 Acid Shield</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Acid resist +15 (`0xDF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#121 Cold Shield</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Cold resist +15 (`0x9F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#122 Silver Shld</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#123 Bronze Shld</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#124 Iron Shield</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 3 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#125 Magic Shield</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 5 |
| Equipped bonus | Magic resist +15 (`0x6F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#126 Gold Shield</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 7 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Robber, Barbarian |
| Forbidden | Archer, Sorcerer, Ninja |

</details>

<details><summary><strong>#127 Padded Armor</strong> — 20 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 20 |
| Damage | 2 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#128 Leather Suit</strong> — 40 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 40 |
| Damage | 3 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#129 Scale Armor</strong> — 100 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 4 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#130 Ring Mail</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 5 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja |
| Forbidden | Sorcerer, Barbarian |

</details>

<details><summary><strong>#131 Chain Mail</strong> — 400 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 6 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#132 Splint Mail</strong> — 600 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 600 |
| Damage | 7 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric |
| Forbidden | Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#133 Plate Mail</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 8 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#134 Plate Armor</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 10 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#135 I Scale Mail</strong> — 3000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 3000 |
| Damage | 4 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#136 B Scale Mail</strong> — 4000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 4 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#137 S Scale Mail</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 4 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#138 I Ring Mail</strong> — 4000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 5 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja |
| Forbidden | Sorcerer, Barbarian |

</details>

<details><summary><strong>#139 B Ring Mail</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 5 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja |
| Forbidden | Sorcerer, Barbarian |

</details>

<details><summary><strong>#140 S Ring Mail</strong> — 6000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 6000 |
| Damage | 5 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja |
| Forbidden | Sorcerer, Barbarian |

</details>

<details><summary><strong>#141 I Chain Mail</strong> — 6000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 6000 |
| Damage | 6 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#142 B Chain Mail</strong> — 7000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 7000 |
| Damage | 6 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#143 S Chain Mail</strong> — 8000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 8000 |
| Damage | 6 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#144 I Splintmail</strong> — 8000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 8000 |
| Damage | 7 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric |
| Forbidden | Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#145 B Splintmail</strong> — 9000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 9000 |
| Damage | 7 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric |
| Forbidden | Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#146 S Splintmail</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 7 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric |
| Forbidden | Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#147 I Plate Mail</strong> — 12000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 12000 |
| Damage | 8 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#148 B Plate Mail</strong> — 13000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 13000 |
| Damage | 8 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#149 S Plate Mail</strong> — 14000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 14000 |
| Damage | 8 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#150 G Scale Mail</strong> — 10000 gp · Level +10</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 6 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +10 (`0x5A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#151 G Ring Mail</strong> — 20000 gp · Level +10</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 7 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +10 (`0x5A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja |
| Forbidden | Sorcerer, Barbarian |

</details>

<details><summary><strong>#152 G Chain Mail</strong> — 40000 gp · Level +10</summary>

| Field | Value |
|-------|-------|
| Gold | 40000 |
| Damage | 8 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +10 (`0x5A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber |
| Forbidden | Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#153 G Splintmail</strong> — 60000 gp · Level +12</summary>

| Field | Value |
|-------|-------|
| Gold | 60000 |
| Damage | 9 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +12 (`0x5C`) |
| Usable by | Knight, Paladin, Cleric |
| Forbidden | Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#154 G Plate Mail</strong> — 3392 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 3392 |
| Damage | 12 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Paladin |
| Forbidden | Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#155 Helm</strong> — 30 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 30 |
| Damage | 2 |
| Equipped bonus | — (`0x00`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Barbarian |
| Forbidden | Archer, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#156 Iron Helm</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 2 |
| Equipped bonus | Sleep resist +15 (`0xBF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Barbarian |
| Forbidden | Archer, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#157 Bronze Helm</strong> — 2000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 2 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Barbarian |
| Forbidden | Archer, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#158 Silver Helm</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 3 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Cleric, Barbarian |
| Forbidden | Archer, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#159 Gold Helm</strong> — 20000 gp · Level +5</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 4 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | Level +5 (`0x55`) |
| Usable by | Knight, Paladin, Cleric, Barbarian |
| Forbidden | Archer, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#160 Magic Herbs</strong> — 50 gp · C1/4 First Aid</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C1/4 First Aid (`0xB4`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#161 Torch</strong> — 1 gp · S1/5 Light</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S1/5 Light (`0x85`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#162 Lantern</strong> — 20 gp · S1/5 Light</summary>

| Field | Value |
|-------|-------|
| Gold | 20 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S1/5 Light (`0x85`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#163 Thief's Pick</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | Thievery +15 (`0xEF`) |
| Use power | none (`0x00`) |
| Usable by | Robber, Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#164 Rope'n'Hooks</strong> — 10 gp · S2/4 Jump</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S2/4 Jump (`0x8B`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#165 Wakeup Horn</strong> — 50 gp · S1/1 Awaken</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S1/1 Awaken (`0x81`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#166 Compass</strong> — 200 gp · S1/6 Location</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S1/6 Location (`0x86`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#167 Sextant</strong> — 500 gp · S1/6 Location</summary>

| Field | Value |
|-------|-------|
| Gold | 500 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S1/6 Location (`0x86`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#168 Force Potion</strong> — 100 gp · Might +10</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | Might +10 (`0x1A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#169 Skill Potion</strong> — 500 gp · Level +5</summary>

| Field | Value |
|-------|-------|
| Gold | 500 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | Level +5 (`0x55`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#170 MaxHP Potion</strong> — 4000 gp · Max HP +2</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | Max HP +2 (`0x02`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#171 Holy Charm</strong> — 200 gp · C1/7 Turn Undead</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C1/7 Turn Undead (`0xB7`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#172 Herbal Patch</strong> — 400 gp · C2/1 Cure Wounds</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C2/1 Cure Wounds (`0xB8`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#173 Hero Medal</strong> — 800 gp · C2/2 Heroism</summary>

| Field | Value |
|-------|-------|
| Gold | 800 |
| Damage | 0 |
| Equipped bonus | Personality +4 (`0x24`) |
| Use power | C2/2 Heroism (`0xB9`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#174 Silent Horn</strong> — 800 gp · C2/6 Silence</summary>

| Field | Value |
|-------|-------|
| Gold | 800 |
| Damage | 0 |
| Equipped bonus | Max HP +10 (`0xCA`) |
| Use power | C2/6 Silence (`0xBD`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#175 Magic Meal</strong> — 1000 gp · C3/2 Create Food</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C3/2 Create Food (`0xC0`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#176 Antidote Ale</strong> — 1000 gp · C3/3 Cure Poison</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C3/3 Cure Poison (`0xC1`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#177 Super Flare</strong> — 1000 gp · C3/5 Lasting Light</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C3/5 Lasting Light (`0xC3`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#178 Dove's Blood</strong> — 2000 gp · C4/3 Cure Disease</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C4/3 Cure Disease (`0xC7`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#179 Ray Gun</strong> — 400 gp · S1/3 Energy Blast</summary>

| Field | Value |
|-------|-------|
| Gold | 400 |
| Damage | 0 |
| Equipped bonus | Accuracy +5 (`0x45`) |
| Use power | S1/3 Energy Blast (`0x83`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#180 Magic Charm</strong> — 800 gp · S2/7 Protection from Magic</summary>

| Field | Value |
|-------|-------|
| Gold | 800 |
| Damage | 0 |
| Equipped bonus | Magic resist +10 (`0x6A`) |
| Use power | S2/7 Protection from Magic (`0x8E`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#181 Witch Broom</strong> — 1000 gp · S3/2 Fly</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S3/2 Fly (`0x90`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#182 Invisocloak</strong> — 2000 gp · S3/3 Invisibility</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | Armor Class +6 (`0xF6`) |
| Use power | S3/3 Invisibility (`0x91`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#183 Storm Wand</strong> — 2000 gp · S3/4 Lightning Bolt</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | Elec resist +10 (`0x8A`) |
| Use power | S3/4 Lightning Bolt (`0x92`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#184 Lava Grenade</strong> — 2000 gp · S4/3 Fire Ball</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S4/3 Fire Ball (`0x97`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#185 Hourglass</strong> — 2000 gp · S4/6 Time Distortion</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S4/6 Time Distortion (`0x9A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#186 Instant Keep</strong> — 5000 gp · S5/4 Shelter</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S5/4 Shelter (`0x9E`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#187 Teleport Orb</strong> — 5000 gp · S5/5 Teleport</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S5/5 Teleport (`0x9F`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#188 Skeleton Key</strong> — 800 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 800 |
| Damage | 0 |
| Equipped bonus | Thievery +10 (`0xEA`) |
| Use power | none (`0x00`) |
| Usable by | Robber, Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#189 Defense Ring</strong> — 4000 gp · S4/5 Shield</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 0 |
| Equipped bonus | Armor Class +2 (`0xF2`) |
| Use power | S4/5 Shield (`0x99`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#190 Mgt Gauntlet</strong> — 4000 gp · Might +10</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 0 |
| Equipped bonus | Might +6 (`0x06`) |
| Use power | Might +10 (`0x1A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Barbarian |
| Forbidden | Sorcerer, Ninja |

</details>

<details><summary><strong>#191 Acy Gauntlet</strong> — 4000 gp · Accuracy +10</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 0 |
| Equipped bonus | Accuracy +6 (`0x46`) |
| Use power | Accuracy +10 (`0x3A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |
| Forbidden | Sorcerer |

</details>

<details><summary><strong>#192 Stealth Cape</strong> — 4000 gp · Speed +15</summary>

| Field | Value |
|-------|-------|
| Gold | 4000 |
| Damage | 0 |
| Equipped bonus | Thievery +10 (`0xEA`) |
| Use power | Speed +15 (`0x2F`) |
| Usable by | Robber, Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#193 Admit 8 Pass</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#194 Speed Boots</strong> — 15000 gp · C5/3 Frenzy</summary>

| Field | Value |
|-------|-------|
| Gold | 15000 |
| Damage | 0 |
| Equipped bonus | Speed +15 (`0x3F`) |
| Use power | C5/3 Frenzy (`0xCD`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#195 Cureall Wand</strong> — 15000 gp · C5/5 Remove Condition</summary>

| Field | Value |
|-------|-------|
| Gold | 15000 |
| Damage | 0 |
| Equipped bonus | Max HP +15 (`0xCF`) |
| Use power | C5/5 Remove Condition (`0xCF`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#196 Moon Rock</strong> — 12000 gp · C7/3 Moon Ray</summary>

| Field | Value |
|-------|-------|
| Gold | 12000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C7/3 Moon Ray (`0xD7`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#197 Ruby Ankh</strong> — 30000 gp · C7/4 Raise Dead</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 0 |
| Equipped bonus | Luck +10 (`0x5A`) |
| Use power | C7/4 Raise Dead (`0xD8`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#198 Disruptor</strong> — 20000 gp · S5/1 Disrupt</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 0 |
| Equipped bonus | Energy resist +15 (`0xAF`) |
| Use power | S5/1 Disrupt (`0x9B`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#199 Lich Hand</strong> — 10000 gp · S5/2 Fingers of Death</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S5/2 Fingers of Death (`0x9C`) |
| Usable by | Knight, Sorcerer, Robber |
| Forbidden | Paladin, Archer, Cleric, Ninja, Barbarian |

</details>

<details><summary><strong>#200 Phaser</strong> — 20000 gp · S6/1 Disintegration</summary>

| Field | Value |
|-------|-------|
| Gold | 20000 |
| Damage | 0 |
| Equipped bonus | Accuracy +5 (`0x45`) |
| Use power | S6/1 Disintegration (`0xA0`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#201 Freeze Wand</strong> — 25000 gp · S6/3 Fantastic Freeze</summary>

| Field | Value |
|-------|-------|
| Gold | 25000 |
| Damage | 0 |
| Equipped bonus | Cold resist +15 (`0x9F`) |
| Use power | S6/3 Fantastic Freeze (`0xA2`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#202 Energizer</strong> — 10000 gp · S6/4 Recharge Item</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S6/4 Recharge Item (`0xA3`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#203 Magic Mirror</strong> — 30000 gp · S7/2 Duplication</summary>

| Field | Value |
|-------|-------|
| Gold | 30000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S7/2 Duplication (`0xA6`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#204 Elven Cloak</strong> — 15000 gp · S3/3 Invisibility</summary>

| Field | Value |
|-------|-------|
| Gold | 15000 |
| Damage | 0 |
| Equipped bonus | Armor Class +5 (`0xF5`) |
| Use power | S3/3 Invisibility (`0x91`) |
| Usable by | Archer, Robber |
| Forbidden | Knight, Paladin, Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#205 Elven Boots</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Speed +5 (`0x35`) |
| Use power | none (`0x00`) |
| Usable by | Archer, Robber |
| Forbidden | Knight, Paladin, Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#206 Sage Robe</strong> — 25000 gp · Level +10</summary>

| Field | Value |
|-------|-------|
| Gold | 25000 |
| Damage | 0 |
| Equipped bonus | Intellect +6 (`0x16`) |
| Use power | Level +10 (`0x5A`) |
| Usable by | Sorcerer |
| Forbidden | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#207 Enchanted Id</strong> — 25000 gp · Level +15</summary>

| Field | Value |
|-------|-------|
| Gold | 25000 |
| Damage | 0 |
| Equipped bonus | Personality +15 (`0x2F`) |
| Use power | Level +15 (`0x5F`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#208 Green Ticket</strong> — 10 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#209 Yellow Tickt</strong> — 50 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#210 Red Ticket</strong> — 250 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 250 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#211 Black Ticket</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#212 Fe Farthing</strong> — 10 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#213 Castle Key</strong> — 200 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 200 |
| Damage | 0 |
| Equipped bonus | Thievery +5 (`0xE5`) |
| Use power | none (`0x00`) |
| Usable by | Robber, Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Barbarian |

</details>

<details><summary><strong>#214 Mark's Keys</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#215 Dog Whistle</strong> — 50 gp · S4/4 Guard Dog</summary>

| Field | Value |
|-------|-------|
| Gold | 50 |
| Damage | 0 |
| Equipped bonus | Luck +1 (`0x51`) |
| Use power | S4/4 Guard Dog (`0x98`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#216 Web Caster</strong> — 100 gp · S3/5 Web</summary>

| Field | Value |
|-------|-------|
| Gold | 100 |
| Damage | 0 |
| Equipped bonus | — (`0x00`) |
| Use power | S3/5 Web (`0x93`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#217 Monster Tome</strong> — 2000 gp · S2/3 Identify Monster</summary>

| Field | Value |
|-------|-------|
| Gold | 2000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S2/3 Identify Monster (`0x8A`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#218 Cupie Doll</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#219 Water Talon</strong> — 50000 gp · C6/4 Water Encasement</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C6/4 Water Encasement (`0xD3`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#220 Air Talon</strong> — 50000 gp · C5/1 Air Encasement</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C5/1 Air Encasement (`0xCB`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#221 Fire Talon</strong> — 50000 gp · C8/1 Fire Encasement</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C8/1 Fire Encasement (`0xD9`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#222 Earth Talon</strong> — 50000 gp · C7/1 Earth Encasement</summary>

| Field | Value |
|-------|-------|
| Gold | 50000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C7/1 Earth Encasement (`0xD5`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#223 Element Orb</strong> — 34464 gp · S9/3 Star Burst</summary>

| Field | Value |
|-------|-------|
| Gold | 34464 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | S9/3 Star Burst (`0xAF`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#224 Gold Goblet</strong> — 250 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 250 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#225 +7 Loincloth</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 0 |
| Equipped bonus | Personality +10 (`0x2A`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#226 Valor Sword</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#227 Honor Sword</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#228 Noble Sword</strong> — 5000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 5000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#229 Corak's Soul</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#230 Emerald Ring</strong> — 1000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1000 |
| Damage | 0 |
| Equipped bonus | Armor Class +15 (`0xFF`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#231 Water Disc</strong> — 10000 gp · C6/5 Water Transmutation</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C6/5 Water Transmutation (`0xD4`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#232 Air Disc</strong> — 10000 gp · C4/2 Air Transmutation</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C4/2 Air Transmutation (`0xC6`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#233 Fire Disc</strong> — 10000 gp · C8/2 Fire Transmutation</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C8/2 Fire Transmutation (`0xDA`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#234 Earth Disc</strong> — 10000 gp · C6/1 Earth Transmutation</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | C6/1 Earth Transmutation (`0xD0`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#235 Sapphire Pin</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | none (`0x00`) |
| Usable by | Robber |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#236 Amethyst Box</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | none (`0x00`) |
| Usable by | Robber |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Ninja, Barbarian |

</details>

<details><summary><strong>#237 Coral Broach</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | none (`0x00`) |
| Usable by | Barbarian |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#238 Lapis Scarab</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | none (`0x00`) |
| Usable by | Barbarian |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja |

</details>

<details><summary><strong>#239 Amber Skull</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Intellect +15 (`0x1F`) |
| Use power | none (`0x00`) |
| Usable by | Sorcerer |
| Forbidden | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#240 Quartz Skull</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Intellect +15 (`0x1F`) |
| Use power | none (`0x00`) |
| Usable by | Sorcerer |
| Forbidden | Knight, Paladin, Archer, Cleric, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#241 Agate Grail</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Personality +15 (`0x2F`) |
| Use power | none (`0x00`) |
| Usable by | Paladin |
| Forbidden | Knight, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#242 Opal Pendant</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | none (`0x00`) |
| Usable by | Paladin |
| Forbidden | Knight, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#243 Crystal Vial</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Speed +15 (`0x3F`) |
| Use power | none (`0x00`) |
| Usable by | Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#244 Ruby Amulet</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Luck +15 (`0x5F`) |
| Use power | none (`0x00`) |
| Usable by | Ninja |
| Forbidden | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Barbarian |

</details>

<details><summary><strong>#245 Ivory Cameo</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Might +15 (`0x0F`) |
| Use power | none (`0x00`) |
| Usable by | Knight |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#246 Ruby Tiara</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Accuracy +15 (`0x4F`) |
| Use power | none (`0x00`) |
| Usable by | Knight |
| Forbidden | Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#247 Onyx Effigy</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Personality +15 (`0x2F`) |
| Use power | none (`0x00`) |
| Usable by | Cleric |
| Forbidden | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#248 Pearl Choker</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Personality +15 (`0x2F`) |
| Use power | none (`0x00`) |
| Usable by | Cleric |
| Forbidden | Knight, Paladin, Archer, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#249 Topaz Shard</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Accuracy +15 (`0x4F`) |
| Use power | none (`0x00`) |
| Usable by | Archer |
| Forbidden | Knight, Paladin, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#250 Sun Crown</strong> — 10000 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 10000 |
| Damage | 0 |
| Equipped bonus | Intellect +15 (`0x1F`) |
| Use power | none (`0x00`) |
| Usable by | Archer |
| Forbidden | Knight, Paladin, Cleric, Sorcerer, Robber, Ninja, Barbarian |

</details>

<details><summary><strong>#251 J-26 Fluxer</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#252 M-27 Radicon</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#253 A-1 Todilor</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#254 N-19 Capitor</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

<details><summary><strong>#255 Useless Item</strong> — 1 gp · none</summary>

| Field | Value |
|-------|-------|
| Gold | 1 |
| Damage | 0 |
| Equipped bonus | — (`0xF0`) |
| Use power | none (`0x00`) |
| Usable by | Knight, Paladin, Archer, Cleric, Sorcerer, Robber, Ninja, Barbarian |
| Forbidden | none |

</details>

*(256 named items, 0 empty slots.)*