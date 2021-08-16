## Effect:
If an arrow Hits a target, the bow will replenish a certain amount of durability and the arrow will return to the User.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Bow              |
| Tradeable:  | False            |


***

### Formula: 

```
[Replenishment] += floor(DurabilityPerHit * log(2.8+Level))
```

|                        |             |
| ---                    | :-:         |
| DurabilityPerHit       | 2           |

***

### Incompatible:
Mending, Infinity, Ecological

*** 

### Special Notes:
Will also return tipped arrows(probably also modded arrows).