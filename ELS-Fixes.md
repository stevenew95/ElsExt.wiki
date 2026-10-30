Three bugs in ELS 1.05 that ElsExt patches. All of them are on by default and can't be turned off. Each fix only runs on the exact ELS build ElsExt has verified.

| Bug | Fixed in | How |
|---|---|---|
| [Sirens that never stop](#sirens-that-never-stop) | `Veh_ResetStateAndRemove` | Hook stops the sounds first |
| [One deleted car costing everyone a frame](#one-deleted-car-costing-everyone-a-frame) | `Lights_UpdateActiveVehicles` | One-byte jump patch |
| [Pattern keys corrupting the vehicle table](#pattern-keys-corrupting-the-vehicle-table) | `Lights_StepPatternNumber` | Hook redirects the write |

## Sirens that never stop

**Effect:** a siren that carries on after ELS has let go of the car, or two sirens on one car.

**Cause:** ELS drops a vehicle from its list when the list is full, the vehicle goes out of range or it's deleted. It does that in `Veh_ResetStateAndRemove`, which clears the vehicle's state block, including the IDs of the sounds it was playing, without stopping those sounds. The siren keeps playing, and nothing knows its ID anymore. If ELS picks the same vehicle up again, it starts a second one.

**Fix:** ElsExt hooks that function and calls `STOP_SOUND` and `RELEASE_SOUND_ID` on the siren, auxiliary siren and horn sounds before the original clears them.

## One deleted car costing everyone a frame

**Effect:** small enough that most people won't have noticed it.

**Cause:** inside `Lights_UpdateActiveVehicles`, the branch that handles a vehicle that no longer exists ends with a jump to the function's exit instead of on to the next vehicle. Every vehicle after it in the list skipped that lighting pass.

**Fix:** a one-byte change to that jump's displacement so it continues the loop instead. It doesn't jump straight to the next iteration, though. The loop keeps the `DOES_ENTITY_EXIST` native hash in `RAX` across iterations, and every other branch reloads it before looping. The patched jump lands on that reload block. Jumping straight to the loop head would leave whatever was in `RAX` to be called as a native, and ScriptHookV would kill the game.

> [!NOTE]
> The original byte is restored when ElsExt unloads. The patch is only applied after the bytes around it have been verified, since jumping into the wrong place inside ELS's loop would crash the game.

## Pattern keys corrupting the vehicle table

**Effect:** pressing a pattern-change key while a horn or siren-tone pattern was showing could overwrite part of ELS's vehicle table. What that broke depended on what was there.

**Cause:** while a forced pattern is showing, ELS's pattern keys store the new pattern number in the current light stage's preset. ELS looks up which preset that is, and at a stage with no preset for that light group the lookup returns -1. ELS doesn't check for that, so the write lands just before the vehicle's state block, on the key of its entry in ELS's vehicle table.

**Fix:** ElsExt hooks `Lights_StepPatternNumber`. When the lookup would return -1, it clears the forced flag on the call, so the key changes the vehicle's saved pattern instead. That's what the key does when no forced pattern is showing anyway.
