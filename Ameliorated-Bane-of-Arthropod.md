<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
An improved Version of the Vanilla "Bane of Arthropod" Enchantment, with increase Damage and slow against Arthropod.

## Transcend  
Arthropod take increased damage proportional to current health of target

***

|             |             |
| ---         | :-:         |
| Max. Level: | 5           |
| Transcending:| 200         |
| Treasure:   | Yes         |
| Rarity:     | Rare        |
| Equipable:  | Weapon, Axe, Hoe |
| Tradeable:  | False       |

***

### Formula: 
#### Normal
```
[Damage] += Level * BonusDamagePerLevel
[Slow] BaseDuration + DurationPerLevel * Level {Ticks}
```
#### Transcended
```
[Damage] += pow(TargetCurrentHealth, TranscendedDamageExponent)
```


|                        |             |
| ---                    | :-:         |
| BonusDamagePerLevel    | 3.0         |
| BaseDuration           | 40          |
| SlowDurationPerLevel   | 15          |
| TranscendedDamageExponent | 0.25     |
***

### Incompatible:
Bane of Arthropod, Sharpness, Smite, Ameliorated Sharpness, Ameliorated Smite

***

### Special Notes:
N/A
</details>

<details>
<summary>Legacy 1.12.2 & 1.14.4</summary>

## Effect:
An improved Version of the Vanilla "Bane of Arthropod" Enchantment, with increase Damage and slow against Arthropod.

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
#Normal
```
[Damage] += Level * BonusDamagePerLevel
[Slow] BaseDuration + DurationPerLevel * Level {Ticks}
```

|                        |             |
| ---                    | :-:         |
| BonusDamagePerLevel    | 3.0         |
| BaseDuration           | 40          |
| SlowDurationPerLevel   | 15          |
***

### Incompatible:
Bane of Arthropod, Sharpness, Smite, Ameliorated Sharpness, Ameliorated Smite

***

### Special Notes:
N/A
</details>