## Effect:
Hitting an Enemy will grant you Potion Effects.
Quantity & Quality scale with Level.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Bow, Axe, Hoe |

***

### Formula: 

```
[Potions] "Potion; PotionStartOnEnchantmentLvL; PotionLvLPerEnchantLvL; BaseDuration, PotionLevelOnStart" [Read from config]
[Duration] BaseDuration * Level
```

|                        |             |
| ---                    | :-:         |
| N/A                    | N/A         |

***

### Incompatible:
Warrior's Grace

*** 

### Special Notes:
All Effects are read from config, for full customization for Pack Devs.
Default Potions are: Speed, Haste, Resistance, Strength.