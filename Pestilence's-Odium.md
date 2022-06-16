<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Hostile Entities in your area will be continuously damaged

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
Will only affect entities that do not have any potion effect active
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

## Effect:
Non-hostile Entities in your area will be continuously damaged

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
</details>