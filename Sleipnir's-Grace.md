## Effect:
The Movement Speed of the ridden entity is steadily increasing, even further on Paths

***

|             |                  |
| ---         | :-:              |
| Max. Level: | 10               |
| Treasure:   | Yes              |
| Rarity:     | Rare             |
| Equipable:  | Horse Armor      |
| Tradeable:  | True             |

***

### Formula: 

```
[MovementSpeed] *= log10(10 + (TravelingStack/StackConsumer) * Level)
[BonusMovementSpeedOnPath] *= log10(10 + (TravelingStack/StackConsumer) * PathSpeedFactor)
[TravelingStackCap] = TravelingStackCap+Level
[TravelingStackPerTick] = Level * BuildUpScaling
```

|                        |             |
| ---                    | :-:         |
| StackConsumer          | 100         |
| TravelingStackCap      | 100.0       |
| BuildUpScaling         | 1.0         |
| PathSpeedFactor        | 5.0         |

***

### Incompatible:
N/A

*** 

### Special Notes:
The Bonus is lost, once the Player leaves the Mount.