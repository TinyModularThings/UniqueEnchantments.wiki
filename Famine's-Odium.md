## Effect:
Will make the player randomly eat Food from the Inventory, regardless of your Hunger or Saturation.  
Food eaten this Way will have diminished Returns.  
If no Food is found in your Inventory, the Player will take damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Curse            |
| Rarity:     | Uncommon         |
| Equipable:  | Any Durability   |
| Tradeable:  | True             |

***

### Formula: 

```
[Frequency] = BaseDuration * (1 - Log10(ItemWithEnchantment))
[HungerValue] = Nourishment * Log(2.8+(TotalEnchantmentLevel/16))
[Saturation] = SaturationPerLvL * Level * Log(2.8+(TotalEnchantmentLevel/16))
[Damage] = Damage * Frequency * Log(2.8+(TotalEnchantmentLevel/16))
```

|                        |             |
| ---                    | :-:         |
| DurationPerItem        | 1200 Ticks  |
| Nourishment            | 0.25        |
| SaturationPerLvL       | 0.20        |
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