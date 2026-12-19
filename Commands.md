# Commands

NoreCombat provides commands for testing equipment, inspecting enemies and checking datapack rules. All commands require **permission level 2**. Use a player account for commands that need a held item or a target.

## Command root

```text
/norecombat
/nc
```

Both roots accept the same subcommands. Angle brackets mark required values. Square brackets mark optional values. Leave the brackets out when typing.

## Check loaded rules

```text
/nc status
```

Prints the number of loaded armor, weapon and entity rules. Run this after installing a datapack and using `/reload`.

## Toggle the combat log

```text
/nc debug
```

Shows a hit-by-hit breakdown in chat. Run the same command again to turn it off.

## Inspect defenses

```text
/nc inspect
```

Look at a living target within 24 blocks to see its defenses and damage reduction. Look away from living entities to inspect yourself.

## Damage types

Use these IDs in weapon splits, bonuses and mob commands.

```text
physical magic fire ice lightning nature blood holy ender evocation eldritch
```

## Set a weapon’s damage split

Hold the weapon in your main hand. Supply one or more pairs of damage types and positive weights. The weights are normalized, so 3 and 1 give a 75/25 split.

```text
/nc weapon split <type> <weight> [type] [weight] ...
```

Examples

```text
/nc weapon split physical 3 fire 1
/nc weapon split physical 50 ice 25 fire 25
```

## Set base damage

```text
/nc weapon base <damage>
/nc weapon base 12
```

Overrides the held item’s base damage. Accepted values range from 0.5 to 10,000.

## Add bonus damage

```text
/nc weapon bonus <type> <flat|percent> <amount>
/nc weapon bonus fire flat 2
/nc weapon bonus ice percent 15
```

The first example adds 2 Fire damage. The second adds Ice damage equal to 15% of the base hit. Accepted amounts range from 0.1 to 10,000.

## Clear weapon overrides

```text
/nc weapon clear
```

Removes the held item’s custom weapon override. Its normal rules apply again.

## Set a gem power

Hold a loose weapon gem in your main hand. Use a power compatible with its category and, for signature powers, its element.

```text
/nc gem <power>
/nc gem school_power
/nc gem sig_chain_arc
/nc gem melee_iron_guard
```

Use an elemental gem for the first example, a Lightning Gem for the second and a Melee Gem for the third. See [Gem Powers](Gem-Powers) for every ID.

## Get test wards

```text
/nc givewards
```

Gives one Ward Extractor and four copies of each of the six wards.

## Change ward capacity

Hold the armor piece in your main hand. The slot limit accepts 0 through 8.

```text
/nc armor slots <count>
/nc armor slots 3
```

## Add wards

```text
/nc armor addward <ward> [count]
/nc armor addward primal 2
/nc armor addward vital_occult
```

The count defaults to 1 and accepts up to 8, subject to open slots. The six IDs are

```text
primal
vital
occult
primal_vital
vital_occult
primal_occult
```

The display name **Occult-Primal Ward** uses the ID `primal_occult`.

## Clear wards

```text
/nc armor clearwards
```

Clears the held armor’s wards. Use the [Ward Extractor](Armor-Wards) in an anvil if you want the items back.

## Override a target’s resistance

```text
/nc mob setresist <type> <amount>
/nc mob setresist fire -25
```

**Aim carefully.** With no living target within 24 blocks, this command applies to you. Accepted amounts range from −500 to 5,000. Inspect the result to see the effect of any equipment and other bonuses.

## Set a mob’s outgoing damage

```text
/nc mob setattack <type> <weight> [type] [weight] ...
/nc mob setattack physical 60 lightning 40
```

Look at a living entity within 24 blocks. This changes the targeted entity’s attack split. To change the entire species, use [Entity Datapacks](Datapacks-Entities).
