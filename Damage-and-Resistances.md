# Damage and Resistances

## Reading a hit

A weapon can deal Physical, Magic and elemental damage in the same hit. Each portion meets its own resistance before the results are added. The nine elements are Fire, Ice, Lightning, Nature, Blood, Holy, Ender, Evocation and Eldritch.

## Armor conversion

With the default settings, add twice the toughness to the armor points, then multiply by four. Half of this pool becomes Physical Resist and half becomes Magic Resist.

```text
6 armor and 0 toughness
(6 + 2 × 0) × 4 = 24 points
12 Physical Resist and 12 Magic Resist
```

Equipment rules can change the split. Changes to vanilla armor or toughness update the converted values. A ward’s elemental protection stays separate.

## Elemental defenses

By default, each element receives 25% of Magic Resist in addition to its own resistance. For example, 20 Magic Resist adds 5 effective Fire Resist. A target with −15 Fire Resist and 20 Magic Resist therefore has −10 effective Fire Resist.

## Resistance formula

Let R be the effective resistance for this part of the attack.

```text
R ≥ 0     damage multiplier = 100 / (100 + R)
R < 0     damage multiplier = 2 − 100 / (100 − R)
```

| Effective resistance | Damage from a 10-point hit |
| ---: | ---: |
| −25 | 12 |
| 0 | 10 |
| 25 | 8 |
| 100 | 5 |

## Spell Power

Matching school power increases the corresponding weapon damage before resistance. A hit of 10 Physical and 10 Fire becomes 10 Physical and 11 Fire with +10% Fire Spell Power. A purely Physical attack gains no Fire damage from that stat alone. Ranged weapons capture school power at launch.

## Combat numbers

Individual numbers show damage and healing. Rapid heals merge. The running damage total appears on the third hit inside two seconds against a target dummy or a target with more than 20 maximum health. It disappears after four seconds without damage. See [Customization](Customization) for display settings.
