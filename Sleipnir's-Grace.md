## Effect:
The Movement Speed of the ridden entity is steadily increasing.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Uncommon         |
| Equipable:  | Weapon, Axe, Bow |

***

### Formula: 

```
[MovementSpeed] log10(1 + (TravelingDuration / MomentumLimiter) * Level)
[TravelingDurationCap] DurationCap + (MovementGaugePerLevel * Level)
```

|                        |             |
| ---                    | :-:         |
| MomentumLimiter        | 16          |
| DurationCap            | 1.0         |
| MomentumGaugePerLvL    | 2.0         |

***

### Incompatible:
N/A

*** 

### Special Notes:
The Bonus is lost, once the Player leaves the Mount.