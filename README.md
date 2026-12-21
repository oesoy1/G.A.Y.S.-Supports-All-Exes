<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.svg">
  <img alt="Gamepad At Your Service" src="assets/banner-en-light.svg" width="880">
</picture>

<p>
  <a href="../../releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-download-en-dark.svg"><img alt="Download release (.zip)" src="assets/btn-download-en-light.svg" height="36"></picture></a>&nbsp;
  <a href="README.ru.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-lang-ru-dark.svg"><img alt="Русская версия" src="assets/btn-lang-ru-light.svg" height="36"></picture></a>
</p>

# Controller Support for Anomaly, GAMMA & More - Gamepad At Your Service

**Native controller support** for *S.T.A.L.K.E.R. Anomaly, GAMMA, EFP, Old World Addon* and other modpacks.

The game reads controller input directly without emulating a keyboard or mouse. Move freely in 360 degrees and adjust your speed by tilting the left stick.

Customize aim assist, vibration, button combinations and stick response curves. The mod also adds a quick access wheel, stick calibration, adaptive triggers on DualSense controllers and hybrid input for Steam Deck.

Navigate the game interface with your controller *(inventory, trading, repairs, crafting, PDA, dialogues and companion commands)*.
You’ll find the settings under *Options → Controls → Gamepad*.

[Download the latest release](../../releases/latest) · Choose `Gamepad-At-Your-Service-Universal-*.zip`.

