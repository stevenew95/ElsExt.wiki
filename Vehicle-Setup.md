Everything ElsExt does per model is set in an `<EXT>` block inside that model's ELS file (`ELS\<pack>\<model>.xml`). ELS's XML reader skips elements it doesn't know, so the file still works on a machine without ElsExt. A model with no `<EXT>` block is left exactly as ELS handles it.

## Quick start

Add this inside `<vcfroot>`, after the existing sections:

```xml
<EXT>
    <Park Prml="32" Secl="32" Wrnl="2" Delay="2" />
    <Sync Group="LSPD" Radius="60" />
</EXT>
```

Restart the game and check `ElsExt.log` for the model. `examples\example.xml` in the download shows the same block in context, with every option commented.

> [!NOTE]
> ElsExt matches a file to a model by its file name without `.xml`, the same way ELS does.

## When a vehicle counts as parked

Park patterns and sync both act on parked vehicles. The driver can be in the car or not.

```mermaid
stateDiagram-v2
    direction LR
    Moving --> Stopped: below 0.3 m/s
    Stopped --> Parked: still for Delay seconds
    Stopped --> Moving: above 1.5 m/s
    Parked --> Moving: above 1.5 m/s
```

The delay is the model's `Delay`, or `DelaySeconds` in `ElsExt.ini`. Between 0.3 and 1.5 m/s nothing changes, so a car creeping forward on scene doesn't flicker in and out of its park pattern.

## `<Park>`

| Attribute | Value | |
|---|---|---|
| `Prml`, `Secl`, `Wrnl` | Pattern number, 0 to 999 | Pattern the group shows while parked. Leave one out to keep that group on its normal pattern. |
| `Delay` | Seconds, 0 to 600 | Time stopped before the car counts as parked. Also decides when sync starts. |
| `Enabled` | `true` / `false` | `false` switches the line off without deleting it. |

ELS picks a light group's pattern in this order: horn, siren tone, out-of-vehicle, then the preset for the current light stage. A park pattern takes the place of the last two, so horn and siren-tone patterns still win over it. [[How It Works]] has the details.

> [!IMPORTANT]
> With the driver seated, ELS only uses a stage preset if the stage has one for that group, so a park pattern only shows at these stages:
>
> | Group | Stages |
> |---|---|
> | PRML | 2, 3 |
> | SECL | 1, 2, 3 |
> | WRNL | 3 |
>
> With the seat empty, ELS uses the out-of-vehicle slot instead, and the park pattern shows at every stage.

## `<Sync>`

| Attribute | Value | |
|---|---|---|
| `Group` | Any text, not case sensitive | Models with the same group sync together. Leave it out and the model only syncs with itself. |
| `Radius` | Meters, 1 to 1000 | How close two parked cars have to be. If two cars disagree, the smaller radius wins. |
| `Enabled` | `true` / `false` | `false` switches sync off for this model. |

Sync lines up where each car is in its pattern. It never changes which pattern a car shows, so two cars only look in step if they're showing the same pattern.

> [!TIP]
> Give every model in a group the same `Park` numbers. The log tells you when two cars are close enough to sync but showing different patterns.

The car that parked first leads. Any car that parks next to it later picks up its timing.

## `<Advisor>`

Only needed if a plugin you use calls `ElsExt_SetAiAdvisor`.

| Attribute | Value | |
|---|---|---|
| `Left`, `Right`, `Both` | Pattern number, 0 to 999 | SECL patterns for each traffic advisor direction. |

Which pattern numbers point left or right depends on the lightbar, so there's no default.

## `ElsExt.ini`

Lives in the GTA V folder next to `ElsExt.asi`. If it's missing, the defaults apply.

<details>
<summary>All settings</summary>

| Section | Key | Default | |
|---|---|---|---|
| `Park` | `Enabled` | `1` | Park patterns on or off for everyone. |
| `Park` | `PlayerCar` | `1` | Whether the car you're driving uses park patterns. |
| `Park` | `DelaySeconds` | `2` | Default park delay, 0 to 600. |
| `Sync` | `Enabled` | `1` | Sync on or off. |
| `Sync` | `PlayerCar` | `1` | Whether the car you're driving takes part in sync. |
| `Sync` | `RadiusMetres` | `60` | Default sync radius in meters, 1 to 1000. |

Out-of-range values are ignored and the default is used.

</details>

## Checking your edits

`ElsExt.log` lists every model it read an `<EXT>` block from, with the values it understood:

```
  lsdur: park 32/32/2, sync group 'lspd'
```

If a model you edited isn't in that list, the block is in the wrong place or the file name doesn't match the model.
