## Effect:
Press Ctrl(configurable) while sprinting to perform a Dash with your Horse. Entities around the starting location receive a bleeding effect.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Horse_Armor      |
| Tradeable:  | False            |

***

### Formula: 
```
[BleedingDamage] = sqrt(Level)/2
[BleedingDuration] = BaseDuration + DurationPerLvL * Level
[BleedingRange] = BaseRange + (RangePerLvL * Level) 
[DashDuration] = (log10(BaseDashDuration+PlayerLevel)-1)*20
[SpeedMultiplier] = 5x
```
|                        |             |
| ---                    | :-:         |
| BaseBleedingDuration   | 200 Ticks   |
| BleedingDurationPerLvL | 20 Ticks    |
| BaseBleedingRange      | 3 Blocks    |
| BleedingRangePerLvL    | 1 Block     |
| BaseDashDuration       | 50 Ticks    |

***

### Incompatible:
N/A

*** 

### Special Notes:
Cooldown of 20 ticks after end of dash