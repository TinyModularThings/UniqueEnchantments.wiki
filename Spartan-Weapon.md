## Effect:
Deal % bonus magic damage when wielding a shield.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | Yes              |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe      |
| Tradeable:  | False            |

***

### Formula: 

```
[Damage] *= 1 + PercentualDamage * log((AttackDamage^2 / AttackSpeed) * Level) 
```

|                        |             |
| ---                    | :-:         |
| PercentualDamage       | 0.05        |

***

### Incompatible:
Berserker, Perpetual Strike

*** 

### Special Notes:
N/A