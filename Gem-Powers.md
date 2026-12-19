# Gem Powers

A gem carries one power. An elemental gem can roll a shared power or the signature of its own school, subject to socket restrictions. Each Melee or Ranged Gem uses its own pool.

To try a power in a test world, hold a compatible gem and use [the gem command](Commands) with the ID in the table. Cooldowns are in seconds. These descriptions follow the in-game tooltips for 0.1.0.

## Shared elemental powers

| Power | Effect | Command ID |
| --- | --- | --- |
| **Infusion** | Converts 25% damage to the gem’s element. Deals +8% bonus matching elemental damage. | `infusion` |
| **Pure Attunement** | Converts 50% damage to the gem’s element. | `pure_attunement` |
| **Elemental Rend** | Converts 15% damage to the gem’s element. Hits reduce resistance to the gem’s element by 5 for 4s (stacks up to 3x). Melee weapons only. | `elemental_rend` |
| **Overcharge** | Every 3rd hit within 2s deals +2.0 bonus matching elemental damage. | `overcharge` |
| **Surge** | Every 3s, your next hit deals +20% bonus matching elemental damage. | `surge` |
| **Rupture** | Every 2.5s, splashes 25% of hit damage as matching elemental damage within 2.5 blocks. | `rupture` |
| **Spell Power** | +10% matching school Spell Power while held in the main hand. | `school_power` |

## Elemental signatures

| Power | Effect | Command ID |
| --- | --- | --- |
| **Fire · Combustion** | Converts 15% damage to Fire. Builds Heat on hit (20 dmg): 40% / 80%: Target smolders with fiery bursts. 100%: Detonates for 6 Fire AoE & burn (3s cd). | `sig_combustion` |
| **Ice · Frostbite** | Converts 15% damage to Ice. Builds Frost on hit (20 dmg): 40% / 80%: Applies Slowness I / II. 100%: Freezes target for 1.5s (3s cd). | `sig_frostbite` |
| **Lightning · Chain Arc** | Converts 15% damage to Lightning. Every 3rd hit calls down lightning for 35% of that hit's damage. If it chains, the target takes 26.25% instead and the nearest enemy within 4 blocks takes 17.5%. 2s cooldown. | `sig_chain_arc` |
| **Nature · Venom** | Converts 15% damage to Nature. Inflicts Poison I for 2.5s (4s cd). | `sig_venom` |
| **Holy · Sanctify** | Converts 15% damage to Holy. Every 3rd hit heals you & nearby allies for 15% of hit damage (4s cd). | `sig_sanctify` |
| **Blood · Crimson Leech** | Converts 15% damage to Blood. Heals 10% of Blood damage dealt (max 1 HP, 2s cd). | `sig_crimson_leech` |
| **Ender · Rift Echo** | Converts 15% damage to Ender. On hit, a void slash echoes 20% of hit damage 0.75s later (3s cd). | `sig_rift_echo` |
| **Evocation · Spellblade** | Converts 15% damage to Evocation. Restores 20 Mana on hit (2s cd). | `sig_spellblade` |
| **Eldritch · Dread** | Converts 15% damage to Eldritch. Inflicts Weakness I for 2.5s (5s cd). | `sig_dread` |

## Melee powers

| Power | Effect | Command ID |
| --- | --- | --- |
| **Reach** | Grants +0.5 blocks of Attack Range and +0.5 Attack Damage. | `melee_reach` |
| **Armor Sundering** | Hits reduce Physical/Magic Resist by 5 (split by weapon) for 4s (stacks up to 3x). | `melee_sundering` |
| **Momentum** | Consecutive hits stack +4% damage (max 4x) for 4s. | `melee_momentum` |
| **Heavy Impact** | Every 3s, your next hit deals +20% bonus Physical damage and staggers the target. | `melee_heavy_impact` |
| **Cleave Wave** | Every 3rd hit within 2.5s unleashes a forward blade wave (6 blocks) for 20% Physical damage. | `melee_cleave_wave` |
| **Deep Wound** | Opens a deep wound dealing 20% of hit damage over 3s (4s cd). Subtly scales with Blood Spell Power (up to 35%). | `melee_deep_wound` |
| **Iron Guard** | Every 2 hits grants +8 Physical & Magic Resist (max 3x) for 4s, refreshed on hit. | `melee_iron_guard` |
| **Arcane Edge** | Converts 25% damage to Magic. Deals +8% bonus Magic damage. | `melee_arcane_edge` |

## Ranged powers

| Power | Effect | Command ID |
| --- | --- | --- |
| **Longshot** | Deals up to +10% bonus damage based on shot distance (8-24 blocks). | `ranged_longshot` |
| **Point-Blank** | Deals up to +10% bonus damage the closer you are (8-1.5 blocks). | `ranged_point_blank` |
| **Cripple** | Applies Slowness II for 1.5s on hit (4s cd). | `ranged_cripple` |
| **Shrapnel** | Bursts on impact for 35% Physical splash damage within 2.5 blocks (4s cd). | `ranged_shrapnel` |
| **Breach Shot** | Next shot deals +5% to +35% armor-piercing bonus damage off target's defenses (4s cd). | `ranged_breach_shot` |
| **Hunter's Mark** | Marks target for 5s (5s cd). Your next hit detonates the mark for +22% bonus damage. | `ranged_hunters_mark` |
| **Spore Pod** | Blooms a spore flower above the target pulsing for 25% damage over 5s (12s cd). Subtly scales with Nature Spell Power (up to 35%). | `ranged_spore_pod` |
| **Arcane Shot** | Converts 25% damage to Magic. Deals +8% bonus Magic damage. | `ranged_arcane_shot` |
