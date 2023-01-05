<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Grants you more Health.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | No               |
| Rarity:     | Rare             |
| Equipable:  | Armor            |
| Tradeable:  | False            |

***

### Formula: 

```
[Health] += ln(1+level*(BaseValue+PlayerLevel*LevelScaling))
```

|                        |             |
| ---                    | :-:         |
| BaseValue              | 0.0         |
| LevelScaling           | 1.0         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:
The increase is in HP, not Heart.
Health in percent bonus
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

## Effect:
Grants you more Health.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 5                |
| Treasure:   | No               |
| Rarity:     | Rare             |
| Equipable:  | Armor            |
| Tradeable:  | False            |

***

### Formula: 

```
[Health] *= log10(100+(BaseFactorPerLevel*Level)+(PlayerLevel*LevelScaling)^(1/3))-1
```

|                        |             |
| ---                    | :-:         |
| BaseFactorPerLevel     | 5.0         |
| LevelScaling           | 1.0         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:
The increase is in HP, not Heart.
Health in percent bonus
</details>