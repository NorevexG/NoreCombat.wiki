# Entity Datapacks

## File location

```text
data/<namespace>/norecombat/entities/<name>.json
```

## Give a mob a weakness

```json
{
  "entity": "minecraft:cow",
  "inherit_vanilla_armor": true,
  "fixed_resists": { "fire": -20, "ice": 10 },
  "random_resist_pools": [
    {
      "rolls": 1,
      "entries": [
        { "weight": 3, "none": true },
        { "weight": 1, "element": "nature", "value": 20 }
      ]
    }
  ]
}
```

Each new cow gets a Fire weakness and Ice resistance. One in four rolls adds 20 Nature Resist. Rolls are stored on the entity so reloading a chunk does not reroll them.

## Change outgoing attacks

This example is a replacement rule for the Warden. Start from the [bundled entity files](https://github.com/NorevexG/NoreCombat/tree/main/src/main/resources/data/norecombat/norecombat/entities) if you want to keep the rest of its defenses.

```json
{
  "entity": "minecraft:warden",
  "inherit_vanilla_armor": false,
  "fixed_resists": { "physical": 32, "magic": 16 },
  "attack_splits": { "physical": 1, "eldritch": 3 },
  "move_splits": {
    "minecraft:sonic_boom": { "eldritch": 1 }
  }
}
```

The ordinary split is 25% Physical and 75% Eldritch. The specific damage source overrides it for Sonic Boom. The rule changes the damage of attacks the mob already performs. It does not teach a mob a new attack.

## Test the result

Run `/reload` and summon a fresh entity. Look at the target and run `/nc inspect`. Use `/nc debug` to check incoming attacks. [Mob Resistances and Attacks](Mob-Resistances-and-Attacks) lists the default matchups.
