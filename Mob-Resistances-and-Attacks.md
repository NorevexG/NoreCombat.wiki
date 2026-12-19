# Mob Resistances and Attacks

Start with the **Weaknesses** column to choose a weapon and the **Outgoing Attack** column to choose a ward. Equipment, active effects and server overrides can change the final values. Use [Commands](Commands) to check a particular target.

## How Mob Combat Stats Work

The tables include 41 Minecraft mobs and the Illificer from the optional Iron’s Arms ’n Artifice integration.

- **Mitigation Formula (League of Legends Style):**
  - Positive resist (`R >= 0`): `multiplier = 100 / (100 + R)`
  - Negative resist (`R < 0`): `multiplier = 2 - 100 / (100 - R)`
- **Magic Resist Elemental Crossover:** **25%** of a target's `Magic Resist` is added to all 9 elemental resistances (`effective = elementResist + 0.25 × magicResist`).
- **Unconfigured Creatures (Animals / Passive Mobs):** Any creature without a datapack entry defaults to **`+2 Physical / +2 Magic`** and **`0`** elemental resistance (or inherits a `50/50` Physical/Magic split from its vanilla Armor + Toughness if it has any).
- **D-Scale Tier System:** Each configured mob has a neutral elemental baseline `D ≈ 0.75 × Magic` so neutral elemental hits match Magic Resist 1:1:
  - **Basic Mobs (`1/1`):** 1 Strong A (`+6D`) · 1 Weak A (`−5D`)
  - **Elites & Bosses (`2/2`):** 1 Strong A (`+6D`) + 1 Strong B (`+4D`) · 1 Weak A (`−5D`) + 1 Weak B (`−3D`)
  - Every **Strong A** pairs directly with **Weak A**, and every **Strong B** pairs directly with **Weak B**, following the 9-element chart below.

---

## 9-Element One-Way Dual-Counter Chart

Every element has **2 counters** and **counters 2 elements**, with **zero mutual (`X ↔ Y`) loops**:

| Resisted Element | Weak To (Counters) |
|---|---|
| **Fire** | Ice / Ender |
| **Ice** *(Ice / Water)* | Nature / Lightning |
| **Nature** | Fire / Lightning |
| **Lightning** | Evocation / Eldritch |
| **Blood** | Nature / Ice |
| **Holy** | Blood / Ender |
| **Ender** | Eldritch / Evocation |
| **Evocation** | Holy / Blood |
| **Eldritch** | Holy / Fire |

---

## Undead

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Zombie** (`minecraft:zombie`) | Basic | Vanilla Armor 2 (4/4) · D=`+3` | **Eldritch** `+18` | **Fire** `-15` | 100% Physical |
| **Husk** (`minecraft:husk`) | Basic | Vanilla Armor 2 (4/4) · D=`+3` | **Fire** `+18` | **Ice** `-15` | 100% Physical |
| **Drowned** (`minecraft:drowned`) | Basic | Vanilla Armor 2 (4/4) · D=`+3` | **Ice** `+18` | **Lightning** `-15` | 50% Physical / 25% Magic / 25% Ice |
| **Zombie Villager** (`minecraft:zombie_villager`) | Basic | Vanilla Armor 2 (4/4) · D=`+3` | **Eldritch** `+18` | **Holy** `-15` | 100% Physical |
| **Zombie Horse** (`minecraft:zombie_horse`) | Basic | `+4` / `+4` · D=`+3` | **Eldritch** `+18` | **Holy** `-15` | 100% Physical |
| **Skeleton** (`minecraft:skeleton`) | Basic | `+2` / `+2` · D=`+2` | **Blood** `+12` | **Nature** `-10` | 100% Physical |
| **Stray** (`minecraft:stray`) | Basic | `+2` / `+4` · D=`+3` | **Ice** `+18` | **Nature** `-15` | 40% Physical / 40% Ice / 20% Magic |
| **Bogged** (`minecraft:bogged`) | Basic | `+2` / `+4` · D=`+3` | **Nature** `+18` | **Fire** `-15` | 40% Physical / 40% Nature / 20% Magic |
| **Skeleton Horse** (`minecraft:skeleton_horse`) | Basic | `+2` / `+4` · D=`+3` | **Lightning** `+18` | **Evocation** `-15` | 100% Physical |
| **Phantom** (`minecraft:phantom`) | Elite | `+2` / `+6` · D=`+4` | **Eldritch** `+24`, **Lightning** `+16` | **Fire** `-20`, **Evocation** `-12` | 40% Physical / 40% Eldritch / 20% Magic |

