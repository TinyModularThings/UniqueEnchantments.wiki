<details>
<summary>1.16+ Post-Transcended Update </summary>

## Effect:
An improved Version of the Vanilla "Smite" Enchantment, with increase Damage and slow against Undead.

## Transcend:
Undead take increased damage proportional to current health of target

***

|             |             |
| ---         | :-:         |
| Max. Level: | 5           |
| Transcending: | 200       |
| Treasure:   | Yes         |
| Rarity:     | Rare        |
| Equipable:  | Weapon, Axe, Hoe |
| Tradeable:  | False       |

***

### Formula: 

#### Normal
```
[Damage] += Level * BonusDamagePerLevel
```
#### Transcended
```
[Damage] += pow(TargetCurrentHealth, TranscendedDamageExponent)
```

|                        |             |
| ---                    | :-:         |
| BonusDamagePerLevel    | 3.0         |
| TranscendedDamageExponent|0.25       |

***

### Incompatible:
Bane of Arthropod, Sharpness, Smite, Ameliorated Bane of Arthropod, Ameliorated Sharpness

*** 

### Special Notes:
N/A
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4</summary>

## Effect:
An improved Version of the Vanilla "Smite" Enchantment, with increase Damage and slow against Undead.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 5           |
| Treasure:   | Yes         |
| Rarity:     | Rare        |
| Equipable:  | Weapon, Axe, Hoe |
| Tradeable:  | False       |

***

### Formula: 

```
[Damage] += Level * BonusDamagePerLevel
```

|                        |             |
| ---                    | :-:         |
| BonusDamagePerLevel    | 3.0         |

***

### Incompatible:
Bane of Arthropod, Sharpness, Smite, Ameliorated Bane of Arthropod, Ameliorated Sharpness

*** 

### Special Notes:
N/A
</details>


