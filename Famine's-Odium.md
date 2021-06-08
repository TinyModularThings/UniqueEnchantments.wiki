## Effect:
Will make the player randomly eat Food from the Inventory, regardless of your Hunger or Saturation.  
Food eaten this Way will have diminished Returns.  
If no Food is found in your Inventory, the Player will take damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Curse            |
| Rarity:     | Uncommon         |
| Equipable:  | Any Durability   |

***

### Formula: 

```
[Frequency] DurationPerItem * (1 - Log10(ItemWithEnchantment))  
[Hunger Value] Nourishment
[Saturation] SaturationPerLvL * Level
[Damage] Damage * Frequency
```

|                        |             |
| ---                    | :-:         |
| DurationPerItem        | 1200 Ticks  |
| Nourishment            | 25%         |
| SaturationPerLvL       | 20%         |
| Damage                 | 0.00625     |

***

### Incompatible:
N/A

*** 

### Special Notes:
Example Values -->
You got 3 Famine's Odium distributed on active slots (Armor, Main Hand, Off Hand).
Frequency: From 1200 Ticks --> To 627 Ticks
Saturation: 75%
Damage: 3.92