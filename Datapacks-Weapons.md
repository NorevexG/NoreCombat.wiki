# Weapon Datapacks

## File location

```text
data/<namespace>/norecombat/weapons/<name>.json
```

## Split a weapon hit

```json
{
  "item": "minecraft:iron_sword",
  "base_damage": 12,
  "splits": { "physical": 3, "fire": 1 },
  "bonuses": [
    { "element": "fire", "mode": "flat", "value": 2 },
    { "element": "ice", "mode": "percent", "value": 15 }
  ]
}
```

For a base hit of 12, the split gives 9 Physical and 3 Fire. The bonuses add 2 Fire and 1.8 Ice. The result is 9 Physical, 5 Fire and 1.8 Ice before school power, resistance or other modifiers.

## Fields

* `item` selects a registered weapon.
* `base_damage` overrides the base. Omit it to retain the existing base.
* `splits` contains relative weights. An empty split defaults to Physical.
* `bonuses` adds damage after splitting. Use `flat` for points or `percent` for a percentage of the original base hit.

## Test the result

Use a fresh weapon without sockets or command overrides. Run `/reload`, then `/nc debug` and make a fully charged hit. Run `/nc debug` again to stop logging.
