## Effect:
The lower your Health, the higher your Damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | No               |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe      |

***

### Formula: 

```
[Damage] (MaxHealth / CurrentHealth) * PercentualDamage * Log10(Level + 1)
```

|                        |             |
| ---                    | :-:         |
| PercentualDamage       | 0.125       |

***

### Incompatible:
Swift Blade, Spartan Weapon

*** 

### Special Notes:
Value 'CurrentHealth' can not drop below 1.
Berserk increases your damage percentually bonus.
E.g. Having 5 HP Current, 20 HP Max, EnchantmentLvL 1, dealing 7 damage, would increase the overall damage dealt to 8.05 (7 base Damage + 1.05 bonus damage by Berserk)