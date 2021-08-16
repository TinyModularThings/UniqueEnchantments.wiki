## Effect:
Lethal Damage will be converted into Durability Loss of the Chestplate.
However Magic & Fall Damage bypass it.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Chestplate       |
| Tradeable:  | False            |

***

### Formula: 

```
[Durability] -= DamageReceived * DurabilityDamage / Log(Level+1) 
```

|                        |             |
| ---                    | :-:         |
| DurabilityDamage       | 6           |

***

### Incompatible:
Nature's Grace

*** 

### Special Notes:
Elytra damage also might kill you.