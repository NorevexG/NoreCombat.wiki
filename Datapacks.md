# Datapacks

Use a datapack to change particular items or mobs. For global settings, see [Customization](Customization).

## Create a pack

In your world's `datapacks` folder, create a folder named `combat_rules`. Put the following in `combat_rules/pack.mcmeta` for Minecraft Java 1.21.1.

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Custom combat rules for Minecraft 1.21.1"
  }
}
```

## Choose a rule type

```text
combat_rules/
  pack.mcmeta
  data/
    mypack/
      norecombat/
        armor/
          iron_chestplate.json
        weapons/
          iron_sword.json
        entities/
          cow.json
```

* [Armor](Datapacks-Armor) controls resistance ratios, fixed values and ward capacity.
* [Weapons](Datapacks-Weapons) controls damage splits and bonuses.
* [Entities](Datapacks-Entities) controls mob defenses and attack types.

Use one JSON object per file. The namespace `mypack` is an example. When replacing a bundled rule, use the same namespace and relative filename as the original so pack priority selects one file. Avoid defining the same target in competing files.

## Verify the pack

```text
/datapack list enabled
/reload
/nc status
```

Check the server log for invalid IDs or malformed JSON. Re-equip changed gear or summon a fresh mob. Use [Commands](Commands) to inspect it and compare hits. Existing mobs can retain earlier random rolls.

[Browse the bundled rules](https://github.com/NorevexG/NoreCombat/tree/main/src/main/resources/data/norecombat/norecombat)
