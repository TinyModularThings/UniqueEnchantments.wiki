<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
On climbable blocks, will move the player in the vertical direction looking

## Transcend:
Shift-rightclicking a climbable Block will teleport you the most upper Block after some seconds.  
You're not allowed to move meanwhile.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Transcending: | 100            |
| Treasure:   | Yes              |
| Rarity:     | Uncommon         |
| Equipable:  | ARMOR_LEGS       |
| Tradeable:  | True             |

***

### Formula: 

#### Normal
```
[Speed] = Fast as fuck boi   (Exact numbers still pending)
```

#### Transcended
```
[WaitingTime] MinWaitingTime + [BlockFactor * NumBlocks / Level] {Ticks}
[BlockFactor] Ladder = 2.25, Scaffolding & Vines = 5.0, Default = 5.0
```

|                        |             |
| ---                    | :-:         |
| MinWaitingTime         | 10.0        |


***

### Incompatible:
N/A

*** 

### Special Notes:
N/A
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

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
</details>