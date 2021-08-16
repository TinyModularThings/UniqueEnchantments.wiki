## Effect:
Deals bonus magic damage.  
Gains a stack for every slain 'higher being'.  
Reaping Cap is equal to Player Level.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Weapon, Axe, Bow, Hoe |
| Tradeable:  | False            |

***

### Formula: 

```
[BonusDamage] += Level * BonusDamagePerLvL + (ReapMultiplier * Level * Reaped)  
[ReapedCap] PlayerLevel
```

|                        |             |
| ---                    | :-:         |
| ReapMultiplier         | 0.005       |
| BonusDamagePerLvL      | 0.7         |

***

### Incompatible:
Sharpness, Ameliorated Sharpness, Spartan Weapon, Sage's Blessing, Mending, Ender Mending

*** 

### Special Notes:
With Player Level 200, the Player can gain 200 Reaped Stacks.
If the Player then proceeds to have a lower Level(say by Enchanting) the Reaped Stacks won't decrease, but can't increase unless the Level is high enough.  
Higher beings: Ender Dragon, Wither, Shulker, Ravager, Evoker, Elder Guardian