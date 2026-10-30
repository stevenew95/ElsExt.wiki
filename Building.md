## Requirements

- Visual Studio 2022 with the Desktop development with C++ workload
- Python 3, only if you need to regenerate `src/ElsLayout.h`

> [!NOTE]
> The ScriptHookV SDK isn't needed. ElsExt only uses six ScriptHookV exports, listed in `src/ScriptHookV.def`, and the build turns that file into an import library before linking.

## Build

```
msbuild ElsExt.vcxproj -p:Configuration=Release -p:Platform=x64
```

The output is `bin\ElsExt.asi`. It links the C runtime statically, so players don't need a Visual C++ redistributable.

## Packaging a release

```
powershell -File tools\package.ps1 -Version 1.0.0
```

Builds `release\ElsExt-1.0.0.zip` from the current `bin\ElsExt.asi`, with `ElsExt.ini`, `Installation and Setup.txt`, `examples\example.xml`, `LICENSE.txt` and `THIRD_PARTY_NOTICES.txt`.

## Test tools

`tools\build.bat` builds two command-line tools into `obj\tools`. Neither one needs the game running.

**hooktest** maps an `ELS.asi` without running any of its code, checks every signature in `src/ElsLayout.h` against it, then installs and removes a MinHook hook on every function the extension uses and confirms the bytes come back unchanged.

```
obj\tools\hooktest.exe "C:\...\Grand Theft Auto V\ELS.asi"
```

**vcftest** runs the vehicle-file check and `<EXT>` reader against a game folder and prints what it found, the same way it appears in `ElsExt.log`.

```
obj\tools\vcftest.exe "C:\...\Grand Theft Auto V"
```

## Regenerating the ELS layout

`src/ElsLayout.h` holds the ELS 1.05 build identity, the RVA and first 24 bytes of every function ElsExt hooks or calls, and the two code locations used by the lighting-loop fix. It's generated, not hand-edited:

```
python tools\gen_layout.py "C:\...\Grand Theft Auto V\ELS.asi"
```

The function list and RVAs are at the top of the script.

> [!WARNING]
> The script fails if any signature overlaps a relocation entry, because those bytes would differ at runtime.

## Source layout

| Path | |
|---|---|
| `include/ElsExt.h` | Public API |
| `src/Main.cpp` | `DllMain`, startup and shutdown, the script loop |
| `src/Els.*` | Finding and verifying ELS, MinHook setup, calls into ELS |
| `src/ElsLayout.h` | Generated signatures and RVAs |
| `src/ElsVehState.h` | ELS's per-vehicle state block |
| `src/Requests.*` | Per-vehicle API settings and the exported setters |
| `src/Lighting.*` | Park patterns, sync, AI stages, takedowns and scene lights |
| `src/Sirens.*` | AI siren mode |
| `src/Fixes.*` | The three ELS fixes |
| `src/Diagnostics.*` | Fault logging and the ELS watchdog |
| `src/Vcf.*` | Vehicle-file check and `<EXT>` reader |
| `src/Settings.*` | `ElsExt.ini` |
| `src/Xml.h` | Minimal XML reader for vehicle files |
| `third_party/minhook/` | MinHook 1.3.3 |
