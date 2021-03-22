## Effect:
Hitting an Enemy will grant you Potion Effects.
Quantity & Quality scale with Level. 
Can also be triggered by mining.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Bow, Axe, Hoe |

***

### Formula: 

```
[Duration] BaseDuration * Level
[Potions] 
minecraft:regeneration;1;0;0.25;0.5
minecraft:speed;1;0;1.0;3
minecraft:haste;2;0;1.0;2
minecraft:speed;2;1;0.5;3.5
minecraft:resistance;3;0;1.0;1
minecraft:haste;3;1;0.5;3
minecraft:strength;4;0;1.0;1
minecraft:resistance;4;1;0.25;1.25
minecraft:strength;5;1;0.2;1.5
```

|                        |             |
| ---                    | :-:         |
| N/A                    | N/A         |

***

### Incompatible:
Warrior's Grace

*** 

### Special Notes:
All Effects are read from config, for full customization for Pack Devs.
Default Potions are: Regeneration, Speed, Haste, Resistance, Strength.