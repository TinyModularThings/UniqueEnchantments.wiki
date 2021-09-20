## Effect:
Non-hostile Entities in your area will be continuosly damaged, and won't drop Loot.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes : Curse      |
| Rarity:     | Rare             |
| Equipable:  | Durability-based |
| Tradeable:  | True             |

***

### Formula: 

```
[DamagerPerTick] = DamagePerItem * Ln(2.8+PotionLevel) 
[Frequency] = BaseDuration / TotalCurseLevelOfType {Ticks}
[PotionLevel] = floor(Ln(2.8+Level^3)) -1
[Range] = Range * Ln(2.8+(TotalCurseLevelOfType/16))
```

|                        |             |
| ---                    | :-:         |
| DamagePerItem          | 0.25        |
| DurationPerItem        | 300         |
| Range                  | 7 Blocks    |

***

### Incompatible:
N/A

*** 

### Special Notes:
N/A