## Overworld

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Spider** (`minecraft:spider`) | Basic | `+2` / `+2` · D=`+2` | **Nature** `+12` | **Fire** `-10` | 100% Physical |
| **Cave Spider** (`minecraft:cave_spider`) | Basic | `+2` / `+2` · D=`+2` | **Nature** `+12` | **Fire** `-10` | 60% Physical / 40% Nature |
| **Silverfish** (`minecraft:silverfish`) | Basic | `+4` / `+2` · D=`+2` | **Blood** `+12` | **Nature** `-10` | 100% Physical |
| **Creeper** (`minecraft:creeper`) | Basic | `+2` / `+2` · D=`+2` | **Lightning** `+12` | **Eldritch** `-10` | 50% Fire / 25% Physical / 25% Lightning |
| **Slime** (`minecraft:slime`) | Basic | `+6` / `+2` · D=`+2` | **Nature** `+12` | **Lightning** `-10` | 50% Physical / 25% Magic / 25% Nature |
| **Iron Golem** (`minecraft:iron_golem`) | Elite | `+32` / `+4` · D=`+3` | **Holy** `+18`, **Blood** `+12` | **Ender** `-15`, **Nature** `-9` | 60% Physical / 40% Holy |
| **Snow Golem** (`minecraft:snow_golem`) | Basic | `+2` / `+2` · D=`+2` | **Ice** `+12` | **Lightning** `-10` | 100% Ice |

## Aquatic & Trial Chambers

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Breeze** (`minecraft:breeze`) | Elite | `+6` / `+8` · D=`+6` | **Lightning** `+36`, **Holy** `+24` | **Eldritch** `-30`, **Ender** `-18` | 50% Lightning / 50% Magic |
| **Guardian** (`minecraft:guardian`) | Elite | `+14` / `+8` · D=`+6` | **Ice** `+36`, **Fire** `+24` | **Lightning** `-30`, **Ender** `-18` | 50% Magic / 50% Lightning |
| **Elder Guardian** (`minecraft:elder_guardian`) | Elite | `+22` / `+12` · D=`+9` | **Ice** `+54`, **Fire** `+36` | **Lightning** `-45`, **Ender** `-27` | 50% Magic / 50% Lightning |

## Illagers & Raiders

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Pillager** (`minecraft:pillager`) | Basic | `+6` / `+4` · D=`+3` | **Evocation** `+18` | **Blood** `-15` | 100% Physical |
| **Vindicator** (`minecraft:vindicator`) | Basic | `+10` / `+4` · D=`+3` | **Evocation** `+18` | **Blood** `-15` | 100% Physical |
| **Evoker** (`minecraft:evoker`) | Elite | `+4` / `+12` · D=`+9` | **Evocation** `+54`, **Holy** `+36` | **Blood** `-45`, **Ender** `-27` | 75% Evocation / 25% Magic |
| **Vex** (`minecraft:vex`) | Elite | `+6` / `+8` · D=`+6` | **Evocation** `+36`, **Ender** `+24` | **Holy** `-30`, **Eldritch** `-18` | 100% Evocation |
| **Witch** (`minecraft:witch`) | Elite | `+2` / `+12` · D=`+9` | **Evocation** `+54`, **Nature** `+36` | **Blood** `-45`, **Fire** `-27` | 50% Magic / 25% Nature / 25% Evocation |
| **Ravager** (`minecraft:ravager`) | Elite | `+26` / `+6` · D=`+4` | **Evocation** `+24`, **Nature** `+16` | **Blood** `-20`, **Lightning** `-12` | 100% Physical |
| **Illificer** (Iron’s Arms ’n Artifice) (`irons_artifice:illificer`) | Elite | `+8` / `+6` · D=`+4` | **Evocation** `+24`, **Lightning** `+16` | **Blood** `-20`, **Eldritch** `-12` | 75% Physical / 25% Lightning |

