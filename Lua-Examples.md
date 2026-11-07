# Copyable example Lua scripts and how to use them

[← Documentation home](Home) · [API index](Reference-Api-Index)

All examples below are intentionally small and use documented active bindings. Copy a `.lua` file into the correct `assets/<your_namespace>/holdmyitems/<category>/` folder, then register it with `Loader:load` in your loader. These files are downloadable as part of the documentation ZIP.

| Example | Stage | Purpose |
|---|---|---|
| [`smooth_item_sway.lua`](Example-smooth-item-sway) | `item` | Smooth procedural counter that reacts to sprinting |
| [`per_hand_pendulum.lua`](Example-per-hand-pendulum) | `hand_relative` | Independent per-hand angular spring/pendulum |
| [`block_aim.lua`](Example-block-aim) | `hand_relative` | Read `ik.find` target and orient hand at lever |
| [`particle_pulse.lua`](Example-particle-pulse) | `hand` | Spawn a first-person particle on a one-tick event |
| [`keyframe_state_machine.lua`](Example-keyframe-state-machine) | `hand` | Blend idle/walk/run animation layers |

**Loader registration example**:

```lua
Loader:load("example:holdmyitems/item/smooth_item_sway.lua", "item")
Loader:load("example:holdmyitems/hand_relative/per_hand_pendulum.lua", "hand_relative")
```

### Caution

`block_aim.lua` demonstrates **a partial yaw-based pose**, not a complete bone IK implementation. `keyframe_state_machine.lua` requires clip sequences to be registered separately. Particle textures must exist in the enabled pack. For physics tuning, see [Tips & tricks](Guide-Tips-And-Tricks).
