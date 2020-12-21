## Effect:
Weapons receive Effect depending on the Temperature of YOUR current Biome.
Hot/Hell: Slows the Target & Attack Speed increases.
Cold: Burns Target and deals more damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Axe, Bow |

***

### Formula: 

```
[AttackSpeed] 1 + Level * AttackSpeedBonusPerLvL
[SlowDuration] Level * SlowDurationPerLvL
[SlownessLevel] Level
[AttackDamage] 1 + Level * BonusAttackDamagePerLvL
[BurnDuration] Level * BurnDurationPerLvL
```

|                        |             |
| ---                    | :-:         |
| AttackSpeedBonusPerLvL | 0.1         |
| SlowDurationPerLvL     | 1.5sec      |
| BonusAttackDamagePerLvL| 0.1         |
| BurnDurationPerLvL     | 1sec        |

***

### Incompatible:
N/A

*** 

### Special Notes:
N/A