Some of our tags change how the mod behaves, so you can use them in a data pack to include content from other mods. 
Others only group our own content for things like recipes, advancements or the creative tab.

Tags are added like any other tag, for example `data/fossil/tags/items/cookable_eggs.json`. Keep `"replace": false` so you
add to our entries instead of removing them:

```json
{
  "replace": false,
  "values": [
    "examplemod:ostrich_egg"
  ]
}
```

## Tags that change behaviour

### Entity types
| Tag| Effect|
|---|---|
| `fossil:livestock` | Mobs that run away from aggressive prehistoric mobs (config option `animalsFearDinos`) |
| `fossil:mammal`| Mobs that can be implanted with a mammal embryo using the syringe|

### Blocks
| Tag | Effect |
|---|---|
| `fossil:unbreakable`| Blocks our mobs never break, even if they could otherwise break blocks (e.g. the Feeder) |
| `fossil:mood_bonus`| Plants near a mob improve its mood (e.g. ferns, flowers, cacti and our prehistoric plants) |
| `fossil:plantable_on_sand` | Prehistoric plants in this tag can also be placed on sand.|

### Items
| Tag | Effect |
|---|---|
| `fossil:sifter_inputs`| Items accepted by the Sifter that use the default sifter loot. See [Recipes](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/recipes#sifter)|
| `fossil:cookable_eggs`| Eggs that can be smelted, smoked or campfire-cooked into a Cooked Egg, or into a Fried Egg if Farmer's Delight is installed. |
| `fossil:fossil_saplings`| Shows a tree embryo in the Culture Vat|
| `fossil:dna_plants`| Shows a plant embryo in the Culture Vat|
| `fossil:dna_limbless`| Shows a limbless (fish) embryo in the Culture Vat|
| `fossil:dna_insects`| Shows an insect embryo in the Culture Vat|
| `fossil:meat_uncooked`| Raw meat dropped by our mobs turns into the mob's cooked meat if the mob dies while burning|
| `fossil:bio_goo_organics`| Items that can be used to craft Bio Goo (rotten flesh and mushrooms by default)|
| `fossil:sticky_binders`| Items that can replace slimeballs in the Culture Vat and Toy Ball recipes (slimeballs and tar drops by default)|
| `<namespace>:failuresaurus_variants/<name>` | Adds a Failuresaurus variant. See [Failuresaurus variants](#failuresaurus-variants)|

What our mobs eat is not controlled by tags but by food files. See [Food and Diets](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/foods-and-diets)

## Tags that group content
These tags are mainly used by our recipes, advancements and JEI/REI. Adding to them can make your items work in those recipes.

| Tag | Contents |
|---|---|
| `fossil:fossils`| Bio, plant, shale and tar fossils|
| `fossil:dna`| All DNA items|
| `fossil:embryos`| All mammal embryos|
| `fossil:bones_skull`, `fossil:bones_unique`| Skull and unique bones of each mob|
| `fossil:fossil_seeds`, `fossil:restored_seeds`| Fossilized and restored plant seeds|
| `fossil:bird_eggs`, `fossil:dino_eggs`, `fossil:fish_eggs`, `fossil:all_eggs`| Eggs by type, and all of them|
| `fossil:meat_uncooked`, `fossil:meat_cooked`| Raw and cooked meat of our mobs|
| `fossil:fish_uncooked`, `fossil:fish_cooked`| Raw and cooked fish of our mobs|
| `fossil:figurines` (block and item)| All figurines|
| `fossil:ancient_wood_logs`, `fossil:calamites_logs`, `fossil:cordaites_logs`, `fossil:mutant_tree_logs`, `fossil:palm_logs`, `fossil:sigillaria_logs`, `fossil:tempskya_logs` (block and item) | Logs and wood of each tree type|
| `fossil:bones_dna`, `fossil:meat_dna`, `fossil:dino_dna`, `fossil:fish_dna`, `fossil:embryo_dna`| DNA grouped by where it comes from. Unused, will likely be removed soon |

### Creative tab filters
Our creative tabs have filter buttons. Each button shows the items in one of these tags:
`fossil:filter_bones`, `fossil:filter_buckets`, `fossil:filter_building_blocks`, `fossil:filter_dna`, `fossil:filter_eggs`,
`fossil:filter_machines`, `fossil:filter_meat`, `fossil:filter_other`, `fossil:filter_park`, `fossil:filter_plants`,
`fossil:filter_tools`, `fossil:filter_trees`, `fossil:filter_unbreakable`, `fossil:filter_vases`, `fossil:figurines`

## Failuresaurus variants
When the Culture Vat fails, it spawns a Failuresaurus (in peaceful it drops Failuresaurus Flesh instead). Which one depends on the DNA in the vat. Every item tag whose path
starts with `failuresaurus_variants/` creates a variant: `examplemod:failuresaurus_variants/raptor` creates the variant
`examplemod:raptor`, and all DNA in that tag can turn into it. If an item is in more than one variant tag, one of them is
picked at random. DNA that is in no variant tag creates the `fossil:theropod` variant.

Our variants are `fossil:dodo`, `fossil:fish`, `fossil:flying`, `fossil:sauropod` and `fossil:theropod`.

A new variant also needs these files in a resource pack:
- `assets/<namespace>/geo/entity/failuresaurus_<name>.geo.json`
- `assets/<namespace>/animations/failuresaurus_<name>.animation.json` or `assets/<namespace>/animations/entity/failuresaurus_<name>.animation.json` (on 1.19.3+)
- `assets/<namespace>/textures/entity/failuresaurus/failuresaurus_<name>.png`

## Tags from other mods
We read and fill these common tags:

| Fabric | Forge |
|---|---|
| `c:eggs` | `forge:eggs` |
| `c:slime_balls` | `forge:slimeballs` |
| `c:glass_blocks` | `forge:glass` |

The slimeball tags are read through `fossil:sticky_binders`.

On Fabric we also add our items to `c:foods`, `c:swords`, `c:pickaxes`, `c:axes`, `c:shovels`, `c:hoes` and `c:water_buckets`.
