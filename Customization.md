# Customization

## Choose the right tool

| Goal | Tool |
| --- | --- |
| Test a change on a single item or mob | [Commands](Commands) |
| Adjust combat defaults and damage indicators | Common configuration |
| Change an item or entity type across the world | [Datapacks](Datapacks) |

## Common configuration

Start the game or server once to generate `config/norecombat-common.toml`. Stop it before editing, save a backup, then restart. Keep shared balance values consistent across client and server. The following are the defaults for version 0.1.0.

## Defense

```toml
[defense]
magicResistElementalCrossover = 0.25
defaultUnarmoredMobResist = 2.0
armorPoolMultiplier = 4.0
toughnessWeight = 2.0
defaultPhysicalRatio = 0.5
defaultMagicRatio = 0.5
bypassVanillaArmorMitigation = true
```

The two ratios divide the converted armor pool. Keep their sum at 1 to preserve its total. Disabling the bypass can allow vanilla armor reduction to apply alongside converted resistance.

## Wards

```toml
[wards]
defaultArmorWardSlots = 3
pureWardResist = 5.0
dualWardResist = 3.0
enableAnvilWardUpgrades = true
wardChiselXpCost = 3
grindstoneXpPerWard = 3
```

Ward values apply to **each** covered element. The extractor costs experience levels. The grindstone awards experience points per destroyed ward. The configuration key `wardChiselXpCost` controls the Ward Extractor.

## Weapons and tooltips

```toml
[weapons]
vanillaSwordDamageBonus = 0.5
smithingMidpointStepPercent = 0.041666666666666664

[tooltip]
attackDamageBarMax = 25.0
```

The sword bonus applies to iron, gold, diamond and netherite swords. The upgrade step is a fraction, approximately 4.17% per level. The comparison bar setting changes the visual scale.

## Damage numbers

```toml
[damageNumbers]
enableDamageNumbers = true
showHealNumbers = true
showComboTotalDamage = true
suppressTargetDummyNumbers = true
```

For individual hits without a running total, set `showComboTotalDamage` to `false`. Target dummy suppression hides duplicate damage numbers while retaining the dummy’s DPS tracker.
