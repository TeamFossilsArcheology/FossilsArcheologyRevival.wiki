# Tags
## Custom Tags
Here you will find a non-exhaustive list of our [tags](https://forge.gemwire.uk/wiki/Tags).

### EntityType:
- `fossil:livestock`: Mobs that should run away from aggressive dinosaurs
- `fossil:mammal`: Mobs that can be implanted with an embryo
### Block:
- `fossil:unbreakable`: Blocks that can't be broken by dinosaurs (e.g. Feeder)
### Item:
- `fossil:filter_bones`: Creative tab filter
- `fossil:filter_dna`: Creative tab filter
- `fossil:filter_eggs`: Creative tab filter
- `fossil:filter_meat`: Creative tab filter
- `fossil:filter_plants`: Creative tab filter
- `fossil:filter_trees`: Creative tab filter
- `fossil:filter_unbreakable`: Creative tab filter
- `fossil:filter_vases`: Creative tab filter
- `fossil:figurines`: Creative tab filter
- `fossil:fossil_saplings`: Culture Vat embryo
- `fossil:dna_insects`: Culture Vat embryo
- `fossil:dna_limbless`: Culture Vat embryo
- `fossil:dna_plants`: Culture Vat embryo
- `fossil:cookable_eggs`: Used as input in the cooked egg recipe
- `fossil:sifter_inputs`: Used as input in the default sifter recipe

## Forge vs Fabric Tags
Fabric tags used in the project: `c:eggs`, `c:slime_balls`, `c:glass_blocks`\
Forge tags used in the project: `forge:eggs`, `forge:slimeballs`, `forge:glass`

## Food/Diet values
Because F&A mobs have different diets unknown food items and entities from other mods cannot be eaten. That's why we've added a system that allows you to register these items via datapacks.

First create a `<diet>.json` file (Available are `egg.json`, `fish.json`, `meat.json` and `plant.json`)

```json
{
  "items": [
    {
      "item": "minecraft:beef" //If this is a foot item the nutrition value * a multiplier will be used. Otherwise a default value is used
    },
    {
      "item": "minecraft:rabbit_foot"
      "value": 7
    },
    {
      "tag": "c:fish" //All items in this tag will be added
    }
  ],
  "entities": [
    {
      "entity": "examplemod:exampleentity" //No value provided so it will be calculated at runtime based on the mobs hitbox size
    },
    {
      "entity": "betteranimalsplus:boar"
      "value": 30
    },
    {
      "tag": "examplemod:exampletag" //All entities in this tag will be added
    }
  ]
}
```
Finally add these files to `data/fossil/food/...` (just like how tags are added to `data/fossil/tags/...`).

# Recipes

## Analyzer Recipe Template

```json
{
  "type": "fossil:analyzer",
  "input": {
    "item": "namespace:input" //Can also be a tag
  },
  "outputs": [
    {
      "item": "namespace:result_a",
      "weight": 50.0
    },
    {
      "item": "namespace:result_b",
      "weight": 50.0
    }
  ]
}
```
## Culture Vat Recipe Template

```json
{
  "type": "fossil:culture_vat",
  "input": {
    "item": "namespace:input"
  },
  "fuel": {
    "item": "fossil:bio_goo"
  },
  "result": "namespace:result",
  "duration": 6000, //In ticks
  "fuelDuration": 6000 //In ticks. Can be omitted. Default is 6000
}
```
## Sifter Recipe Template

The input can also be added to the `fossil:sifter_inputs` tag for the default outputs
```json
{
  "type": "fossil:sifter",
  "input": {
    "tag": "namespace:input"
  },
  "outputs": [
    {
      "item": "namespace:result_a",
      "weight": 50.0
    },
    {
      "item": "namespace:result_b",
      "weight": 50.0
    }
  ]
}
```
## Worktable Recipe Template

```json
{
  "type": "fossil:worktable",
  "input": {
    "item": "namespace:input"
  },
  "fuel": {
    "item": "namespace:fuel"
  },
  "result": "namespace:result",
  "duration": 3000, //In ticks
  "fuelDuration": 300 //In ticks. Can be omitted. Default is 300
}
```

# Models & Animations

GeckoLib models and animations are mostly client side and can be replaced but beware that the server will expect
different animation lengths and names and that changing these can lead to issues or crashes.


