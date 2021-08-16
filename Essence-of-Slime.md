## Effect:
You now are bouncy and won't land on ground normally. Instead you now bounce off the ground, until you are stable again. Fall Damage is now converted into Durability Loss.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | Yes              |
| Rarity:     | Very_Rare        |
| Equipable:  | Boots            |
| Tradeable:  | False            |

***

### Formula: 

```
[Durability] -= ((FallDistance-2)*DurabilityLossMultiplier)/(FeatherFallingLevel+Level) 
```

|                        |             |
| ---                    | :-:         |
| DurabilityLossMultiplier| 3          |

***

### Incompatible:
N/A

*** 

### Special Notes:
Will only bounce if FallDistance is above 1.5 Blocks