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
[Replenishment] BaseNourishment + Level * BonusNourishment * Random(Looting + 1)
[Saturation] Level * Bonus SaturationPerLvL * (Random(Fortune/Looting + 1) + 1)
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