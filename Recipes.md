Recipes for our machines are normal data pack recipes. Put them anywhere in `data/<namespace>/recipes/`. To change one of
ours, use the same path and name, e.g. `data/fossil/recipes/sifter/gravel.json`.

`input`, `fuel` and outputs use the vanilla formats: an ingredient is `{"item": "..."}` or `{"tag": "..."}`, or a list of them. All durations are in ticks (20 ticks = 1 second)

## Analyzer
Turns one input into one of several weighted outputs

```json
{
  "type": "fossil:analyzer",
  "input": {
    "item": "fossil:amber_chunk_dominican"
  },
  "outputs": [
    { "item": "minecraft:string", "weight": 10.0 },
    { "item": "minecraft:spider_eye", "weight": 9.0 },
    { "item": "fossil:fossil_sapling_palm", "weight": 1.0 }
  ],
  "total": 25.0,
  "duration": 200
}
```

| Field | Required | Description |
|---|---|---|
| `input` | yes | The analyzed item|
| `outputs` | yes | Possible results. Each has an `item`, a `weight` and optionally a `count`|
| `total` | no | If it is larger than the sum of all weights, the difference is the weight of getting nothing. Above: 5 in 25 give nothing |
| `duration` | no | Default: 200|

The chance of an output is `weight / total`

## Sifter
Same format as the Analyzer with `"type": "fossil:sifter"`. Default duration: 200

```json
{
  "type": "fossil:sifter",
  "input": {
    "item": "minecraft:gravel"
  },
  "outputs": [
    { "item": "minecraft:flint", "weight": 5.0 },
    { "item": "fossil:pottery_shard", "weight": 5.0 },
    { "item": "fossil:amber_chunk_dominican", "weight": 1.0 }
  ],
  "total": 100.0
}
```

To give an item the same results as sand and dirt, add it to the `fossil:sifter_inputs` [tag](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Tags) instead of writing a recipe

## Culture Vat
Turns DNA into an egg, embryo or plant. The Culture Vat accepts any [Culture Vat fuel](#machine-fuel)

```json
{
  "type": "fossil:culture_vat",
  "input": {
    "item": "fossil:acrocanthosaurus_dna"
  },
  "result": "fossil:egg_item_acrocanthosaurus",
  "duration": 6000
}
```

| Field | Required | Description |
|---|---|---|
| `input` | yes | The input item|
| `result` | yes | The ID of the resulting item |
| `duration` | no | Default: 6000|

## Worktable
Repairs or upgrades an item using a specific fuel

```json
{
  "type": "fossil:worktable",
  "input": {
    "item": "fossil:ancient_helmet"
  },
  "fuel": {
    "item": "fossil:relic_scrap"
  },
  "result": "fossil:ancient_helmet",
  "duration": 3000
}
```

| Field | Required | Description |
|---|---|---|
| `input` | yes | The input item|
| `fuel` | yes | The fuel this recipe needs. The item also needs a [Worktable fuel](#machine-fuel) recipe |
| `result` | yes | The ID of the resulting item|
| `duration` | no | Default: 300 |

## Machine fuel
How long a fuel item keeps a machine running is defined by fuel recipes. An item without a fuel recipe can't be used as fuel

```json
{
  "type": "fossil:culture_vat_fuel",
  "fuel": {
    "item": "fossil:bio_goo"
  },
  "duration": 6000
}
```

```json
{
  "type": "fossil:worktable_fuel",
  "fuel": {
    "item": "fossil:relic_scrap"
  },
  "duration": 300
}
```

| Field | Required | Description |
|---|---|---|
| `fuel` | yes | The fuel item(s).|
| `duration` | yes | How long one item burns |

## Crafting ingredients from tags
Some crafting recipes take any item from a tag so you can add more ingredients with a [tag](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Tags)
instead of writing a new recipe:

| Tag | Default items | Used by |
|---|---|---|
| `fossil:bio_goo_organics` | Rotten flesh, brown mushroom, red mushroom | Bio Goo |
| `fossil:sticky_binders` | Slimeball, tar drop, everything in `c:slime_balls` (Fabric) or `forge:slimeballs` (Forge) | Culture Vat, Toy Balls |
