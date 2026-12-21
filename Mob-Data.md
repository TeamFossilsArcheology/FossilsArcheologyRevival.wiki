The base stats of each prehistoric mob are defined in `data/fossil/entity_info/<mob>.json`. A data pack can override a
file to change a mob's health, speed, size, growth time, diet and more

Most values that have a `Base` and a `Max` version scale with age: a newborn uses `Base`, an adult uses `Max`, and growing
mobs use values in between. Speeds are the exception, see [Attributes](#attributes)

```json
{
  "ai": {
    "activity": "DIURNAL",
    "attacking": "DROP",
    "climbing": "NONE",
    "moving": "WALK",
    "response": "AGGRESSIVE",
    "taming": "GEM"
  },
  "attributes": {
    "damageBase": 2.0,
    "damageMax": 16.0,
    "healthBase": 15.0,
    "healthMax": 60.0,
    "speedMin": 0.1,
    "speedBase": 0.15,
    "speedMax": 0.25,
    "armorBase": 0.0,
    "armorMax": 7.0,
    "knockBackResistanceBase": 0.0,
    "knockBackResistanceMax": 1.0
  },
  "riding": {
    "canBeRidden": true,
    "moveCamera": false
  },
  "adultAgeDays": 12,
  "teenAgeDays": 5,
  "breaksBlocks": true,
  "diet": "CARNIVORE",
  "maxHunger": 150,
  "maxPopulation": 2,
  "eggScale": 1.25,
  "scaleBase": 0.25,
  "scaleMax": 2,
  "orderItem": "fossil:skull_stick"
}
```

## General
| Field | Required | Default | Description |
|---|---|---|---|
| `scaleBase` | yes | | Model and hitbox scale of a newborn |
| `scaleMax` | yes | | Model and hitbox scale of an adult |
| `eggScale` | no | 1 | Scale of the mobs egg |
| `teenAgeDays` | yes | | Age in Minecraft days when the mob stops being a baby |
| `adultAgeDays` | yes | | Age in days when the mob is an adult and stops growing|
| `diet` | no | `PASSIVE` | What the mob eats. See [Food and Diets](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Food-and-Diets#diets)|
| `maxHunger` | yes | | Hunger of a fully fed mob|
| `maxPopulation` | no | 15 | When this many mobs of the same type are nearby, the mob stops breeding and its mood drops |
| `breaksBlocks` | no | `false` | Whether the mob breaks blocks in its way when it is in a bad mood. Also needs the config option `dinosBreakBlocks` and the `mobGriefing` game rule |
| `orderItem` | yes | | The item owners use to give the mob orders |
| `turnSpeedMax` | no | from size | Max turn speed of an adult in degrees per tick |
| `turnSpeedBase` | no | `turnSpeedMax` | Max turn speed of a newborn in degrees per tick. Only used together with `turnSpeedMax`|

## Attributes
Every attribute except `speedMin`, `sprintMod` and the swim speeds is required

| Field | Description |
|---|---|
| `healthBase`, `healthMax` | Max health |
| `damageBase`, `damageMax` | Attack damage |
| `armorBase`, `armorMax` | Armor points |
| `knockBackResistanceBase`, `knockBackResistanceMax` | Knockback resistance (0 to 1) |
| `speedMin`, `speedBase`, `speedMax` | Walking speed. Unlike the other attributes it scales with the mob *scale*: `speedMin` at `scaleBase`, `speedBase` at scale 1 and `speedMax` at `scaleMax`. `speedMin` defaults to `speedBase` |
| `sprintMod` | Sprint speed multiplier. Default: 1.4|
| `swimSpeedMin`, `swimSpeedBase`, `swimSpeedMax` | Swimming speed, scaled the same way. Default: the walking speeds|

## Riding
| Field | Default | Description |
|---|---|---|
| `canBeRidden` | `false` | Whether a tamed adult can be ridden|
| `moveCamera` | `false` | Whether the rider's camera moves with the mob. Used for really large mobs |

## AI
These values describe how the mob behaves. However, most behaviour is built into the code. `response`, `activity` or `taming` usually work

| Field | Default | Options |
|---|---|---|
| `activity` | `BOTH` | `DIURNAL` (sleeps at night), `NOCTURNAL` (sleeps during the day), `BOTH`, `NO_SLEEP` |
| `response` | `CALM` | `CALM`, `SCARED`, `TERRITORIAL`, `AGGRESSIVE`, `WATER_AGGRESSIVE`, `WATER_CALM` |
| `taming` | `NONE` | `IMPRINTING`, `FEEDING`, `GEM`, `AQUATIC_GEM`, `NONE` |
| `attacking` | `BASIC` | `BASIC`, `KNOCK_UP`, `GRAB`, `TAIL_SWING`, `CHARGE`, `DROWN`, `DROP`, `STOMP`, `JUMP`, `NONE` |
| `moving` | `WALK` | `WALK`, `FLIGHT`, `AQUATIC`, `SEMI_AQUATIC`, `WALK_AND_GLIDE` |
| `climbing` | `NONE` | `NONE`, `ARTHROPOD` |

## Notes
- Hitboxes are separate files in `data/fossil/hitboxes/`, see [More Hitboxes](https://github.com/DarkPred/MoreHitboxes/wiki).
