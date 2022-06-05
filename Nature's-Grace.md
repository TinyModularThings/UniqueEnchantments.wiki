<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Standing near Flowers or Leaves will restore Health over time, as long as the Player didn't receive Damage recently.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Chestplate       |
| Tradeable:  | False            |

***

### Formula: 

```
[BlockFactor] = Unique Types of Logs<2>, Leaves<1> and Flowers<3>
[Healing] += Log(7.89 + Sqrt(BlockFactor)^Log(1+Level))-2
[Frequency] = BaseDuration / Ln(1.1 + Level) {Ticks}
```

|                        |             |
| ---                    | :-:         |
| BaseDuration           | 240         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:  
N/A
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

## Effect:
Standing near Flowers or Leaves will restore Health over time, as long as the Player didn't receive Damage recently.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 2                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Chestplate       |
| Tradeable:  | False            |

***

### Formula: 

```
[BlockFactor] = Unique Types of Logs<2>, Leaves<1> and Flowers<3>
[Healing] += Log(7.89 + Sqrt(BlockFactor)^Log(1+Level))-2
[Frequency] = BaseDuration / Ln(1.1 + Level) {Ticks}
```

|                        |             |
| ---                    | :-:         |
| BaseDuration           | 240         |

***

### Incompatible:
Ares Blessing

*** 

### Special Notes:  
N/A
</details>