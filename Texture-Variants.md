Texture variants give one of our mobs a different set of textures, like the Dodo Christmas texture or the feathered Dilophosaurus. A variant needs two parts:
- a **data pack** file that defines the variant and when it is applied
- a **resource pack** with its textures

## Data pack
Create the file `data/<namespace>/fossil/variants/<entity>/<variant>.json.`.
- `<mob>` is the internal name of the mob, e.g. `dodo` (see [Home](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki#basics)).
- `<variant>` becomes the variant's ID. It must be unique for this mob. Use lowercase letters and `_` instead of spaces.

```json
{
  "textureName": "festive",
  "hasBabyTexture": true,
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

| Field | Required | Description |
|---|---|---|
| `textureName`| yes | Used to find the texture files, see [Resource pack](#resource-pack)|
| `conditions`| yes | When the variant is applied. A variant can have several conditions. Each one is tested separately|
| `hasBabyTexture`| no | Babies use a separate texture. Default: `false`|
| `hasTeenTexture`| no | Teens use a separate texture. Default: `false`|
| `hasGenderTextures` | no | Males and females use separate textures. Default: `false`|
| `renderType`| no | How the texture is rendered, for example `entity_translucent` for see-through textures. See [Render types](#render-types). Default: the mobs normal render type |

## Conditions

### Name tag
Applied while the mob has this name. Renaming the mob removes it again. The name is case-sensitive.

```json
{
  "type": "nametag",
  "name": "Dinnerbone"
}
```

### Date
Has a `chance` to be applied when the mob spawns on the given date. Set `month`, `day` or both.

```json
{
  "type": "date",
  "month": 12,
  "day": 24,
  "chance": 0.5
}
```

| Field | Required | Description |
|---|---|---|
| `month`| `month` and/or `day` | 1 to 12. Without `day`, the whole month counts|
| `day`| `month` and/or `day` | 1 to 31. Without `month`, this day of every month counts|
| `chance`| no | 0 to 1. Default: 1 |
| `permanent` | no | Default: `true`: a mob that gets the variant keeps it forever. With `false` the variant is rolled again each time the mob is loaded, so it only shows on the date |

### Config
Applied while the given config option is enabled. Turning the option off removes the variant the next time the mob is loaded

```json
{
  "type": "config",
  "configKey": "featheredDilo"
}
```

Only boolean options work. The ones meant for variants are `featheredDilo`, `featheredCerato` and `featheredDryo`

### NBT
Applied when the mob is spawned from a spawn egg whose item NBT has this key set to `1b`. Put the key at the top level
of the item's NBT, not inside `EntityTag`. `/summon` can't apply it.

```json
{
  "type": "nbt",
  "key": "VariantXYZ"
}
```

Example spawn egg:
```
/give @p fossil:spawn_egg_dodo{VariantXYZ:1b}
```

### Priority
A mob can have one variant per condition type at the same time. The one with the highest priority is shown:

**Name tag > NBT > Date > Config**

The others are remembered. For example, a feathered Dilophosaurus that is named and later renamed falls back to its feathered texture.

## Resource pack
Put the textures in `assets/fossil/textures/entity/<mob>/`. The file names start with `<mob>_<textureName>`. Which suffix is used depends on the age of the mob and the flags you set:

| Mob | Flags | Texture |
|---|---|---|
| Baby | `hasBabyTexture` | `dodo_festive_baby.png` |
| Teen | `hasTeenTexture` | `dodo_festive_teen.png` |
| Adult (and teen without `hasTeenTexture`) | `hasGenderTextures` | `dodo_festive_male.png`, `dodo_festive_female.png` |
| Any other case | none | `dodo_festive.png` |

### Sleeping textures
Mobs that can sleep also close their eyes when they sleep, blink or are knocked out. That needs an extra texture with
`_sleeping` added to each texture name, e.g. `dodo_festive_sleeping.png` and `dodo_festive_baby_sleeping.png`. The sleeping texture is either:
- a full copy of the normal texture with closed eyes, or
- a smaller texture that only contains the head. Its top-left corner is the top-left corner of the heads area on the
  normal texture. This only works if the model's head bone has exactly one cube
Look at the sleeping textures of the mob in our jar to see which kind it uses

Mammoths, Elasmotheriums and Therizinosauruses also need a `_shaved` texture (e.g. `mammoth_festive_shaved.png`).

### Render types
`solid`, `cutout`, `cutout_mipped`, `translucent`, `entity_solid`, `entity_cutout`, `entity_cutout_no_cull`,
`entity_cutout_no_cull_z_offset`, `entity_translucent`, `entity_translucent_cull`, `entity_smooth_cutout`,
`entity_no_outline`, `entity_shadow`, `eyes`, `entity_glint`, `entity_glint_direct`

These are the vanilla render types with the same names. Some of those might not work

## Examples
All of our own variants are in the mod jar under `data/fossil/variants/`, for example:
- `dodo/festive.json`: date
- `dilophosaurus/feathered.json`: config, with baby and gender textures
- `tyrannosaurus/april.json`: date with `"permanent": false`
- `dodo/steve.json`: name tag
