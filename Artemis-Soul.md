## Effect:
Shift-rightclick to consume ender-related items. Killing an Entity, saves its Soul in the Tool. The more Souls there the bigger the overall yields. However once in a while the Tool needs to feast, having ender-related items stored can temporarily feed the Tool, if none left it'll feast on Souls.

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 7                |
| Treasure:   | Yes              |
| Rarity:     | Very_rare        |
| Equipable:  | WEAPON, Tool, Bow, Crossbow |
| Tradeable:  | False            |

***

### Formula: 
```
[SoulsCap] = max(sqrt(PlayerLevel*SoulsCapScaling)*SoulCapFactor, SoulsBaseCap) 
[SoulReaping] += log10(10+(Random(Looting)+1)*Level*SoulReapingScaling*PlayerLevel)
[SoulsRemainOnDecay] *= (-1/(Level+1))+1
[EnergyConsume] -= ceil(sqrt(level))
[Drops] += log10(1+HigherSoul*Level)
[Experience] *= log10(100+(Level*sqrt((HigherSouls * HigherSoulsExperienceScaling)+(MobSouls * MobSoulExperienceScaling)^2))) 
```
|                        |             |
| ---                    | :-:         |
| BaseBleedingDuration   | 200 Ticks   |
| BleedingDurationPerLvL | 20 Ticks    |
| BaseBleedingRange      | 3 Blocks    |
| BleedingRangePerLvL    | 1 Block     |
| BaseDashDuration       | 50 Ticks    |
| BaseDashDuration       | 50 Ticks    |
SoulsBaseCap = 625
SoulsCapScaling = 1.0
SoulsCapFactor = 44
SoulReapingScaling = 1.0
MobSoulsDropScaling = 1.0
TotalSoulsExperienceScaling = 1.0
MobSoulExperienceScaling = 1.0
ConversionMap {
```
  EnderPearl = 840
  EyeOfEnder = 1440
```
}
***

### Incompatible:
N/A

*** 

### Special Notes:
Cooldown of 20 ticks after end of dash