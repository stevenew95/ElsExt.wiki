## Requirements

- GTA V Legacy edition with ScriptHookV
- ELS 1.05, installed and working on its own first

## Install

1. Close the game.
2. Copy `ElsExt.asi` and `ElsExt.ini` from the download into the GTA V folder, next to `ELS.asi`.
3. Start the game and load into story mode.
4. Open `ElsExt.log` in the GTA V folder and look for a line ending in `Extension active.`

If that line isn't there, the log says why. See [[Troubleshooting]].

ScriptHookV loads `ElsExt.asi` like any other `.asi`. Load order doesn't matter: ElsExt waits until the first script tick to look for ELS, by which point every `.asi` is loaded.

## Uninstall

Delete `ElsExt.asi` and `ElsExt.ini`. Any `<EXT>` blocks you added to vehicle files can stay; ELS's XML reader skips elements it doesn't know.

## Updating ELS files

ElsExt reads vehicle files once, when the game starts, so restart the game after editing one.
