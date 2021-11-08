## Effect:
Shifting will change between Modes. When active you can no longer fall.
This consumes Durability per second.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Boots            |
| Tradeable:  | False            |

***

### Formula: 

```
[Duration] = (BaseDuration + BonusDurationPerLvL * Level)*((3+LevitationLevel)*hasLevitation + 1) {Ticks}
[DurabilityLoss] = (20*sqrt(level))/(1+LevitationLevel)
```

|                        |             |
| ---                    | :-:         |
| BaseDuration           | 8           |
| BonusDurationPerLvL    | 28          |

***

### Incompatible:
N/A

*** 

### Special Notes:
N/A