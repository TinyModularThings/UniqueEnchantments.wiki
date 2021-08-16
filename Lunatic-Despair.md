## Effect:
Receive a Damage Boost, also hurt yourself.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Curse            |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe, Tool, Bow, Hoe, Armor|
| Tradeable:  | False            |

***

### Formula: 

```
[DamageBoost] *= 1 + BonusPercentDamageDealt{Magic Damage}  * Log(2.8+TotalEnchantmentLevel)
[SelfDamage] -= PercentDamageDealtReceived{Weapon Damage} * Log(2.8+TotalEnchantmentLevel)
[SelfDamageMagic] = MagicDamageReceived{Magic Damage} * Log(2.8+TotalEnchantmentLevel)
```

|                        |             |
| ---                    | :-:         |
| BonusPercentDamageDealt| 0.20        |
| PercentDamageDealtReceived| 25%      |
| MagicDamageReceived    | 0.25        |

***

### Incompatible:
N/A

*** 

### Special Notes:
The self damage will consider your Armor, with the exception of the Magic Damage, which bypasses Armor.