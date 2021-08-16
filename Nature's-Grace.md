## Effect:
Standing near Flowers or Leaves will restore Health over time, as long as the Player didn't receive Damage recently.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Chestplate       |
| Tradeable:  | False            |

***

### Formula: 

```
[Healing] BaseHealing + (BonusHealingPerLvL * Level)
[Frequency] BaseDuration / Log(Level + 1.1) {Ticks}
```

|                        |             |
| ---                    | :-:         |
| BaseHealing            | 0.6         |
| BonusHealingPerLvL     | 0.2         |
| BaseDuration           | 240         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:  
N/A