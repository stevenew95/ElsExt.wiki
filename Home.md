<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/stevenew95/ElsExt/images/banner.webp" alt="ElsExt" width="820">
</p>

<p align="center">
  <a href="https://github.com/stevenew95/ElsExt/releases/latest"><img src="https://img.shields.io/github/v/release/stevenew95/ElsExt?style=flat-square&color=1f6feb&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/ELS-1.05-1f6feb?style=flat-square" alt="ELS 1.05">
  <img src="https://img.shields.io/badge/GTA%20V-Legacy-30363d?style=flat-square" alt="GTA V Legacy">
  <a href="https://github.com/stevenew95/ElsExt/blob/main/LICENSE"><img src="https://img.shields.io/github/license/stevenew95/ElsExt?style=flat-square&color=30363d" alt="MIT License"></a>
  <a href="https://github.com/stevenew95/ElsExt/releases"><img src="https://img.shields.io/github/downloads/stevenew95/ElsExt/total?style=flat-square&color=30363d" alt="Downloads"></a>
</p>

ElsExt is an add-on for Emergency Lighting System V 1.05. It loads next to `ELS.asi`, hooks a handful of ELS's internal functions and adds things ELS never had: park patterns, synchronized flashing between parked units, and an API other plugins can use to control the lights and sirens on AI emergency vehicles. It also fixes three bugs in ELS 1.05.

ELS itself is closed source and hasn't been updated since 1.05, so ElsExt works on the compiled binary. It checks that the loaded `ELS.asi` is byte-for-byte the build it was written against before it changes anything, and if it isn't, it does nothing.

> [!IMPORTANT]
> ElsExt supports ELS 1.05 on GTA V Legacy only. ELS itself doesn't run on GTA V Enhanced.

## Features

| | |
|---|---|
| **Park patterns** | A pattern per model for when the vehicle is parked with its lights on, including with the driver still inside. |
| **Synchronized flashing** | Parked units in the same group flash in step when they're within range of each other. |
| **AI control API** | Lights without the siren, stage 1 or 2, takedowns, scene lights, traffic advisor and fixed patterns, per AI vehicle. |
| **ELS fixes** | Sirens that never stop, a skipped lighting pass when a car is deleted, and pattern keys overwriting ELS's vehicle table. |
| **Vehicle file check** | Every vehicle file is checked at startup, and missing settings are listed before they can stop ELS from loading. |

## Documentation

| Using ElsExt | Internals | Developers |
|---|---|---|
| [[Installation]] | [[How It Works]] | [[API]] |
| [[Vehicle Setup]] | [[ELS Fixes]] | [[Building]] |
| [[Troubleshooting]] | | |

## Download

The latest build is on the [releases page](https://github.com/stevenew95/ElsExt/releases/latest). The zip contains `ElsExt.asi`, `ElsExt.ini`, an installation and setup guide, and an example `<EXT>` block.
