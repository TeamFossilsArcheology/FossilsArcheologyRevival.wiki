To add alternative textures instead of replacing the default ones, see [Texture Variants](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Texture-Variants)

## Textures
Mob textures are in `textures/entity/<mob>/`:

| File | Used for |
|---|---|
| `<mob>_baby.png` | Babies |
| `<mob>_teen.png` | Teens (only some mobs)|
| `<mob>_male.png`, `<mob>_female.png` | Adults, and teens of mobs without a teen texture|
| `<mob>_<...>_sleeping.png` | Closed eyes for sleeping, blinking and knocked out mobs. See [Sleeping textures](https://github.com/TeamFossilsArcheology/FossilsArcheologyRevival/wiki/Texture-Variants#sleeping-textures). |
| `<mob>_skeleton.png` | The skeleton that can be built from bones|
| `<mob>_<...>_shaved.png` | Sheared Mammoths, Elasmotheriums and Therizinosauruses|

Look at the files in our repo to see which ones a mob uses. Keep the same texture size and UV layout, otherwise the texture won't fit the model

## Models and animations
Our mobs use [GeckoLib](https://github.com/bernie-g/geckolib) models made in Blockbench:

| File | Contents |
|---|---|
| `geo/entity/<mob>.geo.json` | The model|
| `animations/<mob>.animation.json` | The animations|
| `animation_data/<mob>.json` | Movement speed of the walk and run animations |

Models and animations are client side and can be replaced, but the server still expects certain names. Changing them can make mobs look broken

### Bones the mod uses
- `head`, `neck`, `tail` (optionally numbered, like `neck1`, `tail2`): these chains are turned by code so the mob can look around and its tail follows when it turns. The body bones between them are turned a little too
- `pitch_root`: tilts the whole body when swimming or flying up and down
- A `head` bone (or a bone with `eyes` in its name) that has exactly one cube can use a small sleeping texture
- Bones ending in `_hitbox`: hitboxes follow these bones during animations. Removing them makes the hitboxes static
- `rider_pos`: where the rider sits. This can also be a riding mob like the Velociraptor
- `eat_pos`: where food particles appear
- `grab_pos`: where a grabbed target is held

### Animation names
The mod picks animations by name, so new and replaced animations need names that follow these rules

**Categories:** an animation is put in a category if the last part of its name (after `animation.<mob>.`) contains the category word:
`idle`, `walk`, `run`/`sprint`, `swim`, `swim_fast`, `fly`, `fly_fast`, `glide`, `dive`, `brake`, `climb`, `attack`, `eat`,
`sleep`, `sit`, `knockout`, `fall`, `beached`. When a category is empty, the mob uses a related one (`sit` falls back to `sleep` and then `idle`)

**Variants for a situation:** names that contain `_baby`, `_water` or `_air` are only used for babies, in water or while flying.
For example, a mob with `idle` and `idle_water` uses `idle_water` while swimming

**Random choice:** if a category has several animations, one is picked at random. To make some more likely, end the
name with `_<number>_<weight>`, e.g. `idle_1_20` and `idle_2_80`. The default weight is 1.

**Ignored animations:** names that contain `!` or `demo` are never played by the mod.

### Additive animations
Some of our animations run on top of each other. The `eat` and `attack` animations play on different controllers from the movement and idle animations.
In practice this means that they should move as little of the body bones as possible

### Animation lengths
The server has its own list of animation lengths in the data file `data/fossil/animations/<mob>.animation.json`. If you
change the length of an animation or add new ones, override that file with a data pack too:

```json
{
  "animations": {
    "animation.tyrannosaurus.attack": {
      "animation_length": 1.5,
      "action_delay": 0.8
    },
    "animation.tyrannosaurus.idle": {
      "animation_length": 12,
      "loop": true
    }
  }
}
```

(In practice the server only really uses the attack and eat animation lengths)

| Field | Description |
|---|---|
| `animation_length` | Length in seconds. Must match the client animation |
| `loop` | Same as the client animation |
| `action_delay` | Seconds after the start when the attack hits |
| `uses_attack_box` | Whether the attack uses attack hitboxes |

### Movement speed
`animation_data/<mob>.json` stores how many blocks per second a movement animation is made for. The mod speeds up or
slows down the animation to match how fast the mob is actually moving, which stops feet from sliding:

```json
{
  "animations": {
    "animation.tyrannosaurus.walk": {
      "blocks_per_second": 1.2
    }
  }
}
```

### Sounds and particles in animations
Animations can trigger these sound keyframes:

| Sound | Effect |
|---|---|
| `call` | The mob's ambient sound |
| `step` | A footstep sound of the block below |
| `eat` | Eating sound (eat animations only) |
| `flap` | Wing flap sound (flying mobs only) |
| `flop` | Fish flop sound out of water (aquatic mobs only) |

And these particle keyframes:

| Particle | Effect |
|---|---|
| `eat` | Food particles at `eat_pos` (eat animations only) |
| `land` | Block particles below the mob (leaping mobs only) |

## Sounds
Sound events are defined in `sounds.json`. Our mob sounds are in `sounds/prehistoric/`. Replace the `.ogg` files or override `sounds.json` like for vanilla sounds

## Dinopedia
The description of each mob in the Dinopedia is in `dinopedia/<language>/<mob>.txt`, e.g. `dinopedia/en_us/dodo.txt`. If a language has no file for a mob, the US English one is used.

## Translations
All other text is in the normal language files, `lang/<language>.json`. Most of our translations are provided by community members on [Crowdin](https://crowdin.com/project/fossils-and-archeology-revival)