[Watch the gameplay demo on YouTube](https://www.youtube.com/watch?v=1cSvmj2MOhs)

## Supported engines (0 files in `bin\`)

- Auto-detects your engine and modpack on startup. Tested across 96 game executables: vanilla S.T.A.L.K.E.R. Anomaly 1.5.3 (DX8-DX12), Modded Exes (Standard & MT), brodrigz DLSS / FSR 3.1 / Frame Generation (DX11-AVX & DX12), Bodycam (Classic and Reference modes), Quark Engine, Slop-Ray, Bodycam + PiP + DLSS, GC64 (LuaJIT 2.1), Ecolog, Old World Addon, Anthology-era builds, and G.A.M.M.A. 0.9.5.
- No `Install_Engine.cmd` and no `.exe` swaps. Native libraries (`gp_universal.dll`, `SDL3.dll`, `gamecontrollerdb.txt`) load from `gamedata\plugins\win64\`.
- If an unrecognized future engine update comes out, the game won't crash and falls back to keyboard & mouse with a single notice.
- All settings live in `appdata\gamepad\profile.ltx` without touching `.scop`/`.scoc` save files, so you can install or remove the mod mid-playthrough.
- **Supported mods** · Quick Action Wheels Overhaul, Wearable Devices, Haruka Skills, Context Menu Overhaul.

## Main features

- **Movement & combat:** 360-degree analog movement with stick-matched first-person hand, leg, and footstep animation speed, smooth right-stick camera ramp-in, anti-jerk neutral barrier, reworked aim assist (single `LT` snap, free vertical aim, wall/door/bush checks, modded mutants, auto-off above 4x), optional auto cover peek, and optional Easy Aim (-15% recoil on gamepad only).
- **Quick actions & wheels:** smart `LB` tap (auto-picks bandage, medkit, antirad, food, water, or stims with active buff tracking; manual mode in settings), rebuilt 3-tab Quick Access Wheel (`Hold LB`: Consumables, Gear & Actions, Companions with squad panel and teleport) with sector editor and slow-mo slider, quick grenade (`RB` with auto-refill), context `X` (`LT + X` force reload), quick knife (`R3`), exo (`LB + RB`), drag (`X + A`), scope controls (`LT + D-Pad`), RF receiver (`D-Pad Up/Down`), and two-row weapon selector (`Hold Y`).
- **Settings & diagnostics:** rebuilt 4-tab menu under `Options -> Controls -> Gamepad` (Buttons, Camera & Aim, Controls, Debug) with `LB`/`RB` layout presets, first-connect stick/trigger calibration, live right-stick curve graph, per-event vibration + trigger rumble + test button, `Dot Marks` button icons (Xbox, PlayStation, Nintendo, Steam Deck), battery readout, 19-input tester, 21-step wizard for non-standard controllers, diagnostic report collector, and live EN/RU/UKR switching.
- **Full UI & third-party packs:** auto-detects 6 UI packs (vanilla Anomaly 1.5.2/1.5.3, EFT Raid UI, EFP, Old World Addon, Dark Minimal UI, G.A.M.M.A.) and handles unknown modded windows automatically. Full controller support across inventory (no world pause, `Hold X` disassemble even in stacks, `LT`/`RT` side memory), loot, trade, technician, 2D/3D PDA (smooth 24x zoom, new crosshair, `LB`/`RB` filter presets, `Y` tooltips, double-`A` task jump, Warfare, PAW, `HarukaSkills`), 4-tab workshop, cooking/repair, dialogs, sleep, character creation, hideout furniture, and an `EN`/`RU` on-screen keyboard.

## Screenshots

| 3-tab Quick Access Wheel | Built-in Sector Editor |
|---|---|
| ![Quick Access Wheel](assets/screenshots/01_wheel_devices_tab2.jpg) | ![Sector Editor](assets/screenshots/02_wheel_sector_picker.jpg) |

| Trade (`LB Buy / RB Sell`) | Technician & Instant Confirm |
|---|---|
| ![Trade](assets/screenshots/04_trade_lb_rb.jpg) | ![Technician Repair](assets/screenshots/05_tech_repair_confirm.jpg) |

| Vanilla Anomaly 1.5.3 Main Menu | Vanilla Anomaly 1.5.3 Inventory |
|---|---|
| ![Anomaly Main Menu](assets/screenshots/07_anomaly_main_menu.jpg) | ![Anomaly Inventory](assets/screenshots/08_anomaly_inventory.jpg) |

| Mutant Looting | Built-in On-Screen Keyboard (`EN`/`RU`) |
|---|---|
| ![Mutant Loot](assets/screenshots/06_mutant_loot.jpg) | ![On-Screen Keyboard](assets/screenshots/09_osk_keyboard.jpg) |

## Quick install

1. Install the archive in Mod Organizer 2, move the mod to the bottom of the left pane and enable it. For vanilla Anomaly without MO2, extract `gamedata` into your game directory.
2. If you have `v0.2.2`, disable it in MO2 first. Its shaders are incompatible with the current release.

## Supported controllers

| Class | Models | Verification status | Notes |
|---|---|---|---|
| Class A | Xbox Series X\|S (`045e:0b12`) | Tested in-game | Supported natively via SDL3; turn off Steam Input to avoid double inputs. |
| Class A | Xbox One, Elite Series 2, Xbox 360, 8BitDo (X-Input mode) | SDL3 native + offline tests | Recognized via SDL3 automatically. |
| Class B | DualSense, DualShock 4, Switch Pro, Steam Deck | SDL3 native + offline tests | Turn off Steam Input and close DS4Windows on USB. Matching `Dot Marks` icon sets are in settings. |
| Class C | Generic DirectInput USB gamepads | Built-in 21-step wizard | Map in `Options -> Controls -> Gamepad -> Debug -> Unknown Gamepad Wizard`. |

## Documentation

- [Installation and uninstall](docs/en/INSTALL.md)
- [Controller button map](docs/en/CONTROLS.md)
- [FAQ](docs/en/FAQ.md) and [Known issues](docs/en/KNOWN-ISSUES.md)
- [Crash report tool](docs/en/CRASH-REPORT.md)
- [Credits and licenses](docs/en/CREDITS.md) and [Changelog](CHANGELOG.md)

---

When reporting a bug, please attach the game log from `Anomaly\appdata\logs\` and include your modpack, engine and controller model.
