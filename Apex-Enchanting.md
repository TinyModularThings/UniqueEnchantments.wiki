To get Enchantments from the [[Apex Module \ Addon]] you need to do a "Fusion Crafting".  
That requires 1 Beacon (stacked) and 5 Chests.  
The Chests have to be placed on all open sides of the Beacon.  
In the top Chest, you place the item you want to enchant in the first slot. The other Slots are filled with the "Bases", it will only take enchantments used in the process and you can place multiple books with the same Enchantments in there, all will benefit to the result.  
  
The side chests will then be filled with the "Catalysts", the items listed as "Catalysts" have to be in ALL 4 chests!!!  
  
The default item to then start the process is the End Crystal.  
<img src="https://user-images.githubusercontent.com/25128633/176736881-580ed8c2-a04f-4dab-a8ac-1dd63533d361.png"  width="500" height="500"/>  
  
  
  
You can also add custom recipes, for e.g. Unbreaking Level 5 crafting :)  
This is an example file, that should cover all cases  
```
{
    "type": "uniqueapex:fusion",
    "ingredients": [
        {
            "input": { "item": "minecraft:heart_of_the_sea" },
            "amount": 1
        },
        {
            "input": { "item": "minecraft:obsidian" },
            "amount": 128
        },
        {
            "input": { "item": "minecraft:sponge" },
            "amount": 6
        },
        {
            "input":{
                "type": "forge:nbt",
                "item": "minecraft:potion",
                "nbt": { "Potion": "minecraft:strong_swiftness"}
            },
            "amount": 4
        },
        {
            "input":{"item":"minecraft:netherite_block"},
            "amount": 4
        },
        {
            "input": { "item": "minecraft:enchanted_golden_apple" },
            "amount": 2
        }
    ],
    "enchantments": [
        { "type": "minecraft:soul_speed", "level": 3 },
        { "type": "minecraft:efficiency", "level": 5 },
        { "type": "minecraft:channeling", "level": 1 },
        {"type": "minecraft:mending", "level": 1 }
    ],
    "lock": true,
    "output": "uniqueapex:aeons_fragment",
    "output_mode": "average"
}
```  
However lets go through it!  
``"ingredients"`` are your "Catalysts" these are the items that have to be in all Side Chests.  
``"enchantments"`` are your "Bases" these are the enchantments that have to be in the Upper Chest, alongside the item to enchant(which is always in first slot)
``"lock"`` if set to true, it will lock the item from being used again in an Fusion Enchanting, there are however mechanics to remove the lock again  
``"output"`` the enchantment that should be created  
``"output_mode"`` the calculation mode, options are:
- sum(collective level of Bases, e.g. ``1+2+3+4 = 10``)
- average(the average level of Bases, e.g. ``(3+2+3+4)/4 = 3``)
- max(the lowest level of a Base used, e.g. ``2+3+4+4 = 2``)
- mul(levels of Bases multiplied, e.g. ``1*2*3*4 = 24``)