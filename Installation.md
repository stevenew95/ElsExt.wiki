## Requirements

| | |
|---|---|
| GTA V | Legacy edition |
| ScriptHookV | Any version that runs ELS |
| ELS | 1.05, installed and working on its own first |

> [!WARNING]
> ELS doesn't run on GTA V Enhanced, so neither does ElsExt.

## Install

1. Close the game.
2. Copy `ElsExt.asi` and `ElsExt.ini` from the download into the GTA V folder, next to `ELS.asi`.
3. Start the game and load into story mode.
4. Open `ElsExt.log` in the GTA V folder and look for a line ending in `Extension active.`

> [!TIP]
> If that line isn't there, the lines above it say why. See [[Troubleshooting]].

ScriptHookV loads `ElsExt.asi` like any other `.asi`. Load order doesn't matter: ElsExt waits until the first script tick to look for ELS, by which point every `.asi` is loaded.

## Uninstall

Delete `ElsExt.asi` and `ElsExt.ini`. Any `<EXT>` blocks you added to vehicle files can stay; ELS's XML reader skips elements it doesn't know.

## Editing vehicle files

ElsExt reads vehicle files once, when the game starts, so restart the game after editing one. See [[Vehicle Setup]] for what goes in the `<EXT>` block.
