<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Decreases damage dealt, but increases Critical Damage for every consecutive Critical Hit

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes : Curse      |
| Rarity:     | Very_ Rare       |
| Equipable:  | Durability-based |
| Tradeable:  | False            |

***

### Formula: 

```
[Damage] *= DamageLossFactor^combinedLevel
[CritDamage] *= (1/[Damage]*CritDamageFactor)^(1+0.1*Counter*CounterMultiplier)
[AttackSpeed] *= log(10+Counter*CounterMultiplier)
[UseTime] /= log(10+Counter*CounterMultiplier)
```

|                        |             |
| ---                    | :-:         |
| DamageLossFactor       | 0.95        |
| CritDamageFactor       | 1.0         |
| CounterMultiplier      | 1.0         |

***

### Incompatible:
N/A

*** 

### Special Notes:
Dedicated for Doctor Mage
</details>