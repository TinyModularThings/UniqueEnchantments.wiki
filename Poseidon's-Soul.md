## Effect:
Throwing a Trident against an Aquatic Resource replicates it, in exchange for experience.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Trident          |

***

### Formula: 

```
[Amount] Level
[ExpConsume] Log10(BaseConsumption^Level)
Blocks = [
Coral Blocks,
Sea Pickle,
Lily Pad
]
```

|                        |             |
| ---                    | :-:         |
| BaseConsumption        | 16          |

***

### Incompatible:
N/A

*** 

### Special Notes:
The Loot is affected by Fortune.  
Will generate with every throw.  
The List of Blocks that can be replicated can be configured.  
However adding a single entry will only accept the configured Entries and no Longer accept Defaults.  
Defaults are: Coral Blocks, Sea Pickle & Lily Pad.