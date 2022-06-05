<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Lethal Damage will be converted into Durability Loss of the Chestplate.
However Magic & Fall Damage bypass it.

## Transcend:
Fall Damage no longer bypasses it

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 3                |
| Transcending: | 200            |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | Chestplate       |
| Tradeable:  | False            |

***

### Formula: 

```
[Durability] -= DamageReceived * DurabilityDamage / Ln(1+Level) 
```

|                        |             |
| ---                    | :-:         |
| DurabilityDamage       | 6           |

***

### Incompatible:
Nature's Grace, Vitae

*** 

### Special Notes:
Elytra damage also might kill you.
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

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
[Durability] -= DamageReceived * DurabilityDamage / Ln(1+Level) 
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
</details>