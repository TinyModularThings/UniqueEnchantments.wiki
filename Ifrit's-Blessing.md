## Effect:
Hitting a burning Entity will deal additional damage. Bonus is doubled if you are burning as well.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 5           |
| Treasure:   | No          |
| Rarity:     | Common      |
| Equipable:  | Chestplate  |
| Tradeable:  | True        |

***

### Formula: 

```
[Damage] *= 1 + BaseDamageBonus * log(2.8 + DamageBonusPerLvL * Level)
```

|                           |             |
| ---                       | :-:         |
| BaseDamageBonus           | 0.2         |
| DamageBonusPerLvL         | 0.6         |

***

### Incompatible:
Berserker

***

### Special Notes:
N/A