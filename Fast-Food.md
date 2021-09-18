## Effect:
Living Animals/Passives wont drop anything but therefore replenish Hunger.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Bow, Axe |
| Tradeable:  | True             |

***

### Formula: 

```
[Replenishment] = (BaseNourishment + (Level * BonusNourishmentPerLvL) + (Random(Looting + 1) * BonusNourishmentPerLvL)) * (1+isTargetBurning)
[Saturation] = (Level * BonusSaturationPerLvL + (Random(Looting + 1) * BonusSaturationPerLvL)) * (1+isTargetBurning)
```

|                        |             |
| ---                    | :-:         |
| BaseNourishment        | 2           |
| BonusNourishmentPerLvL | 1           |
| BonusSaturation        | 2           |

***

### Incompatible:
Sage's Blessing

*** 

### Special Notes:
This Enchantment can profit from Looting.
'Random()' will roll randomly between 0 and the Value inside.