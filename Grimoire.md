## Effect:
Improves Enchantments the more knowledge you get.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 5           |
| Treasure:   | Yes | Curse |
| Rarity:     | Rare        |
| Equipable:  | Any Enchantable |
| Tradeable:  | False       |

***

### Formula: 

```
[EnchantmentLevel] += floor(log((1+PlayerLevel)*Level)*LevelScaling-StepSkip) 
```

|                        |             |
| ---                    | :-:         |
| StepSkip               | 5.0         |
| LevelScaling           | 0.9         |

***

### Incompatible:
Mending, Ender Mending

***

### Special Notes:
This adds Levels on other Enchantments applied on the Items (including Curses)
However, an Item that has this Enchantment can not despawn, burn, be disenchanted or enchanted(Anvil). And when SOMETHING holds it, the Enchantment will recognize it, as it's Owner. Using an Item with this Enchantment and it doesnt recognize you, will hurt you. It can recognize Mobs. 
It displays the Levels it adds in bottom right corner of slot. 