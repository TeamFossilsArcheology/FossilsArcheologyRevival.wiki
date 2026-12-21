Our mobs only eat food they know. Items, blocks and mobs from other mods have to be registered with a data pack before our
mobs will eat them. Many popular mods are already supported, see [Mod Compatibility](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Mod-Compatibility)

## Diets
Every mob has a diet (see [Mob Data](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Mob-Data)). A diet is a set of food types:

| Diet | Eats |
|---|---|
| `CARNIVORE` | meat |
| `CARNIVORE_EGG` | meat, egg |
| `INSECTIVORE` | meat |
| `PISCI_CARNIVORE` | meat, fish |
| `PISCIVORE` | fish |
| `HERBIVORE` | plant |
| `OMNIVORE` | meat, plant, fish |
| `PASSIVE` | passive while standing on sand or dirt |

## Food files
Food files go in `data/<namespace>/fossil/food/` of your data pack. Use your own namespace, and choose any file name,
for example `data/mypack/fossil/food/bisons.json`. For example, we use `data/fossil/fossil/food/naturalist.json` for the builtin Naturalist compat.

One file can list entries for every food type: `meat`, `plant`,
`fish` and `egg`. Each food type can list `items`, `blocks` and `entities`:

```json
{
  "meat": {
    "items": [
      { "item": "examplemod:bison_steak" },
      { "item": "examplemod:bison_jerky", "value": 25 },
      { "tag": "examplemod:raw_meats" }
    ],
    "blocks": [
      { "block": "examplemod:meat_block", "value": 60 }
    ],
    "entities": [
      { "entity": "examplemod:bison" },
      { "entity": "examplemod:deer", "value": 40 },
      { "tag": "examplemod:prey", "value": 20 }
    ]
  },
  "egg": {
    "items": ["examplemod:bison_egg", "#examplemod:eggs"]
  }
}
```

All sections are optional. Each entry names either a single `item`, `block` or `entity`, or a `tag`. An entry without
a `value` can also be written as just the id, with a `#` in front of tags. Entries for content that doesn't exist are
ignored, so one pack can support a mod even if it is not installed.

### Removing entries
`remove` takes the same lists as the food types. `clear` removes every entry of the listed food types:

```json
{
  "clear": ["egg"],
  "remove": {
    "meat": {
      "items": ["minecraft:rotten_flesh"],
      "entities": ["#minecraft:raiders"]
    }
  }
}
```

A removed entity is no longer prey because of an entry, but the rules for [mobs without an entry](#mobs-from-other-mods) still apply to it.

### How files are combined
Files are applied one after another:
1. The entries the mod adds in code, such as our own meat and eggs.
2. All food files, from the lowest to the highest priority data pack. The files of one pack are applied in
   alphabetical order of their id, for example `mypack:fossil/food/a.json` before `mypack:fossil/food/b.json`.

A later entry changes the value of an earlier one. The only exception: a `tag` entry never changes the value of an entry
that names a single item, block or entity. `remove` and `clear` only remove what came before them, so a higher
priority pack can add the entry again. Within one file, `clear` comes first, then `remove`, then the new entries.

If several packs have a file with the same id, all of them are applied. Add `"replace": true` to ignore the versions in
lower priority packs. To turn off a food file of the mod or of another pack, add a file with the same id that only
contains `{ "replace": true }`.

The old format with one file per food type, `data/fossil/food/meat.json` still works for now. A file there replaces
the file with the same name in lower priority packs, like it did before. **This format will be replaced in the future**

### Values
`value` is the number of hunger points the food restores. For comparison: a fully fed Dodo has 50, a Tyrannosaurus 150.
The `maxHunger` of each mob is in its [mob data](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Mob-Data).

If `value` is left out, it is calculated:

| Entry | Default value |
|---|---|
| Edible item, or block whose item is edible | the item's nutrition × multiplier|
| Other item, block| fallback|
| Entity| width × height × 10 of the mob it attacks, so larger mobs give more food |

| Food type | Multiplier | Fallback |
|---|---|---|
| meat | 7| 20|
| plant | 5| 17|
| fish | 7| 10|
| egg | 7| 15|

An entity with a `value` scales it by size too: a baby that is half as wide and half as tall gives a quarter of the value.

This also works with tags. A `value` on a tag applies to everything in it.

The multiplier and fallback of a food type can be changed in `data/<namespace>/fossil/food_types/<type>.json`. Both
fields are optional. If several packs change the same food type, the highest priority pack wins:

```json
{ "multiplier": 10, "fallback": 25 }
```

## Where the values are used
- **Items** are eaten when players feed a mob by hand, when mobs find them on the ground, and when they are put into the Feeder
- **Blocks** are eaten by mobs straight from the world, for example herbivores eating leaves. This can be turned off with the config option `dinosEatBlocks`
- **Entities** are the mobs our carnivores, piscivores and omnivores will hunt

### Mobs from other mods
By default, our mobs will only hunt vanilla mobs and mobs from this mod. To let them hunt mobs from other mods, the config option `dinosEatModdedMobs` has to be enabled.
I might change this in the future, but I haven't decided yet

Mobs without an entry in any food file are handled like this:
- Meat eaters hunt any land animal.
- Fish eaters hunt any mob that lives in water.
```java
private static boolean isAquaticMob(LivingEntity entity) {
    return entity.canBreatheUnderwater() || entity instanceof WaterAnimal || entity instanceof Mob mob && mob.getNavigation() instanceof WaterBoundPathNavigation;
}
```
Add other mobs to the food files to make them prey, or to change how much food they give
