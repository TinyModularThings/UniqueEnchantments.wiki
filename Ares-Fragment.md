## Effect:
Every Hit can either increase or decrease your Damage dealt.  
Chance increases with Player level but the tool consumes more durability

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 4                |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Weapon, Bow, Axe, Hoe|
| Tradeable:  | False            |

***

### Formula: 

```
[DamageFactor] = log(1+sqrt(PlayerLevel*Level^2)*(1+(EnemyArmor+EnemyToughness*2.5)*ArmorPercentage)) / (100*AttackSpeed)
[MaxRolls] = floor(sqrt(Level*PlayerLevel)*RollsLevelScaling)+ BaseRolls
[PosRolls] = Random(MaxRolls, 1)
[NegRolls] = MaxRolls - [PosRolls] 
[Damage] *= (1 * (1+[DamageFactor] * [PosRolls])) / (1+[DamageFactor] * [NegRolls]) 
[Durability] -= ceil((sqrt(abs(PosRolls-NegRolls) / (DurabilityReductionScaling^(1+(Level/100))) * (((PosRolls*DurabilityDistributionFactor^-1) - (NegRolls*DurabilityDistributionFactor)) / DurabilityAntiScaling))/AttackSpeed)
```

|                              |             |
| ---                          | :-:         |
| ArmorPercentage              | 0.6         |
| RollsLevelScalingMultiplier  | 1.0         |
| BaseRolls                    | 10          |
| DurabilityAntiScaling        | 11          |
| DurabilityReductionScaling   | 1.3         |
| DurabilityDistributionFactor | 0.6         |

***

### Incompatible:
Berserker, Alchemist's Grace, Mending, Ender Mending

*** 

### Special Notes:
This will either multiply or divide your Damage dealt.