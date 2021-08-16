## Effect:
Deals Bonus Damage against Skeletons and increases Looting(against Skeletons), if they are unarmored(Helmet excluded)

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Weapon, Axe      |
| Tradeable:  | True             |

***

### Formula: 

```
[Damage] *= 1 + Log10(1+BonusDamagePerLvL * Level)
[Looting] += Level + 1
```

|                        |             |
| ---                    | :-:         |
| BonusDamagePerLvL      | 0.15         |

***

### Incompatible:
N/A

*** 

### Special Notes:
The damage increase is percentual