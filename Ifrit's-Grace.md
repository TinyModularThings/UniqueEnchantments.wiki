## Effect:
Shift-Leftclicking an Anvil will consume all Lava/Magma related Blocks in your Inventory and store it as "Lava Power".

Mining a Block will consume "Lava Power", mining an Ore will consume even more. However drops will be smelted.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Tool             |

***

### Formula: 

```
[Consume] ceil(BlockMinedFactor * GaugeConsumption / Level)
```

|                        |             |
| ---                    | :-:         |
| GaugeConsumption       | 10          |
| BlockMinedFactor       | Block = 1 Ore = 5           |

***

### Incompatible:
Fortune, Silk Touch, Midas Blessing

*** 

### Special Notes:
Lava Bucket = 250 Lava Power

Magma Cream = 20 Lava Power