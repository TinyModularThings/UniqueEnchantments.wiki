## Effect:
Every hit can either increase or decrease your damage dealt.  
Chance increases with PlayerLevel

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Bow, Axe, Hoe|

***

### Formula: 

```
[Damage] Log(3+(Level*((1+TargetArmor+TargetArmorToughness)*ArmorPercentage)))
[Chance] BaseChance+((Log(PlayerLevel^Level)*ChanceMult)/100)
```

|                        |             |
| ---                    | :-:         |
| ArmorPercentage        | 0.6         |
| BaseChance             | 0.5         |
| ChanceMult             | 3.258       |

***

### Incompatible:
Berserker, Alchemist's Grace, Mending, Ender Mending

*** 

### Special Notes:
This will either multiply or divide your Damage dealt.
Makes use of Chance above 100%.
100% Chance garantuees to increase once, an will then be rolled again with your remaining Chance.
e.g. A Player Level of 200, has a Chance of 1.3631 = 136.31%.
That means it will increase it once, and has a Chance of 36.31% to increase it again, or a 63.69% Chance to decrease the Damage.
Resulting in either 168.64% Damage if second roll failed, or 284.394% Damage if both succeed.