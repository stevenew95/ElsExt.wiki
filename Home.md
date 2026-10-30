ElsExt is an add-on for Emergency Lighting System V 1.05. It loads next to `ELS.asi`, hooks a handful of ELS's internal functions and adds things ELS never had: park patterns, synced flashing between parked units, and an API other plugins can use to control the lights and sirens on AI emergency vehicles. It also fixes three bugs in ELS 1.05.

ELS itself is closed source and hasn't been updated since 1.05, so ElsExt works on the compiled binary. It checks that the loaded `ELS.asi` is byte-for-byte the build it was written against before it changes anything, and if it isn't, it does nothing.

## Pages

**Using it**
- [[Installation]]
- [[Vehicle Setup]]: the `<EXT>` block, what "parked" means, and the settings in `ElsExt.ini`
- [[Troubleshooting]]

**How it works**
- [[How It Works]]: verification, hooks, and how park patterns, sync and the AI stages are done
- [[ELS Fixes]]: the three ELS bugs, what caused them and how they're patched

**Developers**
- [[API]]: the exported functions, with C++ and C# examples
- [[Building]]: compiling from source and the offline test tools

## Compatibility

| | |
|---|---|
| ELS | 1.05 only |
| GTA V | Legacy edition (ELS doesn't run on Enhanced) |
| ScriptHookV | Any version that runs ELS |
| LSPDFR | Not required |
