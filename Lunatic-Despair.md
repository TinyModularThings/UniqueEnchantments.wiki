## Effect:
Receive a Damage Boost, also hurt yourself.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 1                |
| Treasure:   | Curse            |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe, Tool, Bow, Hoe, Armor|

***

### Formula: 

```
[DamageBoost] BonusPercentDamageDealt{Magic Damage} * ItemWithEnchantment
[SelfDamage] (PercentDamageDealtReceived{Weapon Damage} * ItemWithEnchantment) + (0.25{Magic Damage} * ItemWithEnchantment)
```

|                        |             |
| ---                    | :-:         |
| BonusPercentDamageDealt| 20%         |
| PercentDamageDealtReceived| 0.25%        |

***

### Incompatible:
N/A

*** 

### Special Notes:
The self damage will consider your Armor, with the exception of the Magic Damage, which bypasses Armor.