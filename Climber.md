## Effect:
Shift-rightclicking a climbable Block will teleport you the most upper Block after some seconds.  
You're not allowed to move meanwhile.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Uncommon         |
| Equipable:  | ARMOR_LEGS       |

***

### Formula: 

```
[WaitingTime] MinWaitingTime + [BlockFactor * NumBlocks / Level]
[BlockFactor] Ladder = 0.1, Scaffolding & Vines = 0.25, Default = 0.25
```

|                        |             |
| ---                    | :-:         |
| MinWaitingTime         | 0.5         |


***

### Incompatible:
Swift

*** 

### Special Notes:
N/A