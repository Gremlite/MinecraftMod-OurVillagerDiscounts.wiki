| It would be ideal if we could use integration tests like those [described by Henrik Kniberg](https://www.youtube.com/watch?v=TNkPE6NTNHQ) for mods. If you have a strategy for doing this that doesn't rely on solutions that upgrade out of band with the official Minecraft release, please reach out to me! |
| - |

The GitHub actions builds do not detect runtime issues with new game/launcher versions. In this case you many have to manually confirm a change. I use the following commands in command blocks to confirm the change:

1. Summon a villager (triple click to select all or use the copy button, it's a long line):
```
/summon minecraft:villager ~-1 ~ ~ {NoAI: 1, Brain: {memories: {"minecraft:job_site": {value: {pos: [I; 0, 0, 0], dimension: "minecraft:overworld"}}}}, HurtByTimestamp: 0, Attributes: [{Base: 48.0d, Modifiers: [{Amount: -0.032482928072404466d, Operation: 1, UUID: [I; -199116547, -35634146, -1301923554, -885970822], Name: "Random spawn bonus"}], Name: "minecraft:generic.follow_range"}, {Base: 0.5d, Name: "minecraft:generic.movement_speed"}], FoodLevel: 0b, Invulnerable: 0b, FallFlying: 0b, ForcedAge: 0, Gossips: [{Target: [I; 11111111, 22222222, 33333333, 44444444], Type: "major_positive", Value: 20}], PortalCooldown: 0, AbsorptionAmount: 0.0f, LastRestock: 0L, FallDistance: 0.0f, DeathTime: 0s, Xp: 0, LastGossipDecay: 6288L, HandDropChances: [0.085f, 0.085f], PersistenceRequired: 0b, UUID: [I; -1733125368, -633452727, -1242426942, 1973511578], Age: 0, Motion: [0.0d, -0.0784000015258789d, 0.0d], Health: 20.0f, LeftHanded: 0b, Air: 300s, OnGround: 1b, Offers: {Recipes: [{maxUses: 12, buyB: {count: 1, id: "minecraft:book"}, sell: {components: {"minecraft:stored_enchantments": {levels: {"minecraft:impaling": 5}}}, count: 1, id: "minecraft:enchanted_book"}, buy: {count: 31, id: "minecraft:emerald"}, priceMultiplier: 0.2f}, {maxUses: 12, sell: {count: 1, id: "minecraft:bookshelf"}, buy: {count: 9, id: "minecraft:emerald"}, priceMultiplier: 0.05f}]}, HandItems: [{}, {}], RestocksToday: 0, ArmorDropChances: [0.085f, 0.085f, 0.085f, 0.085f], Pos: [-5.5d, -60.0d, -5.5d], Fire: -1s, ArmorItems: [{}, {}, {}, {}], CanPickUpLoot: 1b, VillagerData: {profession: "minecraft:librarian", level: 1, type: "minecraft:plains"}, HurtTime: 0s, Inventory: []}
```

2. Print the villager gossip to confirm it only has the dummy gossip ID (`[I; 11111111, 22222222, 33333333, 44444444]`) and then has yours after interaction:
```
/tellraw @p {"nbt":"Gossips","entity":"@e[type=villager,limit=1,sort=nearest]"}
```

3. Dispatch of any spawned villagers:
```
/kill @e[type=villager]
```
