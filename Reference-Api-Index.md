# Lua API index — every binding and registered function

[← Documentation home](Home) · [API index](Reference-Api-Index)

The table below is a **source-derived inventory** of each class in `com.holdmylua.source.bindings` and the Lua name available in the active script environment. A stub or an unregistered helper is not callable by default.

| Java class | Lua global | Page | Registered keys / members |
|---|---|---|---|
| `Context` | `context` | [Reference](Lua-Context) | `swingProgress`, `equipProgress`, `isLeft`, `isMain`, `hand`, `deltaTime`, `mainHandSwingProgress`, `offHandSwingProgress`, `mainHandSwitchEvent`, `offHandSwitchEvent`, `interact`, `blockBreaking`, `step`, `steps`, `firstStep`, `swingMHand`, `swingOHand`, `swingedMainHand`, `swingedOffHand`, `interactedMainHand`, `interactedOffHand` |
| `Debug` | `stub` | [Reference](Lua-Debug-Stub) | `(none)` |
| `DebugBinding` | `debug` | [Reference](Lua-Debug) | `out`, `id`, `set`, `remove`, `clear` |
| `Easings` | `easings` | [Reference](Lua-Easings) | `easeInSine`, `easeOutSine`, `easeInOutSine`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `cubicEase`, `easeInQuart`, `easeOutQuart`, `easeInOutQuart`, `easeInQuint`, `easeOutQuint`, `easeInOutQuint`, `easeInExpo`, `easeOutExpo`, `easeInOutExpo`, `easeInCirc`, `easeOutCirc`, `easeInOutCirc`, `easeInBack`, `easeOutBack`, `easeInOutBack`, `easeInElastic`, `easeOutElastic`, `easeInOutElastic`, `easeOutBounce`, `easeInBounce`, `easeInOutBounce` |
| `Ik` | `ik` | [Reference](Lua-Ik) | `find`, `findButton`, `getPoint`, `solveHand`, `yaw`, `pitch`, `unclampedDistance`, `applyHand`, `world`, `view`, `normal`, `viewNormal`, `eye`, `distance`, `blockId`, `blockX`, `blockY`, `blockZ`, `pressed`, `x`, `y`, `z` |
| `ItemBinding` | `item` | [Reference](Lua-Item) | `getComponents`, `isDisabled`, `setSwingSpeed`, `renderAsBlock`, `getSpearData`, `canDismount`, `canKnockBack`, `canDamage`, `hitImpact`, `getUseAction`, `getAttackDamage`, `isOf`, `isIn`, `isBlockInTag`, `getId`, `getName`, `isEmpty`, `isChargedCrossbow`, `isBlock`, `isLantern`, `isEnchanted` |
| `ItemReg` | `items` | [Reference](Lua-Items) | `setSwingSpeed`, `getAllByTag`, `getAllByBlockTag`, `getAllByUseAction` |
| `Keybind` | `stub` | [Reference](Lua-Keybind-Stub) | `(none)` |
| `MathHelper` | `jmath` | [Reference](Lua-Jmath) | `PI`, `sin`, `cos`, `clamp`, `floor`, `abs`, `lerp`, `pow`, `ceil`, `round` |
| `Matrices` | `matrices` | [Reference](Lua-Matrices) | `moveX`, `moveY`, `moveZ`, `translate`, `rotateX`, `rotateY`, `rotateZ`, `shear`, `scale` |
| `ModelParts` | `modelParts / model (model scripts)` | [Reference](Lua-Model-Parts) | `moveX`, `moveY`, `moveZ`, `rotateX`, `rotateY`, `rotateZ`, `scale` |
| `Overlay` | `stub` | [Reference](Lua-Overlay-Stub) | `(none)` |
| `Particles` | `particles` | [Reference](Lua-Particles) | `MAX`, `TICK`, `spawn`, `count`, `clear` |
| `Player` | `player` | [Reference](Lua-Player) | `isFlying`, `isFallFlying`, `isSleeping`, `isPassenger`, `isOnFire`, `isInLava`, `isBlocking`, `isAlive`, `getFoodLevel`, `getSaturation`, `getAirSupply`, `getMaxHealth`, `getAbsorption`, `isSneaking`, `getAge`, `isSprinting`, `isUsingItem`, `isOnGround`, `isSwimming`, `isClimbing`, `isCrawling`, `isSubmergedInWater`, `isTouchingWater`, `isUsingRiptide`, `canFreeze`, `isInPowderSnow`, `isRaining`, `isItemCoolingDown`, `getHealth`, `getX`, `getY`, `getZ`, `getSpeedVector`, `x`, `y`, `z`, `getSpeed`, `getYaw`, `getPitch`, `getFreezingScale`, `isStandingOnTag`, `getStandingBlock`, `getBiomeId`, `getActiveHand` |
| `Shared` | `shared` | [Reference](Lua-Shared) | `persistent Lua table (no methods)` |
| `Sound` | `not registered` | [Reference](Lua-Sound) | `playSound` |
| `TagReg` | `stub` | [Reference](Lua-Tagreg-Stub) | `(none)` |

## Additional runtime binding outside `bindings/`

**`keyframes`** comes from `animation_editor.lua.KeyframeBinding` and is installed in the active runtime. Its source-register key set is:

`triggerSequence`, `runSequenceWithCustomProgress`, `play`, `retrigger`, `blendTo`, `playBoth`, `blendToBoth`, `stop`, `stopLayer`, `stopAll`, `pause`, `resume`, `restart`, `setWeight`, `fadeTo`, `setProgress`, `setTime`, `setSpeed`, `setLoopMode`, `setBlendMode`, `setPriority`, `setBlendEasing`, `setAutoFadeOut`, `isPlaying`, `exists`, `find`, `progress`, `time`, `weight`, `targetWeight`, `name`, `length`, `layerPlaying`, `layerName`, `layerProgress`, `layerTime`, `layerWeight`, `layerPaused`, `layerNearEnd`, `isPaused`, `setLayerSpeed`, `setLayerWeight`, `fadeLayer`, `setLayerProgress`, `pauseLayer`, `resumeLayer`, `restartLayer`, `syncLayerProgress`.

Full usage, defaults, return types and examples: [Keyframe API](Lua-Keyframes).

See also [which globals are registered](Reference-Runtime-Availability) and [source limitations](Reference-Source-Notes).


---
**Source:** `src/main/java/com/holdmylua/source/lua/runtime/LuaScriptCache.java` in the supplied HMI source archive.
