## Effect:
Gain Knockback Resistance, in exchange for Speed.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 4           |
| Treasure:   | No          |
| Rarity:     | Common      |
| Equipable:  | Chestplate  |
| Tradeable:  | True        |

***

### Formula: 

```
[Resistance] += KnockbackResistancePerLvL * Level
[MovementSpeed] *= ((1-MovementSpeedLossPerLvL)^Level -1)
```

|                           |             |
| ---                       | :-:         |
| KnockbackResistancePerLvL | 0.25        |
| MovementSpeedLossPerLvL   | 0.05        |

***

### Incompatible:
N/A

***

### Special Notes:
N/A