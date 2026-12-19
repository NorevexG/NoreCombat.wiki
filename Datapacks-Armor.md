# Armor Datapacks

## File location

```text
data/<namespace>/norecombat/armor/<name>.json
```

## Give armor a defensive bias

```json
{
  "item": "minecraft:iron_chestplate",
  "ratio": { "physical": 0.75, "magic": 0.25 },
  "flat": { "fire": 5 },
  "slots": 2,
  "predetermined": false
}
```

With default settings, 6 armor produces 24 points. This piece gets 18 Physical Resist, 6 Magic Resist, 5 Fire Resist and two ward slots.

## Fields

| Field | Meaning |
| --- | --- |
| `item` | Registry ID of the armor piece |
| `ratio` | Fractions of the converted pool. Use 0.75 for 75%. Specify both fractions. |
| `flat` | Explicit resistance values. A Physical or Magic entry replaces that channel’s calculated value. |
| `slots` | Ward capacity for the piece |
| `predetermined` | Marks fixed equipment. Set slots to zero as well to prevent socketing. |

Omit the ratios to use the configured defaults. See [Damage and Resistances](Damage-and-Resistances) for the conversion formula.

## Test the result

Run `/reload`, equip the piece, look away from other entities and use `/nc inspect`. Compare against the same character without the piece equipped.
