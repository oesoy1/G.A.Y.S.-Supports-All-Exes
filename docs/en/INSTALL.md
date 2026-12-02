# Installation and uninstall

[На русском](../ru/INSTALL.md) / [Back to README](../../README.md)

Download the universal archive from [Releases](https://github.com/oesoy1/G.A.Y.S.-Supports-All-Exes/releases/latest): `Gamepad-At-Your-Service-Universal-v0.3.2.zip`.

Everything lives inside `gamedata\`. You do not need to run `Install_Engine.cmd` or replace any files in `<Anomaly>\bin\`.

## Installing with Mod Organizer 2 (G.A.M.M.A., EFP, custom modpacks, Anomaly)

1. If you had old `v0.2.2` installed, disable or delete that old mod folder in MO2 first (its old shaders and DLSS menu script break `v0.3.0`). If you ran `Install_Engine.cmd` before, you can restore your stock `bin\` backup.
2. Drag `Gamepad-At-Your-Service-Universal-v0.3.2.zip` into Mod Organizer 2 (`Install a new mod from an archive`) and enable it at the **very bottom** of the left load order:
   - below all UI and script mods;
   - below texture optimizers (`ATAK - VRAM Optimization`, `Ordenador`, etc.) so button icons are not overwritten.
3. Disable Steam Input (`Properties -> Controller -> Disable Steam Input`) and close DS4Windows, reWASD, or x360ce when playing over USB or the Xbox Wireless Adapter to avoid double inputs.

## Installing on clean S.T.A.L.K.E.R. Anomaly without MO2

Unpack the `gamedata\` folder from the `.zip` directly into your S.T.A.L.K.E.R. Anomaly directory. Your `bin\` folder stays untouched.

## First launch

When you connect a controller for the first time, the startup calibration screen opens automatically to check full stick circles and trigger range. You can rerun it or adjust bindings, response curves, aim assist, vibration, and `Dot Marks` button icons anytime under `Options -> Controls -> Gamepad`.

## Uninstalling

1. Uncheck or delete the mod in Mod Organizer 2 (or remove the mod files from `gamedata\`).
2. Optionally delete `<Anomaly>\appdata\gamepad\`.

Save files (`.scop` and `.scoc`) contain no mod data and load normally after removal.
