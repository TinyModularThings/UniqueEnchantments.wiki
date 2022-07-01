## Effect:
Throwing a Trident will accelerate time around the area of impact. Trident has to be stationary to keep effect active. 

***

|             |             |
| ---         | :-:         |
| Max. Level: | 100         |
| Equipable:  | Trident     |

***

### Formula: 

```
[TickInterval] = ceil(BaseTickTime/((Difficulty+1)*(LocalDifficulty+1)))
[TickBonus] += max(1,floor(-0.5+sqrt(0.25+AttackDamage*Level*TickBonusScaling)))
```

|                        |             |
| ---                    | :-:         |
| BaseTickTime           | 433 Ticks   |
| TickBonusScaling       | 1.0         |

***

### Catalysts:
```
16x Heart of the Sea
128x Obsidian
6x Sponge
4x Potion(Speed, 2)
4x Block of Netherite
2x Enchanted Golden Apple
```

### Bases
```
Soul Speed [3]
Efficiency [5]
Channeling [1]
Mending [1]
```

### Calculation:
``floor(CollectiveLevel/Num°Bases) ``
***

### Incompatible:
N/A

***

### Special Notes:
N/A


Just to remember:
This is Enchantment has to be obtained by "Apex Enchanting".  
For that you need a Beacon of at lest Tier 3. Places 5 Chests around the Beacon Block (North, South, West, East, Up).  
On top Chest you want to place your Item to enchant in Slot 1, and the "Bases" in the other slots.  
On side Chests you want to place the "Catalysts", those have to be in ALL 4 Chests each.  