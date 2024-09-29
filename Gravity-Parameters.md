While most stages throughout the franchise have a flat gravitational plane, only two stages simulate a small body with its own center of gravity. Those stages are Mario Galaxy and Windy Hill Zone.

# Configuration

Create a new key–value pair under the `gravity_param` table, where the key is the internal stage name, and the value is a sub-table specifying the gravity parameters, where:

- `is_gravity_normal` determines if the stage should assume a flat gravitational plane.
- `pos.x` determines the position of the custom center of gravity along the x-axis.
- `pos.y` determines the position of the custom center of gravity along the y-axis.

Examples are given below:

```toml
[gravity_param]
Mario_Galaxy = { is_gravity_normal = true }
```

```toml
[gravity_param]
Sonic_Windyhill = { pos.x = 0.0, pos.y = -50.0 }
```

```toml
[gravity_param]
Metroid_Kraid = { is_gravity_normal = false, pos.x = 0.0, pos.y = 0.0 }
```

## Recommended Extra Modifications

To conform with how the game configures stages with a custom center of gravity, it is recommended to change the shape of the [radar](https://www.ssbwiki.com/Radar) from a rectangle to a curved rectangle.

1. Open `ui/param/info/hud_param.prc` in a parameter editor.
2. Find the struct containing the target stage ID under the `stage_param_normal`, `stage_param_battle`, or `stage_param_end` list, depending on the form of the stage.
3. Change the value of `radar_shape` to `radar_shape_fan`.

Likewise, undoing the effect should reconfigure the value of `radar_shape` to `radar_shape_square`.

Regarding mod file distribution, keep in mind that this modification can result in file conflicts if two or more mods include this file. It may be wise to distribute the resulting mod file as a PRCX or PRCXML patch file to avoid this situation. A guide for creating a PRCX or PRCXML file can be found [here](https://github.com/Raytwo/ARCropolis/wiki/Param-Patching-(Features)).
