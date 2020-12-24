## Effect:
Increases the Reach Distance. 
However Damage and Mining Speed is reduced when the bonus Range is in use.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | No               |
| Rarity:     | Common           |
| Equipable:  | Weapon, Axe, Tool|

***

### Formula: 

```
[Range] BaseBonusRange + BonusRangePerLvL * Level
[Reduction] BaseReduction / (ReductionDivPerLvL * Level)
```

|                        |             |
| ---                    | :-:         |
| BaseBonusRange         | 1.0         |
| BonusRangePerLvL       | 0.25        |
| BaseReduction          | 0.2         |
| ReductionDivPerLvL     | 0.4         |

***

### Incompatible:
Sweeping Edge

*** 

### Special Notes:
The reduction is percentual subtraction. Higher Levels will reduce the Reduction.
Level 1 would be -50%
Level 2 would be -25%