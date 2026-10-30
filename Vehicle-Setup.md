Everything ElsExt does per model is set in an `<EXT>` block inside that model's ELS file (`ELS\<pack>\<model>.xml`). ELS's XML reader skips elements it doesn't know, so the file still works on a machine without ElsExt. A model with no `<EXT>` block is left exactly as ELS handles it.

`examples\example.xml` in the download shows where the block goes.

```xml
<vcfroot ...>
    <!-- existing ELS sections -->

    <EXT>
        <Park Prml="32" Secl="32" Wrnl="2" Delay="2" />
        <Sync Group="LSPD" Radius="60" />
    </EXT>
</vcfroot>
```

The model name ElsExt matches against is the file name without `.xml`, the same way ELS does it.

## What "parked" means

Park patterns and sync both act on parked vehicles. A vehicle counts as parked once it has been below 0.3 m/s, with its emergency lights on, for the park delay (`Delay` on the model, otherwise `DelaySeconds` in `ElsExt.ini`). It stops being parked the moment it goes above 1.5 m/s. Between those two speeds nothing changes, so a car creeping forward on scene doesn't flicker in and out of its park pattern.

The driver can be in the car or not. That only matters for one thing, covered under `<Park>` below.

## `<Park>`

| Attribute | Value | |
|---|---|---|
| `Prml`, `Secl`, `Wrnl` | Pattern number, 0 to 999 | Pattern the group shows while parked. Leave one out to keep that group on its normal pattern. |
| `Delay` | Seconds, 0 to 600 | Time stopped before the car counts as parked. Also decides when sync starts. |
| `Enabled` | `true` / `false` | `false` switches the line off without deleting it. |

ELS picks a light group's pattern in this order: horn, siren tone, out-of-vehicle, then the preset for the current light stage. A park pattern takes the place of the last two, so horn and siren-tone patterns still win over it.

With the driver seated, ELS only consults a preset if the stage has one for that group. So a park pattern only shows with the driver inside at these stages:

| Group | Stages |
|---|---|
| PRML | 2, 3 |
| SECL | 1, 2, 3 |
| WRNL | 3 |

With the seat empty, ELS uses the out-of-vehicle slot, and the park pattern shows at every stage.

## `<Sync>`

| Attribute | Value | |
|---|---|---|
| `Group` | Any text, not case sensitive | Models with the same group sync together. Leave it out and the model only syncs with itself. |
| `Radius` | Metres, 1 to 1000 | How close two parked cars have to be. If two cars disagree, the smaller radius wins. |
| `Enabled` | `true` / `false` | `false` switches sync off for this model. |

Sync lines up where each car is in its pattern. It never changes which pattern a car shows, so two cars only look in step if they're showing the same pattern. In practice: give every model in a group the same `Park` numbers. The log tells you when two cars are close enough to sync but showing different patterns.

The car that parked first leads. Anyone who parks next to it later picks up its timing.

## `<Advisor>`

Only needed if a plugin you use calls `ElsExt_SetAiAdvisor`.

| Attribute | Value | |
|---|---|---|
| `Left`, `Right`, `Both` | Pattern number, 0 to 999 | SECL patterns for each traffic advisor direction. |

Which pattern numbers actually point left or right depends on the lightbar, so there's no sensible default here.

## `ElsExt.ini`

Lives in the GTA V folder next to `ElsExt.asi`. If it's missing, the defaults below apply.

| Section | Key | Default | |
|---|---|---|---|
| `Park` | `Enabled` | `1` | Park patterns on or off for everyone. |
| `Park` | `PlayerCar` | `1` | Whether the car you're driving uses park patterns. |
| `Park` | `DelaySeconds` | `2` | Default park delay, 0 to 600. |
| `Sync` | `Enabled` | `1` | Sync on or off. |
| `Sync` | `PlayerCar` | `1` | Whether the car you're driving takes part in sync. |
| `Sync` | `RadiusMetres` | `60` | Default sync radius, 1 to 1000. |

Out-of-range values are ignored and the default is used.

## Checking your edits

`ElsExt.log` lists every model it read an `<EXT>` block from, with the values it understood:

```
  lsdur: park 32/32/2, sync group 'lspd'
```

If a model you edited isn't in that list, the block is in the wrong place or the file name doesn't match the model.
