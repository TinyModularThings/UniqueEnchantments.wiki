## Effect:
The lower your Health, the higher your Damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | No               |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe      |
| Tradeable:  | True             |

***

### Formula: 

```
[Damage] *= 1 + (1-(CurrentHealth/MaxHealth)) * PercentualDamage * Log10(Level+1)
```

|                        |             |
| ---                    | :-:         |
| PercentualDamage       | 0.503       |

***

### Incompatible:
Swift Blade, Spartan Weapon

*** 

### Special Notes:
Value 'CurrentHealth' can not drop below 1.