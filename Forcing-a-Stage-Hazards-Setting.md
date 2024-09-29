Sometimes, stage mods are designed around a specific stage hazards setting, consequently requiring that setting to work correctly or work as the mod creator intended.

stage_config allows a mod creator to guarantee the behavior of a stage resulting from a particular stage hazards setting. This may be used as a substitute for [`discard_stage_code`](<https://github.com/ThatNintendoNerd/stage_config/wiki/Discarding-Stage-Code>), where a mod creator wants to retain the behavior of a stage but does not want a different stage hazards setting to interfere with the functionality of the mod.

# Configuration

Create a new key–value pair under the `gimmick_param` table, where the key is the internal stage name, and the value is a sub-table specifying the stage hazards parameters, where `is_gimmick` is a Boolean value determining if stage hazards are enabled. Examples are given below:

```toml
[gimmick_param]
Wario_Madein = { is_gimmick = false }
```

```toml
[gimmick_param]
WufuIsland = { is_gimmick = true }
```
