Texture variants can be used to apply a different set of textures to one of our mobs like for example the Dodo christmas texture or the feathered variants.

# The server side files: 
1. Create a [data pack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) in the `fossil` namespace.
2. Create a new text file with the following file path `data/fossil/variants/<entityname>/<variantid>.json`.
    > `<entityname>` is the internal name of the mob and can be found in many other asset files

    > `<variantid>` will be the id of your variant and should be unique. Be sure to use lowercase and `_` instead of spaces
3. Add the required fields to the json file. For now the only required field is the `textureName` which will be used to find the texture files.
    > Optional fields like `hasBabyTexture` are false by default
```json
{
  "textureName": "festive", //Looking for /textures/entity/dodo/dodo_festive.png & dodo_festive_sleeping.png
  "hasBabyTexture": true, //dodo_festive_baby.png (w/ sleeping)
  "hasTeenTextures": true //dodo_festive_teen.png (w/ sleeping)
  "hasGenderTextures": true //dodo_festive_male.png & dodo_festive_female.png (w/ sleeping)
}

```

4. Add one or more conditions to your variant. In game these conditions will be applied with a fixed priority (NameTag > Nbt > Date > Config)
    > multiple conditions can be added and all will be tested
```json
{
  "textureName": "festive",
  "conditions": [
    {
      "type": "date",
      "month": 12,
      "day": 24,
      "chance": 0.5
    },
    {
      "type": "date",
      "month": 12,
      "chance": 0.05
    }
  ]
}
```

5. 

## Conditions

### Date
The date variant will be applied on spawn with a specific chance but only on the set date. It is possible to only set the `month` or `day` but at least one of them is required.

Requires `"type": "date"`
```json
{
{
  "type": "date",
  "month": 12,
  "day": 24, //Specifically the 24th of december
  "chance": 0.5
},
{
  "type": "date",
  "month": 12, //Any day in december
  "chance": 0.05
}
```

### Config
The config variant will be applied on world load when the given config option is enabled. The required `configKey` can be found [here](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/blob/573f95a869ee75b8b1105a2d52b5abf3ecd9490d/common/src/main/java/com/github/teamfossilsarcheology/fossil/config/FossilConfig.java).

Requires `"type": "config"`
```json
{
  "type": "config",
  "configKey": "featheredDilo"
}
```

### NameTag
The name tag variant will be applied whenever a mob is named with a name tag. The required `name` field is case sensitive but formatting is excluded.

Requires `"type": "nametag"`
```json
{
  "type": "nametag",
  "name": "Dinnerbone"
}
```

### Nbt
The name tag variant will be applied whenever a mob is spawned with a custom [nbt](https://minecraft.wiki/w/NBT_format#Data_types) value. The value from the required `nbtKey` field will be used as key and a value of 1 in the data tag is expected.

Requires `"type": "nbt"`
```json
{
  "type": "nbt",
  "nbtKey": "VariantXYZ"
}
```
# The client side files:
1. Create a [resource pack](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack) in the `fossil` namespace.
2. Add your texture files to the following file path `assets/fossil/textures/entity/<entityname>/<entityname>_<texturename>.png`.
    > `<entityname>` is the internal name of the mob and can be found in many other asset files

    > `<texturename>` has to match the name in the data file
3. A `<entityname>_<texturename>_sleeping.png` texture is always required. For the other texture options the name would be `<entityname>_<texturename>_baby_sleeping.png` etc

## Addtional info
Each mob will remember 1 variant per condition type to prevent cases where a special variant will be lost when a less important one is set.