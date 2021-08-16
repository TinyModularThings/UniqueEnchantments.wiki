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
| Tradeable:  | True             |

***

### Formula: 

```
[WaitingTime] MinWaitingTime + [BlockFactor * NumBlocks / Level] {Ticks}
[BlockFactor] Ladder = 2.25, Scaffolding & Vines = 5.0, Default = 5.0
```

|                        |             |
| ---                    | :-:         |
| MinWaitingTime         | 10.0        |


***

### Incompatible:
Swift

*** 

### Special Notes:
N/A