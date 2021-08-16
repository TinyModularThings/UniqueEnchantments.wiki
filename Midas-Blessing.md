## Effect:
Shift-Leftclicking an Anvil will consume all of your Gold in your Inventory.

Mining an oreGem, will consume Gold, but increase the drops.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Tool             |
| Tradeable:  | False            |

***

### Formula: 

```
[Consume] (GaugeConsumption + Level * ConsumptionScaling)^2 / Level
[Drops] 1x + Level
```

|                        |             |
| ---                    | :-:         |
| GaugeConsumption       | 1           |
| ConsumptionScaling     | 1.0         |

***

### Incompatible:
Fortune, Silk Touch

*** 

### Special Notes:
N/A