## Effect:
Consume Gems to increase Mining Speed for Blocks with high Hardness

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | No               |
| Rarity:     | Rare             |
| Equipable:  | Pickaxe          |

***

### Formula: 

```
[MiningSpeed] BaseMiningSpeedBonus + (AdditionalMiningSpeedBonus * Level)
[StackConversion] ConsumedItemFactor * Level
ConsumedItemFactor = [
Diamond = 8
Emerald = 2
Quartz = 1
]
```

|                        |             |
| ---                    | :-:         |
| BaseMiningSpeedBonus   | 225%        |
| AdditionalMiningSpeedBonus| 125%     |

***

### Incompatible:
N/A

*** 

### Special Notes:
The minimum Hardness for this to work is 20 Hardness.
The First Vanilla Block that has this Hardness(or higher) is the "Ender Chest" with '22.5'.
[Here](https://minecraft.fandom.com/wiki/Module:Hardness_values) is a List of Block Hardness.