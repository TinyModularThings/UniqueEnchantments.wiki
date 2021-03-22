## Effect:
Standing near Flowers or Leaves will restore Health over time, as long as the Player didnt receive Damage recently.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Chestplate       |

***

### Formula: 

```
[Healing] BaseHealing + [BonusHealingPerLvL * Level)
[Frequency] Sqrt(BaseDuration / Level)
```

|                        |             |
| ---                    | :-:         |
| BaseHealing            | 0.6         |
| BonusHealingPerLvL     | 0.2         |
| BaseDuration           | 100         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:  
Frequency is in seconds.