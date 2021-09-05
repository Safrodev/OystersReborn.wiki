“The sea is everything. It covers seven-tenths of the terrestrial globe. Its breath is pure and life-giving. It is an immense desert place where man is never lonely, for he senses the weaving of Creation on every hand. It is the physical embodiment of a supernatural existence... For the sea is itself nothing but love and emotion. It is the Living Infinite, as one of your poets has said. Nature manifests herself in it, with her three kingdoms: mineral, vegetable, and animal. The ocean is the vast reservoir of Nature.”  ― Jules Verne

# Overview
Oysters (blemished only) are found throughout the oceans on sand floors (also sand is the only block that oysters can latch onto in the world). They can also be crafted with 9 Nautilus shells. Through breeding and mutation, you can create oysters that produce resource pearls to craft into all different kinds of resources. Current resources: bone meal, coal, stone, dirt, wood, sand, string, quartz, iron, gold, diamond, lapis, emerald, redstone, glowstone, ender pearl. Still adding more types..

Both Oysters and Oyster Baskets must be waterlogged in order to produce pearls. (they have to be under water)

## Oyster Grades
Not all oysters are the same quality. the three tiers of natural oysters are:

* Blemished- Naturally spawns. Blemished Oysters are used to mutate: bone meal, coal, dirt, stone, wood, string, sand. 9 blemished pearls in a crafting table make 1 clean pearl

* Clean - clean oysters can be mutated by adding clean pearls to a basket with any blemished grade oysters. Clean Oysters are used to mutate: iron, lapis, redstone, glowstone, quartz. 9 clean pearls in a crafting table make 1 flawless pearl

* Flawless - flawless oysters can be mutated by adding flawless pearls to a basket with any clean grade oysters. Flawless oysters are used to mutate: gold, diamond, emerald, ender pearl.

## Oyster Breeding
Oyster Breeding is the mechanic of creating more oysters of the same type. In order to breed oysters, you need to add at least a stack of two oysters to the oyster basket. The RNG for a successful breed is a configurable number % plus any additional oysters you have. so the chance for a successful breed is `4% + number of oysters`. Since a stack of oysters is 8, the best chance you have of breeding is 11% by default (4% + 6 extra oysters). The mutationChance config option allows you to change this number. Make sure to leave the mutation slot empty, otherwise it might try to trigger a mutation which would fail a breed chance

## Oyster Mutation
Oyster Mutation is the mechanic of creating new breeds of oysters. To mutate an oyster, you need to add at least a stack of two oysters to the oyster basket plus a resource item that you are attempting to breed into the mutation slot. Using the same RNG mechanics as breeding it will use the `_mutationChance_ value + stack size` to attempt to mutate an oyster into a resource oyster of the item in the mutator slot. Regardless if successful or not, the mutation attempt will consume the resource item

## Oyster Pearls
Oyster pearls are the product of time in an oyster. the config values baseOysterPearlGenTime and baseOysterBasketPearlGenTime are the base time that an oyster needs to produce a pearl either in the world or in an oyster basket. when stacked, Oysters cultivate pearls much faster. The math comes out to essentially: `baseTime / oysterCount * .6`. So a full stack of oysters in a basket is almost 5 times faster at producing pearls than an oyster on its own.

## Blocks and Items
**Pearl Blocks** - Decorative blocks (for now) of each type of natural pearl. can be crafted back to pearls. handy for large storage of pearls

**Pearl Necklace** - item that when in your players inventory, will give you the Conduit Power effect.

**Pearly Diamond** - crafting a diamond surrounded by flawless pearls creates a pearly diamond

**Pearly Iron Ingot** - crafting an iron ingot surrounded by clean pearls creates a pearly iron ingot

**Pearly Shears** - pearly iron can make pearly shears. better shears that can also break coral reef blocks

**Pearly Iron Tools** - a better version of iron tools that give haste 2 under water

**Pearly Diamond Tools** - a better version of diamond tools that give haste 2 under water

**Pearly Iron Sword** - a better version of an iron sword that gives strength 2 under water

**Pearly Diamond Sword** - a better version of a diamond sword that give strength 2 under water as well as when wearing a full suit of pearly diamond armor, right clicking the sword executes riptide

**Pearly Iron Armor** - Better than iron armor

**Pearly Diamond Armor** - When fully equipped right clicking Pearly Diamond Sword can execute riptide

## Config Options
_baseOysterPearlGenTime_ - average time it takes an oyster to generate a pearl

_baseOysterBasketPearlGenTime_ - average time it takes an oyster inside an oyster basket to generate a pearl (1 oyster. not an oyster stack)

_baseOysterBasketPearlMutateTime_ - average time it takes oysters in an oyster basket to attempt to mutate

_mutationChance_ - chance that a mutation will succeed into a new resource oyster