## Nether

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Blaze** (`minecraft:blaze`) | Elite | `+6` / `+8` · D=`+6` | **Fire** `+36`, **Blood** `+24` | **Ice** `-30`, **Nature** `-18` | 100% Fire |
| **Ghast** (`minecraft:ghast`) | Elite | `+2` / `+6` · D=`+4` | **Fire** `+24`, **Lightning** `+16` | **Ender** `-20`, **Evocation** `-12` | 50% Fire / 25% Lightning / 25% Magic |
| **Magma Cube** (`minecraft:magma_cube`) | Elite | Dynamic Armor 3×Size (6–24) · D=`+6` | **Fire** `+36`, **Blood** `+24` | **Ice** `-30`, **Nature** `-18` | 50% Fire / 50% Magic |
| **Wither Skeleton** (`minecraft:wither_skeleton`) | Elite | `+10` / `+8` · D=`+6` | **Eldritch** `+36`, **Fire** `+24` | **Holy** `-30`, **Ice** `-18` | 60% Physical / 40% Eldritch |
| **Piglin** (`minecraft:piglin`) | Basic | `+6` / `+4` · D=`+3` | **Holy** `+18` | **Ender** `-15` | 100% Physical |
| **Piglin Brute** (`minecraft:piglin_brute`) | Elite | `+18` / `+6` · D=`+4` | **Holy** `+24`, **Fire** `+16` | **Ender** `-20`, **Ice** `-12` | 100% Physical |
| **Zombified Piglin** (`minecraft:zombified_piglin`) | Basic | Vanilla Armor 2 (4/4) · D=`+3` | **Eldritch** `+18` | **Holy** `-15` | 60% Physical / 40% Eldritch |
| **Hoglin** (`minecraft:hoglin`) | Basic | `+14` / `+4` · D=`+3` | **Holy** `+18` | **Ender** `-15` | 100% Physical |
| **Zoglin** (`minecraft:zoglin`) | Basic | `+16` / `+4` · D=`+3` | **Eldritch** `+18` | **Holy** `-15` | 60% Physical / 40% Eldritch |

## End & Deep Dark

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Enderman** (`minecraft:enderman`) | Elite | `+6` / `+8` · D=`+6` | **Ender** `+36`, **Evocation** `+24` | **Eldritch** `-30`, **Holy** `-18` | 50% Ender / 25% Physical / 25% Evocation |
| **Endermite** (`minecraft:endermite`) | Basic | `+2` / `+4` · D=`+3` | **Ender** `+18` | **Eldritch** `-15` | 50% Physical / 50% Ender |
| **Shulker** (`minecraft:shulker`) | Elite | `+6` / `+8` · D=`+6` *(+40/+40 Closed Shell)* | **Ender** `+36`, **Holy** `+24` | **Evocation** `-30`, **Blood** `-18` | 50% Magic / 50% Ender |
| **Warden** (`minecraft:warden`) | Boss | `+32` / `+16` · D=`+12` | **Eldritch** `+72`, **Nature** `+48` | **Fire** `-60`, **Lightning** `-36` | 75% Eldritch / 25% Physical<br>*Sonic Boom: 100% Eldritch* |

## Bosses

| Mob | Tier | Base (Phys / Mag / Neutral D) | Strengths (+) | Weaknesses (−) | Outgoing Attack |
|---|---|---|---|---|---|
| **Wither** (`minecraft:wither`) | Boss | `+20` / `+16` · D=`+12` | **Evocation** `+72`, **Fire** `+48` | **Holy** `-60`, **Ice** `-36` | 50% Evocation / 50% Fire<br>*Wither DoT: 100% Evocation* |
| **Ender Dragon** (`minecraft:ender_dragon`) | Boss | `+24` / `+20` · D=`+15` | **Ender** `+90`, **Eldritch** `+60` | **Evocation** `-75`, **Fire** `-45` | 75% Ender / 25% Magic<br>*Dragon Breath: 100% Ender* |

For custom defenses and special attacks, see [Entity Datapacks](Datapacks-Entities).
