Certain stages in the game feature an effect which flattens all battle objects (fighters, weapons, enemies, and items) along the z-axis and, by extension, their collisions. This effect is applied to the following stages and their alternate forms:

- Hanenbow
- Dream Land GB
- Mute City SNES
- Flat Zone X
- Duck Hunt
- PAC-LAND
- Super Mario Maker

To clarify, this is not the same effect that the camera's [orthographic projection](https://en.wikipedia.org/wiki/Orthographic_projection) mode produces. That effect is used on 75 m, Dream Land GB, Balloon Fight, and Training. However, the two effects can be used in tandem as seen with Dream Land GB.

# Configuration

Create a new key–value pair under the `is_flat_stage` table, where the key is the internal stage name, and the value is a Boolean value determining if the stage will flatten all battle objects. Examples are given below:

```toml
[is_flat_stage]
Fzero_Mutecity3DS = false
```

```toml
[is_flat_stage]
Dolly_Stadium = true
```

## Recommended Extra Modifications

To conform with how stages with flattened battle objects are configured, it is recommended to change the following values in the stage's STPRM file:

- Set the value of `valid_range_z` to 0.1.
  - It is not yet known what this field represents.
- Increase the value of `near_clip`.
  - Smaller values may result in noticeable z-fighting when the camera is more distant from some character models, such as Meta Knight's eyes.
  - Be sure not to increase the value too much, as too large of values may result in substantial clipping when zooming the camera in towards the stage.

Likewise, undoing the effect should reconfigure the values as follows:

- Set the value of `valid_range_z` to 0.0.
- Adjust the value of `near_clip`.
  - A good default value is 2.0, but this value appears to vary based on the `far_clip` value and angle of view.
