## Effect:
Continued mining will further increase your Mining Speed per Block mined. Accelerates faster with higher Levels. 

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Tool             |
| Tradeable:  | True             |

***

### Formula: 

```
[MiningSpeed] *= Log10(10+((BlocksMined * MiningSpeedMultiplier) / Level)) 
[BlocksMinedCap] = BaseBlocksMinedCap*Level^2
[BlocksMinedStack] = Level
```

|                        |             |
| ---                    | :-:         |
| MiningSpeedMultiplier  | 0.575       |
| BaseBlocksMinedCap     | 3           |

***

### Incompatible:
N/A

*** 

### Special Notes:
BlocksMined and BlocksMinedCap cant got beyond 65535