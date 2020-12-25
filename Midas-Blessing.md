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

***

### Formula: 

```
[Consume] BaseGaugeConsumption + ceil(GaugeConsumptionByLvL / Level) 
[Drops] 1x + Level
```

|                        |             |
| ---                    | :-:         |
| BaseGaugeConsumption   | 2           |
| GaugeConsumptionByLvL  | 6           |

***

### Incompatible:
Fortune, Silk Touch, Ifrit's Grace

*** 

### Special Notes:
N/A