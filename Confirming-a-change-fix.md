| It would be ideal if we could use integration tests like those [described by Henrik Kniberg](https://www.youtube.com/watch?v=TNkPE6NTNHQ) for mods. If you have a strategy for doing this that doesn't rely on solutions that upgrade out of band with the official Minecraft release, please reach out to me! |
| - |

The GitHub actions builds do not detect runtime issues with new game/launcher versions. In this case you many have to manually confirm a change. I use the following commands in command blocks to confirm the change:

1. Summon a villager (triple click to select all or use the copy button, it's a long line):
```
/summon minecraft:villager ~-1 ~ ~ {NoAI: 1, Gossips: [{Target: [I; 11111111, 22222222, 33333333, 44444444], Type: "major_positive", Value: 20}], LastGossipDecay: 3904L, Offers: {Recipes: [{maxUses: 12, sell: {count: 1, id: "minecraft:bookshelf"}, buy: {count: 9, id: "minecraft:emerald"}, priceMultiplier: 0.05f}, {maxUses: 12, buyB: {count: 1, id: "minecraft:book"}, sell: {components: {"minecraft:stored_enchantments": {levels: {"minecraft:fire_protection": 4}}}, count: 1, id: "minecraft:enchanted_book"}, buy: {count: 39, id: "minecraft:emerald"}, priceMultiplier: 0.2f}]}, VillagerData: {profession: "minecraft:librarian", level: 1, type: "minecraft:plains"}}
```

2. Print the villager gossip to confirm it only has the dummy gossip ID (`[I; 11111111, 22222222, 33333333, 44444444]`) and then has yours after interaction:
```
/tellraw @p {"nbt":"Gossips","entity":"@e[type=villager,limit=1,sort=nearest]"}
```

3. Dispatch of any spawned villagers:
```
/kill @e[type=villager]
```
