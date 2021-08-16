## Effect:
An improved Version of the Vanilla "Mending" Enchantment. It stores exceeding Experience in the Tool and will distribute thus Experience to active Items(Armor, MainHand, OffHand) which have either "Mending" or "Ender Mending" Enchantment.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | non-Armor Durability |
| Tradeable:  | False            |

***

### Formula: 

```
[EXPCollection] BaseEXPCollection + (BonusEXPCollectionPerLvL * Level)
[StorageCap] CapPerLvL * Level
```

|                         |             |
| ---                     | :-:         |
| BaseEXPCollection       | 55%         |
| BonusEXPCollectionPerLvL| 15%         |
| CapPerLvL               | 250         |

***

### Incompatible:
Mending, Infinity, Ender Marksmen, Warrior's Grace, Ecological

*** 

### Special Notes:
Can not be enchanted on Armor. However it will distribute the Experience to the Armor, if the Armor has Mending on it.
As of Durability Restoring, it uses Mending Calculation. If you have a Mod changing Vanilla Mending behaviour, this is affected as well.