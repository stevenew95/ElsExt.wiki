> [!TIP]
> Start with `ElsExt.log` in the GTA V folder. It's rewritten every time the game starts and records everything ElsExt decided and why.

| Symptom | Section |
|---|---|
| Nothing ElsExt does is happening | [ElsExt isn't running](#elsext-isnt-running) |
| A vehicle has no lights, or ELS crashes on load | [ELS won't load a vehicle](#els-wont-load-a-vehicle) |
| A parked car keeps its normal pattern | [Park pattern doesn't show](#park-pattern-doesnt-show) |
| Parked cars flash out of step | [Cars don't sync](#cars-dont-sync) |
| Lights freeze or ELS stops working mid-game | [ELS stops responding](#els-stops-responding) |

## ElsExt isn't running

| Log line | Meaning |
|---|---|
| `ELS.asi is not loaded.` | ELS isn't installed, or it failed to load. Get ELS working without ElsExt first. |
| `ELS.asi is not V 1.05 (timestamp ..., image size ...)` | A different ELS build. ElsExt only supports 1.05. |
| `ELS.asi differs from V 1.05 at <name>; ...` | It's 1.05, but something has changed the bytes at that function: a patched `ELS.asi`, or another mod hooking the same place. Restore the original `ELS.asi`. |
| `MinHook failed to initialise: ...` | Rare. Usually another hooking library has the same code locked. |
| `Extension inactive.` | Always follows one of the above. |

## ELS won't load a vehicle

ELS reads every setting in a vehicle file without checking it's there. One missing setting can stop ELS from loading the file, or take ELS down entirely, and `ELS.log` won't say which. ElsExt checks every file before ELS reads it and lists the gaps:

```
Reading vehicle files in ELS\pack_default.
  police5.xml:
    <MISC> has no <SceneLights>
    <SOUNDS><SrnTone4> has no AudioString attribute
```

It also flags an `AudioString` over 63 characters (ELS copies it into a 64-byte buffer without checking) and a scan pool with more than 300 patterns.

## Park pattern doesn't show

- Check the model is in the log's list of `<EXT>` blocks. If it isn't, the block is outside `<vcfroot>` or the file name doesn't match the model.
- With the driver still in the car, a park pattern only shows at stages where ELS has a preset for that group. See [[Vehicle Setup]].
- A horn or siren tone overrides it while it's sounding.
- `[Park] Enabled = 0`, or `PlayerCar = 0` if it's your own car.

## Cars don't sync

The log says what happened when two parked cars of a group meet:

```
Vehicle 125442 (lschgr) parked with vehicle 98306 (ls21tah), sync group 'lspd': in step.
Vehicle 125442 (lschgr) parked with vehicle 98306 (ls21tah), sync group 'lspd': different pattern, not synced.
```

`different pattern` means they're close enough but showing different patterns, so there's nothing to line up. Give the group the same `Park` numbers. Nothing logged at all means they never counted as parked together: different group names, out of range, or one of them hadn't been stopped long enough.

## ELS stops responding

If ELS faults inside one of its per-frame routines, the log gets a fault block, and the watchdog notes when ELS stops completing lighting passes.

<details>
<summary>Example log lines</summary>

```
Fault in Lights_UpdateActiveVehicles: access violation at ELS.asi+0x2F1A3 reading 0000000000000010 (last AI vehicle 98306).
  rcx ... rdx ... r8 ... r9 ... rax ...; ELS return addresses: +0x2EC41 +0x31F02
```

```
ELS has not completed a lighting pass for 15 s. ...
```

</details>

> [!NOTE]
> The watchdog line is normal during loading screens. Outside a loading screen it means ELS's script has stopped, and the fault line above it, if there is one, usually says where.

## Reporting a problem

Open an [issue](https://github.com/stevenew95/ElsExt/issues) with `ElsExt.log` and `ELS.log` attached, which ELS version and pack you're running, and what you were doing. If it's a fault, the address lines are the useful part.
