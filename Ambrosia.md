<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Food and Potions will turn into the best thing you've ever tasted.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 4           |
| Treasure:   | Yes         |
| Rarity:     | Rare        |
| Equipable:  | Food, Potion|
| Tradeable:  | True        |

***

### Formula: 

```
[SaturationGain] = Level (capped 20)
[SaturationDuration] = BaseTickDuration + (Ln((1+PlayerLevel*Level)^6 ) * DurationMultiplier) {Ticks}
```

|                                |             |
| ---                            | :-:         |
| BaseTickDuration               | 600         |
| DurationMultiplier             | 40          |

***

### Incompatible:
N/A

***

### Special Notes:
Will grant a Potion Effect that restores Saturation every 4 Ticks
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

## Effect:
Food and Potions will turn into the best thing you've ever tasted.

***

|             |             |
| ---         | :-:         |
| Max. Level: | 4           |
| Treasure:   | Yes         |
| Rarity:     | Rare        |
| Equipable:  | Food, Potion|
| Tradeable:  | True        |

***

### Formula: 

```
[SaturationGain] = Level (capped 20)
[SaturationDuration] = BaseTickDuration + (Ln((1+PlayerLevel*Level)^6 ) * DurationMultiplier) {Ticks}
```

|                                |             |
| ---                            | :-:         |
| BaseTickDuration               | 600         |
| DurationMultiplier             | 40          |

***

### Incompatible:
N/A

***

### Special Notes:
Will grant a Potion Effect that restores Saturation every 4 Ticks
</details>