## Effect:
With every dmg received saves your current HP. With every heal or dmg received reverts a Portion

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Curse            |
| Rarity:     | Rare             |
| Equipable:  | Any              |
| Tradeable:  | True             |

***

### Formula: 

```
[Gain] += (OldHealth-CurrentHealth) * (1-(1/(log(2.8+TotalEnchantmentLevel))))
[ExperienceConsume] -= abs(max(OldHealth-CurrentHealth, DamageReceivedPreArmor))
```

|                        |             |
| ---                    | :-:         |
| N/A                    | N/A         |

***

### Incompatible:
N/A

*** 

### Special Notes:
N/A