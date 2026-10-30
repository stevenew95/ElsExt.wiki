ElsExt exports a small C API from `ElsExt.asi`. It's for plugins that spawn or manage AI emergency vehicles (callouts, backup, AI patrol) and want more say over how ELS lights them than "stage 3 and siren on".

The header is [`include/ElsExt.h`](https://github.com/stevenew95/ElsExt/blob/main/include/ElsExt.h).

## Basics

- Everything is `extern "C"`, takes and returns `int32_t`, and can be called from any thread. Calls only update a table and return; the work happens on ELS's next frame.
- Vehicles are script handles: an `int` in ScriptHookV, `Vehicle.Handle.Value` in RAGE Plugin Hook.
- Settings stick to the vehicle until you change them or the vehicle stops existing. ElsExt checks for deleted vehicles once a second and drops their settings, so you don't need to clean up after yourself.
- Settings only take effect while ELS is lighting the vehicle for an AI driver. If a player gets in, ELS's normal player handling takes over; when the AI driver is back, your settings apply again.
- The table holds 256 vehicles. A `Set` call for a 257th returns 0.

## Functions

| Function | Returns | |
|---|---|---|
| `ElsExt_GetApiVersion()` | version | `ELSEXT_API_VERSION` of the loaded module. Currently 1. |
| `ElsExt_IsActive()` | 1 / 0 | 1 once ELS 1.05 has been verified and the hooks are in. Check this before anything else. |
| `ElsExt_SetAiSirenMode(vehicle, mode)` | 1 / 0 | `0` ELS default, `1` lights only (no siren, no horn). |
| `ElsExt_GetAiSirenMode(vehicle)` | mode | What you last set, or 0. |
| `ElsExt_SetAiLightStage(vehicle, stage)` | 1 / 0 | `1` SECL only, `2` PRML and SECL, `3` back to ELS's default. |
| `ElsExt_SetAiSceneLights(vehicle, takedowns, sceneLights)` | 1 / 0 | Each `0` or `1`. Ignored if the vehicle file doesn't allow them. |
| `ElsExt_SetAiAdvisor(vehicle, direction)` | 1 / 0 | `0` off, `1` left, `2` right, `3` both. Needs `<Advisor>` in the model's file. |
| `ElsExt_SetAiPattern(vehicle, group, pattern)` | 1 / 0 | Lock group `0` PRML, `1` SECL or `2` WRNL to a pattern (0 to 999). `-1` releases it. |
| `ElsExt_ClearAll()` | | Drops every setting. Call it when your plugin unloads. |

`Set` functions return 0 when ElsExt isn't active, an argument is out of range, or the table is full.

Pattern priority for a light group, highest first: ELS's horn and siren-tone patterns, then `ElsExt_SetAiPattern`, then the advisor, then the model's park pattern, then ELS's normal pattern.

## Binding

> [!IMPORTANT]
> ScriptHookV loads `ElsExt.asi` itself, so don't link against it. Look it up at runtime and treat "not there" as "not installed".

### C++ (ScriptHookV)

```cpp
#include "ElsExt.h"

static decltype(&ElsExt_IsActive) elsExtIsActive;
static decltype(&ElsExt_SetAiSirenMode) elsExtSetSirenMode;

void BindElsExt()
{
    HMODULE module = GetModuleHandleA("ElsExt.asi");
    if (module == nullptr) return;
    elsExtIsActive = reinterpret_cast<decltype(elsExtIsActive)>(GetProcAddress(module, "ElsExt_IsActive"));
    elsExtSetSirenMode = reinterpret_cast<decltype(elsExtSetSirenMode)>(GetProcAddress(module, "ElsExt_SetAiSirenMode"));
}

void LightsOnly(Vehicle vehicle)
{
    if (elsExtIsActive != nullptr && elsExtIsActive())
        elsExtSetSirenMode(vehicle, ELSEXT_SIREN_SILENT);
}
```

### C# (RAGE Plugin Hook)

```csharp
using System;
using System.Runtime.InteropServices;
using Rage;

internal static class ElsExt
{
    [DllImport("ElsExt.asi")] private static extern int ElsExt_IsActive();
    [DllImport("ElsExt.asi")] private static extern int ElsExt_SetAiSirenMode(int vehicle, int mode);
    [DllImport("ElsExt.asi")] private static extern int ElsExt_SetAiLightStage(int vehicle, int stage);
    [DllImport("ElsExt.asi")] private static extern void ElsExt_ClearAll();

    private static bool notInstalled;

    public static bool Available
    {
        get
        {
            if (notInstalled) return false;
            try { return ElsExt_IsActive() == 1; }
            catch (DllNotFoundException) { notInstalled = true; return false; }
        }
    }

    public static void LightsOnly(Vehicle vehicle, bool lightsOnly)
    {
        if (Available && vehicle.Exists())
            ElsExt_SetAiSirenMode((int)vehicle.Handle.Value, lightsOnly ? 1 : 0);
    }

    public static void Stage(Vehicle vehicle, int stage)
    {
        if (Available && vehicle.Exists())
            ElsExt_SetAiLightStage((int)vehicle.Handle.Value, stage);
    }

    public static void Release()
    {
        if (Available) ElsExt_ClearAll();
    }
}
```

> [!WARNING]
> Don't cache a `false` from `ElsExt_IsActive()`. ElsExt verifies ELS on its first script tick, so a plugin that starts early can see 0 before it flips to 1. Only "the module isn't there" is worth remembering.

## Versioning

`ElsExt_GetApiVersion()` goes up when functions are added. If you use something added after version 1, check the version first, or check that `GetProcAddress` found it.
