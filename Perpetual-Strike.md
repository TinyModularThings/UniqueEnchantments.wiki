## Effect:
With every consecutive Hit on the same target will increase your Damage. 

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | No               |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Axe, Hoe |
| Tradeable:  | True             |

***

### Formula: 

```
[FlatDamage] += ((1+((DamageBonusPerHit*HitCounter)/log(2.8+AttackSpeed))^1.4)-1)*Level*FlatDamageLevelScaling  
[PercentDamage] *= Log10(10 + ([FlatDamage]/log10(1+AttackDamage)) * PercentualDamageMultiplier)  
```

|                        |             |
| ---                    | :-:         |
| DamageBonusPerHit      | 0.1         |
| FlatDamageLevelScaling | 1.0         |
| PercentualDamageMultiplier | 1.83    |

***

### Incompatible:
Spartan Weapon

*** 

### Special Notes:
[PercentualDamage] increases ALL damage dealt percentually