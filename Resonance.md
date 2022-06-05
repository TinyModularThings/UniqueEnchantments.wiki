<details>
<summary>1.16+ Post-Transcended Update</summary>

## Effect:
Shift-Rightclicking will cause you to resonate with nearby Ores, giving you an Indicator of their location but has to stabilize again. Using this again while the Item stabilizes you'll take Damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | No               |
| Rarity:     | Uncommon         |
| Equipable:  | Tools            |
| Tradeable:  | False            |

***

### Formula: 

```
[Range] = BaseRange + sqrt(RangePerLvL*Level*sqrt(PlayerLevel))
[Cooldown] = CooldownValue
[Damage] -= 0.5*CounterWhileUnavaiable {MagicDamage}
```



|                         |             |
| ---                     | :-:         |
| BaseRange               | 5.0 Blocks  |
| RangePerLvL             | 0.6 Blocks  |
| CooldownValue           | 400 Ticks   |
***

### Incompatible:
N/A

*** 

### Special Notes:
Plays a Sound at the Ores location.  
If you have [Treasurer's Eyes](https://github.com/TinyModularThings/UniqueEnchantments/wiki/Treasurer%27s-Eyes) equipped, it'll show you their location.
</details>


<details>
<summary>Legacy 1.12.2 & 1.14.4 </summary>

## Effect:
Shift-Rightclicking will cause you to resonate with nearby Ores, giving you an Indicator of their location but has to stabilize again. Using this again while the Item stabilizes you'll take Damage.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | No               |
| Rarity:     | Uncommon         |
| Equipable:  | Tools            |
| Tradeable:  | False            |

***

### Formula: 

```
[Range] = BaseRange + sqrt(RangePerLvL*Level*sqrt(PlayerLevel))
[Cooldown] = CooldownValue
[Damage] -= 0.5*CounterWhileUnavaiable {MagicDamage}
```



|                         |             |
| ---                     | :-:         |
| BaseRange               | 5.0 Blocks  |
| RangePerLvL             | 0.6 Blocks  |
| CooldownValue           | 400 Ticks   |
***

### Incompatible:
N/A

*** 

### Special Notes:
Plays a Sound at the Ores location.  
If you have [Treasurer's Eyes](https://github.com/TinyModularThings/UniqueEnchantments/wiki/Treasurer%27s-Eyes) equipped, it'll show you their location.
</details>